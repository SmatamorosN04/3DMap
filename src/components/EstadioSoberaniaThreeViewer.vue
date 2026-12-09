<script setup>
import { ref, computed, watch, toRaw, onMounted, onBeforeUnmount } from 'vue';
import * as THREE from 'three';
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';
import { SOBERANIA_DIMENSIONS, SOBERANIA_EVENTS } from '../data/estadioSoberania.js';
import {
  createOptimizedSeatShellGeometry,
  createOptimizedSeatFrameGeometry,
  getCachedTexture,
  getSafeContainerSize
} from '../utils/stadiumThreeOptimizer.js';

const props = defineProps({
  seats: { type: Array, required: true },
  tierBlocks: { type: Array, required: true },
  structuralWalls: { type: Array, default: () => [] },
  eventType: { type: String, default: 'baseball' },
  selectedSeat: { type: Object, default: null },
  highlightedSectorId: { type: String, default: '' },
  focusNonce: { type: Number, default: 0 },
  showGrandstandRoof: { type: Boolean, default: true },
  showExteriorEnvironment: { type: Boolean, default: true },
  stadiumLightsOn: { type: Boolean, default: true }
});

const emit = defineEmits(['select-seat', 'exit-seat-view', 'clear-sector']);

const containerRef = ref(null);
const hoveredSeat = ref(null);
const hoverScreenPos = ref({ x: 0, y: 0 });
const cameraMode = ref('orbit'); // 'orbit' | 'seat360'
const firstPersonFov = ref(72);

let scene = null;
let camera = null;
let renderer = null;
let controls = null;
let resizeObserver = null;
let animFrameId = null;

let stadiumGroup = null;
let exteriorGroup = null;
let eventOverlayGroup = null;
let roofGroup = null;
let ambientLight = null;
let towerLights = [];

let seatShellMesh = null;
let seatFrameMesh = null;
let hiddenSeatIndex = -1;

let cameraTransition = null;
let preSeatCameraState = null;

const raycaster = new THREE.Raycaster();
const pointerNdc = new THREE.Vector2();
const tempMatrix = new THREE.Matrix4();
const tempColor = new THREE.Color();
const tempEuler = new THREE.Euler();
const tempQuat = new THREE.Quaternion();
const tempPos = new THREE.Vector3();
const tempScale = new THREE.Vector3(1, 1, 1);

let isDraggingLook = false;
let dragStart = { x: 0, y: 0 };
let pointerMoved = false;
let hoverRafScheduled = false;
let lastPointerEvent = { clientX: 0, clientY: 0 };

let headYaw = 0;
let headPitch = 0;
let baseSeatYaw = 0;

const isSeated360 = computed(() => cameraMode.value === 'seat360' && Boolean(props.selectedSeat));

function disposeGroup(group) {
  if (!group) return;
  scene?.remove(group);
  const disposedGeos = new Set();
  const disposedMats = new Set();
  group.traverse((obj) => {
    if (obj.geometry && !disposedGeos.has(obj.geometry)) {
      obj.geometry.dispose();
      disposedGeos.add(obj.geometry);
    }
    if (obj.material) {
      const mats = Array.isArray(obj.material) ? obj.material : [obj.material];
      mats.forEach((m) => {
        if (!disposedMats.has(m)) {
          m.dispose();
          disposedMats.add(m);
        }
      });
    }
  });
}

// ============================================================================
// TRANSICIÓN SUAVE DE CÁMARA Y ZOOM PRECISO POR ÁREA
// ============================================================================
function startCameraTransition(endPos, endTarget, durationMs = 680) {
  if (!camera || !controls) return;
  controls.enableDamping = false;
  cameraTransition = {
    startPos: camera.position.clone(),
    endPos: endPos.clone(),
    startTarget: controls.target.clone(),
    endTarget: endTarget.clone(),
    startTime: performance.now(),
    duration: durationMs
  };
}

function focusOnSector(sectorId) {
  if (!sectorId || !camera || !controls) return;

  const rawSeats = toRaw(props.seats);
  const sectorSeats = rawSeats.filter((s) => s.sectorId === sectorId);
  if (sectorSeats.length === 0) return;

  if (cameraMode.value === 'seat360') {
    restoreHiddenSeat();
    cameraMode.value = 'orbit';
    camera.fov = 48;
    camera.updateProjectionMatrix();
    controls.enabled = true;
    preSeatCameraState = null;
    if (props.selectedSeat) {
      emit('exit-seat-view');
    }
  }

  let sumX = 0;
  let sumY = 0;
  let sumZ = 0;
  let sumFx = 0;
  let sumFz = 0;
  let minY = Infinity;
  let maxY = -Infinity;

  for (let i = 0; i < sectorSeats.length; i++) {
    const s = sectorSeats[i];
    sumX += s.x;
    sumY += s.y;
    sumZ += s.z;
    sumFx += Math.sin(s.yaw);
    sumFz += Math.cos(s.yaw);
    if (s.y < minY) minY = s.y;
    if (s.y > maxY) maxY = s.y;
  }

  const count = sectorSeats.length;
  const cx = sumX / count;
  const cy = sumY / count;
  const cz = sumZ / count;

  const fLen = Math.hypot(sumFx, sumFz) || 1;
  const fx = sumFx / fLen;
  const fz = sumFz / fLen;

  // Medir ancho lateral real perpendicular a la dirección frontal de la grada
  let minLat = Infinity;
  let maxLat = -Infinity;
  for (let i = 0; i < sectorSeats.length; i++) {
    const s = sectorSeats[i];
    const lat = (s.x - cx) * -fz + (s.z - cz) * fx;
    if (lat < minLat) minLat = lat;
    if (lat > maxLat) maxLat = lat;
  }

  const lateralSpan = Math.max(5.0, maxLat - minLat);
  const verticalSpan = Math.max(3.2, maxY - minY);

  const fovRad = THREE.MathUtils.degToRad(48);
  const aspect = camera.aspect || 1.6;
  const fitWidthDist = (lateralSpan * 0.5) / (Math.tan(fovRad * 0.5) * aspect);
  const fitHeightDist = (verticalSpan * 0.5) / Math.tan(fovRad * 0.5);

  const zoomDist = Math.min(21.5, Math.max(10.0, Math.max(fitWidthDist, fitHeightDist) * 1.42 + 3.0));
  const elevOffset = Math.max(2.8, Math.min(6.0, zoomDist * 0.36));

  const endTarget = new THREE.Vector3(cx, cy + 0.35, cz);
  const endPos = new THREE.Vector3(
    cx + fx * zoomDist,
    Math.max(2.5, endTarget.y + elevOffset),
    cz + fz * zoomDist
  );

  startCameraTransition(endPos, endTarget, 680);
}

// ============================================================================
// TEXTURAS PROCEDURALES CACHEADAS
// ============================================================================
function getBaseballFieldTexture() {
  return getCachedTexture('soberania-baseball-field-v2', () => {
    const canvas = document.createElement('canvas');
    canvas.width = 1024;
    canvas.height = 1024;
    const ctx = canvas.getContext('2d');

    ctx.fillStyle = '#15803d';
    ctx.fillRect(0, 0, 1024, 1024);

    for (let i = 0; i < 1024; i += 24) {
      ctx.fillStyle = i % 48 === 0 ? 'rgba(255,255,255,0.07)' : 'rgba(0,0,0,0.055)';
      ctx.fillRect(0, i, 1024, 12);
    }

    const toPxX = (x) => ((x + 105) / 210) * 1024;
    const toPxY = (z) => ((z + 105) / 210) * 1024;

    const homeZ = SOBERANIA_DIMENSIONS.homeZ;
    const homeX = toPxX(0);
    const homeY = toPxY(homeZ);

    ctx.strokeStyle = '#9a5b32';
    ctx.lineWidth = 24;
    ctx.beginPath();
    ctx.arc(homeX, homeY, (119 / 210) * 1024, -Math.PI * 0.75, -Math.PI * 0.25);
    ctx.stroke();

    ctx.fillStyle = '#b86b35';
    ctx.beginPath();
    ctx.arc(homeX, toPxY(23.56), (29.5 / 210) * 1024, -Math.PI * 0.89, -Math.PI * 0.11);
    ctx.lineTo(homeX + 44, homeY + 28);
    ctx.lineTo(homeX - 44, homeY + 28);
    ctx.closePath();
    ctx.fill();

    ctx.fillStyle = '#16a34a';
    ctx.beginPath();
    ctx.moveTo(toPxX(0), toPxY(38.2));
    ctx.lineTo(toPxX(16.8), toPxY(22.6));
    ctx.lineTo(toPxX(0), toPxY(6.2));
    ctx.lineTo(toPxX(-16.8), toPxY(22.6));
    ctx.closePath();
    ctx.fill();

    ctx.fillStyle = '#b86b35';
    ctx.beginPath();
    ctx.arc(homeX, homeY, 22, 0, Math.PI * 2);
    ctx.fill();

    ctx.beginPath();
    ctx.arc(toPxX(0), toPxY(23.56), 15, 0, Math.PI * 2);
    ctx.fill();

    const poleDist = SOBERANIA_DIMENSIONS.foulPoleDist;
    const poleX = poleDist * Math.SQRT1_2;
    const poleZ = homeZ - poleDist * Math.SQRT1_2;

    ctx.strokeStyle = '#ffffff';
    ctx.lineWidth = 4;
    ctx.beginPath();
    ctx.moveTo(homeX, homeY);
    ctx.lineTo(toPxX(-poleX), toPxY(poleZ));
    ctx.moveTo(homeX, homeY);
    ctx.lineTo(toPxX(poleX), toPxY(poleZ));
    ctx.stroke();

    ctx.fillStyle = '#ffffff';
    const drawBase = (bx, bz) => {
      ctx.save();
      ctx.translate(toPxX(bx), toPxY(bz));
      ctx.rotate(Math.PI / 4);
      ctx.fillRect(-5, -5, 10, 10);
      ctx.restore();
    };
    drawBase(19.4, 22.6);
    drawBase(0, 3.2);
    drawBase(-19.4, 22.6);
    ctx.fillRect(toPxX(0) - 5, toPxY(23.56) - 2, 10, 4);

    const tex = new THREE.CanvasTexture(canvas);
    tex.colorSpace = THREE.SRGBColorSpace;
    tex.anisotropy = 4;
    return tex;
  });
}

function getLedRibbonTexture() {
  return getCachedTexture('soberania-led-ribbon-v2', () => {
    const canvas = document.createElement('canvas');
    canvas.width = 1024;
    canvas.height = 64;
    const ctx = canvas.getContext('2d');

    const grad = ctx.createLinearGradient(0, 0, canvas.width, 0);
    grad.addColorStop(0, '#090d16');
    grad.addColorStop(0.25, '#0284c7');
    grad.addColorStop(0.5, '#38bdf8');
    grad.addColorStop(0.75, '#0284c7');
    grad.addColorStop(1, '#090d16');
    ctx.fillStyle = grad;
    ctx.fillRect(0, 0, 1024, 64);

    ctx.fillStyle = '#ffffff';
    ctx.font = 'bold 24px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText('★  ESTADIO NACIONAL SOBERANÍA  •  MANAGUA, NICARAGUA  ★', 512, 40);

    const tex = new THREE.CanvasTexture(canvas);
    tex.colorSpace = THREE.SRGBColorSpace;
    return tex;
  });
}

function getMainFacadeSignTexture() {
  return getCachedTexture('soberania-facade-sign', () => {
    const canvas = document.createElement('canvas');
    canvas.width = 1024;
    canvas.height = 160;
    const ctx = canvas.getContext('2d');

    ctx.fillStyle = '#f8fafc';
    ctx.fillRect(0, 0, 1024, 160);

    ctx.fillStyle = '#1e3a8a';
    ctx.font = 'bold 42px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText('ESTADIO NACIONAL SOBERANIA', 475, 96);

    ctx.beginPath();
    ctx.arc(865, 82, 34, 0, Math.PI * 2);
    ctx.fillStyle = '#1d4ed8';
    ctx.fill();
    ctx.lineWidth = 4;
    ctx.strokeStyle = '#94a3b8';
    ctx.stroke();

    ctx.fillStyle = '#ffffff';
    ctx.font = 'bold 18px sans-serif';
    ctx.fillText('ENS', 865, 88);

    const tex = new THREE.CanvasTexture(canvas);
    tex.colorSpace = THREE.SRGBColorSpace;
    return tex;
  });
}

function getScoreboardTexture(titleText) {
  return getCachedTexture(`soberania-board-v2-${titleText}`, () => {
    const canvas = document.createElement('canvas');
    canvas.width = 640;
    canvas.height = 420;
    const ctx = canvas.getContext('2d');

    ctx.fillStyle = '#dc2626';
    ctx.fillRect(0, 0, 640, 420);

    ctx.fillStyle = '#ffffff';
    ctx.fillRect(24, 18, 592, 46);
    ctx.fillStyle = '#dc2626';
    ctx.font = 'bold 26px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText('MANAGUA • NICARAGUA', 320, 50);

    ctx.fillStyle = '#070b14';
    ctx.fillRect(28, 76, 584, 316);

    ctx.fillStyle = '#d4af37';
    ctx.font = 'bold 22px sans-serif';
    ctx.fillText('ESTADIO NACIONAL SOBERANÍA', 320, 118);

    ctx.fillStyle = '#ffffff';
    ctx.font = 'bold 24px sans-serif';
    ctx.fillText(titleText, 320, 168);

    ctx.fillStyle = '#0f172a';
    ctx.fillRect(48, 200, 544, 145);
    ctx.fillStyle = '#38bdf8';
    ctx.font = 'bold 21px monospace';
    ctx.fillText('NICARAGUA   0 1 0  2 0 1  0 0 X  |  C: 4  H: 8  E: 0', 320, 255);
    ctx.fillStyle = '#94a3b8';
    ctx.fillText('VISITANTE   0 0 1  0 0 0  1 0 0  |  C: 2  H: 5  E: 1', 320, 305);

    const tex = new THREE.CanvasTexture(canvas);
    tex.colorSpace = THREE.SRGBColorSpace;
    return tex;
  });
}

function getOutfieldBannerTexture(label, bgHex, textHex) {
  return getCachedTexture(`soberania-banner-${label}`, () => {
    const canvas = document.createElement('canvas');
    canvas.width = 512;
    canvas.height = 128;
    const ctx = canvas.getContext('2d');

    ctx.fillStyle = bgHex;
    ctx.fillRect(0, 0, 512, 128);
    ctx.strokeStyle = '#ffffff';
    ctx.lineWidth = 4;
    ctx.strokeRect(4, 4, 504, 120);

    ctx.fillStyle = textHex;
    ctx.font = 'bold 42px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText(label, 256, 78);

    const tex = new THREE.CanvasTexture(canvas);
    tex.colorSpace = THREE.SRGBColorSpace;
    return tex;
  });
}

// ============================================================================
// 1. ARQUITECTURA INTERIOR DEL ESTADIO SOBERANÍA
// ============================================================================
function buildStadiumInterior() {
  disposeGroup(stadiumGroup);
  stadiumGroup = new THREE.Group();

  const homeZ = SOBERANIA_DIMENSIONS.homeZ;

  const fieldTex = getBaseballFieldTexture();
  const fieldMesh = new THREE.Mesh(
    new THREE.PlaneGeometry(210, 210),
    new THREE.MeshStandardMaterial({ map: fieldTex, roughness: 0.78 })
  );
  fieldMesh.rotation.x = -Math.PI / 2;
  stadiumGroup.add(fieldMesh);

  const moundMesh = new THREE.Mesh(
    new THREE.CylinderGeometry(1.2, 2.7, 0.28, 20),
    new THREE.MeshStandardMaterial({ color: '#b86b35', roughness: 0.85 })
  );
  moundMesh.position.set(0, 0.14, SOBERANIA_DIMENSIONS.moundZ);
  stadiumGroup.add(moundMesh);

  const wallMat = new THREE.MeshStandardMaterial({ color: '#064e3b', roughness: 0.65 });
  const hrLineMat = new THREE.MeshStandardMaterial({
    color: '#facc15',
    emissive: '#ca8a04',
    emissiveIntensity: 0.35
  });

  const bannerMaterials = [
    new THREE.MeshStandardMaterial({ map: getOutfieldBannerTexture('EZA CAPITAL', '#0f172a', '#f8fafc') }),
    new THREE.MeshStandardMaterial({ map: getOutfieldBannerTexture('CREDLEASING', '#1e3a8a', '#ffffff') }),
    new THREE.MeshStandardMaterial({ map: getOutfieldBannerTexture('SOBERANÍA 360', '#dc2626', '#ffffff') })
  ];

  const segments = 36;
  const rFence = SOBERANIA_DIMENSIONS.centerFenceDist;
  const segLen = ((Math.PI * 0.5) / segments) * rFence + 0.18;
  const wallSegGeo = new THREE.BoxGeometry(segLen, 3.2, 0.55);
  const topTrimGeo = new THREE.BoxGeometry(segLen, 0.22, 0.62);
  const adBoardGeo = new THREE.BoxGeometry(segLen * 0.9, 1.9, 0.12);

  for (let i = 0; i < segments; i++) {
    const a1 = -Math.PI * 0.25 + (i / segments) * (Math.PI * 0.5);
    const a2 = -Math.PI * 0.25 + ((i + 1) / segments) * (Math.PI * 0.5);
    const x1 = Math.sin(a1) * rFence;
    const z1 = homeZ - Math.cos(a1) * rFence;
    const x2 = Math.sin(a2) * rFence;
    const z2 = homeZ - Math.cos(a2) * rFence;
    const angle = Math.atan2(-(z2 - z1), x2 - x1);
    const mx = (x1 + x2) / 2;
    const mz = (z1 + z2) / 2;

    const wallSeg = new THREE.Mesh(wallSegGeo, wallMat);
    wallSeg.position.set(mx, 1.6, mz);
    wallSeg.rotation.y = angle;

    const topTrim = new THREE.Mesh(topTrimGeo, hrLineMat);
    topTrim.position.set(mx, 3.25, mz);
    topTrim.rotation.y = angle;

    stadiumGroup.add(wallSeg, topTrim);

    if (i % 3 === 1) {
      const adBoard = new THREE.Mesh(adBoardGeo, bannerMaterials[i % bannerMaterials.length]);
      adBoard.position.set(mx, 1.55, mz + 0.32);
      adBoard.rotation.y = angle;
      stadiumGroup.add(adBoard);
    }
  }

  [-1, 1].forEach((side) => {
    const foulJoinWall = new THREE.Mesh(
      new THREE.BoxGeometry(19.5, 3.5, 0.75),
      new THREE.MeshStandardMaterial({ color: '#f1f5f9', roughness: 0.5 })
    );
    foulJoinWall.position.set(side * 79.5, 1.75, homeZ - 76.5);
    foulJoinWall.rotation.y = side * (Math.PI / 4);
    stadiumGroup.add(foulJoinWall);
  });

  const bermMat = new THREE.MeshStandardMaterial({ color: '#15803d', roughness: 0.85 });
  const bermGeo = new THREE.BoxGeometry(11.8, 5.2, 14.5);
  for (let i = 0; i < 24; i++) {
    const a = -Math.PI * 0.22 + ((i + 0.5) / 24) * (Math.PI * 0.44);
    const rBerm = 128.5;
    const berm = new THREE.Mesh(bermGeo, bermMat);
    berm.position.set(Math.sin(a) * rBerm, 2.1, homeZ - Math.cos(a) * rBerm);
    berm.rotation.y = -a;
    berm.rotation.x = -0.18;
    stadiumGroup.add(berm);
  }

  const flagPoleMat = new THREE.MeshStandardMaterial({ color: '#e2e8f0', metalness: 0.7 });
  const flagMat = new THREE.MeshStandardMaterial({ color: '#1d4ed8', side: THREE.DoubleSide });
  const flagPoleGeo = new THREE.CylinderGeometry(0.08, 0.12, 9.5, 8);
  const flagClothGeo = new THREE.BoxGeometry(2.4, 1.4, 0.05);

  [-0.25, -0.21, -0.17].forEach((fa) => {
    const fx = Math.sin(fa) * 131.5;
    const fz = homeZ - Math.cos(fa) * 131.5;
    const pole = new THREE.Mesh(flagPoleGeo, flagPoleMat);
    pole.position.set(fx, 6.2, fz);

    const cloth = new THREE.Mesh(flagClothGeo, flagMat);
    cloth.position.set(fx + 1.2, 10.0, fz);
    stadiumGroup.add(pole, cloth);
  });

  const battersEyeGroup = new THREE.Group();
  battersEyeGroup.position.set(0, 6.2, homeZ - 125.5);
  const eyePanel = new THREE.Mesh(
    new THREE.BoxGeometry(24, 11.5, 1.4),
    new THREE.MeshStandardMaterial({ color: '#090b10', roughness: 0.9 })
  );
  const eyeFrame = new THREE.Mesh(
    new THREE.BoxGeometry(24.8, 12.2, 0.8),
    new THREE.MeshStandardMaterial({ color: '#1e293b', metalness: 0.5 })
  );
  eyeFrame.position.z = -0.4;
  battersEyeGroup.add(eyePanel, eyeFrame);
  stadiumGroup.add(battersEyeGroup);

  const boardTex = getScoreboardTexture(SOBERANIA_EVENTS[props.eventType]?.name || 'Juego Oficial');
  const jumbotronGroup = new THREE.Group();
  jumbotronGroup.position.set(-34, 14.5, -81);
  jumbotronGroup.rotation.y = 0.28;

  const screenMesh = new THREE.Mesh(
    new THREE.BoxGeometry(25, 15.5, 0.9),
    new THREE.MeshStandardMaterial({
      map: boardTex,
      emissive: '#ffffff',
      emissiveMap: boardTex,
      emissiveIntensity: 0.65
    })
  );
  jumbotronGroup.add(screenMesh);

  const sideBoardMat = new THREE.MeshStandardMaterial({
    map: getOutfieldBannerTexture('NICARAGUA • BÉISBOL', '#f8fafc', '#1e3a8a')
  });
  const sideBoard1 = new THREE.Mesh(new THREE.BoxGeometry(16, 10.5, 0.5), sideBoardMat);
  sideBoard1.position.set(-22.5, -2.2, 1.5);
  sideBoard1.rotation.y = 0.14;
  const sideBoard2 = new THREE.Mesh(new THREE.BoxGeometry(14, 10.5, 0.5), sideBoardMat);
  sideBoard2.position.set(-39, -2.2, 4.8);
  sideBoard2.rotation.y = 0.26;
  jumbotronGroup.add(sideBoard1, sideBoard2);

  const steelMat = new THREE.MeshStandardMaterial({ color: '#cbd5e1', metalness: 0.65, roughness: 0.35 });
  const colGeo = new THREE.BoxGeometry(0.55, 24, 0.55);
  const backColGeo = new THREE.BoxGeometry(0.45, 24, 0.45);
  const crossGeo = new THREE.BoxGeometry(23, 0.4, 3.6);

  for (const px of [-9.5, -3.2, 3.2, 9.5]) {
    const col = new THREE.Mesh(colGeo, steelMat);
    col.position.set(px, -2.5, -1.8);
    const backCol = new THREE.Mesh(backColGeo, steelMat);
    backCol.position.set(px, -2.5, -4.8);
    jumbotronGroup.add(col, backCol);
  }
  for (const py of [-11, -6, -1, 4, 8]) {
    const cross = new THREE.Mesh(crossGeo, steelMat);
    cross.position.set(0, py, -3.3);
    jumbotronGroup.add(cross);
  }
  stadiumGroup.add(jumbotronGroup);

  const poleDist = SOBERANIA_DIMENSIONS.foulPoleDist;
  const poleX = poleDist * Math.SQRT1_2;
  const poleZ = homeZ - poleDist * Math.SQRT1_2;
  const poleMat = new THREE.MeshStandardMaterial({
    color: '#facc15',
    emissive: '#eab308',
    emissiveIntensity: 0.55
  });
  const poleGeo = new THREE.CylinderGeometry(0.18, 0.24, 18.5, 10);
  [-1, 1].forEach((side) => {
    const pole = new THREE.Mesh(poleGeo, poleMat);
    pole.position.set(side * poleX, 9.25, poleZ);
    stadiumGroup.add(pole);
  });

  const dugoutMat = new THREE.MeshStandardMaterial({ color: '#1e293b', roughness: 0.5 });
  const dugoutGeo = new THREE.BoxGeometry(15, 1.35, 2.5);
  [-1, 1].forEach((side) => {
    const dugout = new THREE.Mesh(dugoutGeo, dugoutMat);
    dugout.position.set(side * 19.5, 0.68, 22.5);
    dugout.rotation.y = side * (-Math.PI / 4);
    stadiumGroup.add(dugout);
  });

  const suiteWhiteMat = new THREE.MeshStandardMaterial({ color: '#f1f5f9', roughness: 0.45 });
  const suiteGlassMat = new THREE.MeshStandardMaterial({
    color: '#0f172a',
    roughness: 0.15,
    metalness: 0.8
  });
  const ledTex = getLedRibbonTexture();
  const ledMat = new THREE.MeshStandardMaterial({
    map: ledTex,
    emissive: '#38bdf8',
    emissiveMap: ledTex,
    emissiveIntensity: 0.72
  });

  const ledSegGeo = new THREE.BoxGeometry(3.55, 0.8, 0.4);
  const boxBaseGeo = new THREE.BoxGeometry(4.1, 4.2, 4.6);
  const glassBandGeo = new THREE.BoxGeometry(4.15, 1.6, 4.7);

  const suiteSegments = 14;
  for (let i = 0; i < suiteSegments; i++) {
    const theta = -0.68 + ((i + 0.5) / suiteSegments) * 1.36;

    const ledSeg = new THREE.Mesh(ledSegGeo, ledMat);
    ledSeg.position.set(Math.sin(theta) * 33.45, 10.65, homeZ + Math.cos(theta) * 33.45);
    ledSeg.rotation.y = theta;
    stadiumGroup.add(ledSeg);

    if (Math.abs(theta) < 0.38) {
      const boxBase = new THREE.Mesh(boxBaseGeo, suiteWhiteMat);
      boxBase.position.set(Math.sin(theta) * 47.4, 21.6, homeZ + Math.cos(theta) * 47.4);
      boxBase.rotation.y = theta;

      const glassBand = new THREE.Mesh(glassBandGeo, suiteGlassMat);
      glassBand.position.set(Math.sin(theta) * 47.2, 21.8, homeZ + Math.cos(theta) * 47.2);
      glassBand.rotation.y = theta;

      stadiumGroup.add(boxBase, glassBand);
    }
  }

  const rawBlocks = toRaw(props.tierBlocks);
  if (rawBlocks.length > 0) {
    const boxGeo = new THREE.BoxGeometry(1, 1, 1);
    const tierMat = new THREE.MeshStandardMaterial({ color: '#cbd5e1', roughness: 0.82 });
    const instancedTiers = new THREE.InstancedMesh(boxGeo, tierMat, rawBlocks.length);

    for (let i = 0; i < rawBlocks.length; i++) {
      const b = rawBlocks[i];
      tempPos.set(b.x, b.y, b.z);
      tempEuler.set(0, b.rotY || 0, 0);
      tempQuat.setFromEuler(tempEuler);
      tempScale.set(b.w, b.h, b.d);
      tempMatrix.compose(tempPos, tempQuat, tempScale);
      instancedTiers.setMatrixAt(i, tempMatrix);
    }
    tempScale.set(1, 1, 1);
    instancedTiers.instanceMatrix.needsUpdate = true;
    instancedTiers.computeBoundingSphere();
    stadiumGroup.add(instancedTiers);
  }

  const rawWalls = toRaw(props.structuralWalls);
  if (rawWalls.length > 0) {
    const wallGeo = new THREE.BoxGeometry(1, 1, 1);
    const wallStructMat = new THREE.MeshStandardMaterial({ roughness: 0.58, metalness: 0.08 });
    const instancedWalls = new THREE.InstancedMesh(wallGeo, wallStructMat, rawWalls.length);

    for (let i = 0; i < rawWalls.length; i++) {
      const w = rawWalls[i];
      tempPos.set(w.x, w.y, w.z);
      tempEuler.set(0, w.rotY || 0, 0);
      tempQuat.setFromEuler(tempEuler);
      tempScale.set(w.w, w.h, w.d);
      tempMatrix.compose(tempPos, tempQuat, tempScale);
      instancedWalls.setMatrixAt(i, tempMatrix);

      tempColor.set(w.tone === 'dark' ? '#1e293b' : '#f1f5f9');
      instancedWalls.setColorAt(i, tempColor);
    }
    tempScale.set(1, 1, 1);
    instancedWalls.instanceMatrix.needsUpdate = true;
    if (instancedWalls.instanceColor) instancedWalls.instanceColor.needsUpdate = true;
    instancedWalls.computeBoundingSphere();
    stadiumGroup.add(instancedWalls);
  }

  roofGroup = new THREE.Group();
  roofGroup.visible = props.showGrandstandRoof;

  const whiteRoofMat = new THREE.MeshStandardMaterial({
    color: '#f8fafc',
    roughness: 0.3,
    metalness: 0.15,
    side: THREE.DoubleSide
  });
  const trussSteelMat = new THREE.MeshStandardMaterial({
    color: '#94a3b8',
    metalness: 0.65,
    roughness: 0.35
  });
  const lampPanelMat = new THREE.MeshStandardMaterial({
    color: '#ffffff',
    emissive: '#fef9c3',
    emissiveIntensity: 1.7
  });

  const centerPanelGeo = new THREE.BoxGeometry(4.6, 0.34, 22.0);
  const centerRibGeo = new THREE.BoxGeometry(0.28, 0.85, 22.5);
  const centerRoofSegs = 14;

  for (let i = 0; i < centerRoofSegs; i++) {
    const theta = -0.78 + ((i + 0.5) / centerRoofSegs) * 1.56;
    const isHighCenter = Math.abs(theta) < 0.38;
    const roofY = isHighCenter ? 25.8 : 23.0;
    const rRoof = 41.2;
    const rx = Math.sin(theta) * rRoof;
    const rz = homeZ + Math.cos(theta) * rRoof;

    const panel = new THREE.Mesh(centerPanelGeo, whiteRoofMat);
    panel.position.set(rx, roofY, rz);
    panel.rotation.y = theta;
    panel.rotation.x = -0.07;

    const rib = new THREE.Mesh(centerRibGeo, trussSteelMat);
    rib.position.set(rx, roofY - 0.45, rz);
    rib.rotation.y = theta;
    rib.rotation.x = -0.07;

    roofGroup.add(panel, rib);
  }

  const wingRibGeo = new THREE.BoxGeometry(0.25, 0.8, 19.0);
  const addWingRoof = (sideSign, alongStart, alongEnd, roofY, lat = 35.2, depth = 18.5) => {
    const steps = 6;
    const stepLen = (alongEnd - alongStart) / steps;
    const wingPanelGeo = new THREE.BoxGeometry(stepLen + 0.25, 0.32, depth);
    const dirAlongX = sideSign * Math.SQRT1_2;
    const dirAlongZ = -Math.SQRT1_2;
    const dirOutX = sideSign * Math.SQRT1_2;
    const dirOutZ = Math.SQRT1_2;

    for (let i = 0; i < steps; i++) {
      const along = alongStart + (i + 0.5) * stepLen;
      const rx = dirAlongX * along + dirOutX * lat;
      const rz = homeZ + dirAlongZ * along + dirOutZ * lat;

      const panel = new THREE.Mesh(wingPanelGeo, whiteRoofMat);
      panel.position.set(rx, roofY, rz);
      panel.rotation.y = sideSign * (Math.PI / 4);

      const rib = new THREE.Mesh(wingRibGeo, trussSteelMat);
      rib.position.set(rx, roofY - 0.42, rz);
      rib.rotation.y = sideSign * (Math.PI / 4);

      roofGroup.add(panel, rib);
    }
  };

  addWingRoof(-1, 22, 72, 21.8);
  addWingRoof(1, 22, 65, 21.8);
  addWingRoof(1, 73.5, 104.5, 16.8, 22.8, 15.5);

  const lfRoofGroup = new THREE.Group();
  const lfMidAlong = 92.6;
  const lfLat = 21.8;
  lfRoofGroup.position.set(
    -Math.SQRT1_2 * lfMidAlong - Math.SQRT1_2 * lfLat,
    14.6,
    homeZ - Math.SQRT1_2 * lfMidAlong + Math.SQRT1_2 * lfLat
  );
  lfRoofGroup.rotation.y = -Math.PI / 4;

  const lfCanopy = new THREE.Mesh(new THREE.BoxGeometry(24.5, 0.35, 14.5), whiteRoofMat);
  lfCanopy.rotation.x = 0.14;
  const lfRoofLamp = new THREE.Mesh(new THREE.BoxGeometry(6.5, 1.4, 0.5), lampPanelMat);
  lfRoofLamp.position.set(0, 1.35, -6.2);
  lfRoofGroup.add(lfCanopy, lfRoofLamp);
  roofGroup.add(lfRoofGroup);

  const towerPositions = [
    [-46, 78],
    [46, 78],
    [-76, 12],
    [76, 12],
    [-64, -68],
    [64, -68]
  ];
  const mastMat = new THREE.MeshStandardMaterial({ color: '#475569', metalness: 0.6 });
  const mastGeo = new THREE.CylinderGeometry(0.45, 0.8, 36, 10);
  const bankGeo = new THREE.BoxGeometry(7.2, 4.2, 0.9);

  towerPositions.forEach(([tx, tz]) => {
    const mast = new THREE.Mesh(mastGeo, mastMat);
    mast.position.set(tx, 18, tz);

    const bank = new THREE.Mesh(bankGeo, lampPanelMat);
    bank.position.set(tx, 36.5, tz);
    bank.lookAt(0, 2, 18);

    roofGroup.add(mast, bank);
  });

  stadiumGroup.add(roofGroup);
  scene.add(stadiumGroup);
}

// ============================================================================
// 2. ARQUITECTURA EXTERIOR
// ============================================================================
function buildStadiumExterior() {
  disposeGroup(exteriorGroup);
  exteriorGroup = new THREE.Group();
  exteriorGroup.visible = props.showExteriorEnvironment;

  const homeZ = SOBERANIA_DIMENSIONS.homeZ;

  const plazaFloor = new THREE.Mesh(
    new THREE.PlaneGeometry(360, 360),
    new THREE.MeshStandardMaterial({ color: '#1b2028', roughness: 0.92 })
  );
  plazaFloor.rotation.x = -Math.PI / 2;
  plazaFloor.position.y = -0.05;
  exteriorGroup.add(plazaFloor);

  const parkGrassMat = new THREE.MeshStandardMaterial({ color: '#14532d', roughness: 0.9 });
  const parkRing = new THREE.Mesh(new THREE.RingGeometry(132, 180, 40), parkGrassMat);
  parkRing.rotation.x = -Math.PI / 2;
  parkRing.position.set(0, -0.03, 5);
  exteriorGroup.add(parkRing);

  const facadeWhiteMat = new THREE.MeshStandardMaterial({ color: '#f8fafc', roughness: 0.46 });
  const concourseDeckMat = new THREE.MeshStandardMaterial({ color: '#cbd5e1', roughness: 0.65 });
  const columnMat = new THREE.MeshStandardMaterial({ color: '#e2e8f0', roughness: 0.4 });
  const lobbyGlassMat = new THREE.MeshStandardMaterial({
    color: '#0c4a6e',
    roughness: 0.15,
    metalness: 0.78
  });
  const latticeMat = new THREE.MeshStandardMaterial({
    color: '#94a3b8',
    wireframe: true
  });
  const redBannerMat = new THREE.MeshStandardMaterial({ color: '#dc2626', roughness: 0.5 });

  const wallPanelGeo = new THREE.BoxGeometry(4.4, 19.6, 1.2);
  const deckSlabGeo = new THREE.BoxGeometry(4.6, 0.65, 6.2);
  const pillarGeo = new THREE.BoxGeometry(0.95, 21.0, 2.3);
  const glassFacadeGeo = new THREE.BoxGeometry(3.8, 13.5, 1.45);
  const latticeBandGeo = new THREE.BoxGeometry(4.2, 3.2, 0.35, 4, 2, 1);

  const extSegments = 24;
  for (let i = 0; i < extSegments; i++) {
    const theta = -0.94 + ((i + 0.5) / extSegments) * 1.88;
    const rWall = 50.2;
    const wx = Math.sin(theta) * rWall;
    const wz = homeZ + Math.cos(theta) * rWall;

    const wallPanel = new THREE.Mesh(wallPanelGeo, facadeWhiteMat);
    wallPanel.position.set(wx, 9.8, wz);
    wallPanel.rotation.y = theta;

    const deckSlab = new THREE.Mesh(deckSlabGeo, concourseDeckMat);
    deckSlab.position.set(Math.sin(theta) * 47.8, 9.4, homeZ + Math.cos(theta) * 47.8);
    deckSlab.rotation.y = theta;

    const pillar = new THREE.Mesh(pillarGeo, columnMat);
    pillar.position.set(Math.sin(theta) * 51.0, 10.5, homeZ + Math.cos(theta) * 51.0);
    pillar.rotation.y = theta;

    const lattice = new THREE.Mesh(latticeBandGeo, latticeMat);
    lattice.position.set(Math.sin(theta) * 50.6, 18.8, homeZ + Math.cos(theta) * 50.6);
    lattice.rotation.y = theta;

    if (Math.abs(theta) < 0.38) {
      const glassFacade = new THREE.Mesh(glassFacadeGeo, lobbyGlassMat);
      glassFacade.position.set(wx, 7.2, wz);
      glassFacade.rotation.y = theta;
      exteriorGroup.add(glassFacade);
    }

    exteriorGroup.add(wallPanel, deckSlab, pillar, lattice);
  }

  const signTex = getMainFacadeSignTexture();
  const signBoard = new THREE.Mesh(
    new THREE.BoxGeometry(26.0, 3.5, 0.5),
    new THREE.MeshStandardMaterial({ map: signTex, roughness: 0.35 })
  );
  signBoard.position.set(0, 11.4, homeZ + 53.6);
  exteriorGroup.add(signBoard);

  [-1, 1].forEach((side) => {
    const sidePav = new THREE.Mesh(new THREE.BoxGeometry(15.5, 4.4, 6.6), facadeWhiteMat);
    sidePav.position.set(side * 28.5, 9.6, homeZ + 43.5);
    sidePav.rotation.y = -side * 0.56;
    exteriorGroup.add(sidePav);
  });

  const wingColGeo = new THREE.BoxGeometry(0.9, 20.0, 2.2);
  const buildWingExteriorWall = (sideSign, alongStart, alongEnd) => {
    const span = alongEnd - alongStart;
    const midAlong = (alongStart + alongEnd) / 2;
    const lat = 43.8;

    const dirAlongX = sideSign * Math.SQRT1_2;
    const dirAlongZ = -Math.SQRT1_2;
    const dirOutX = sideSign * Math.SQRT1_2;
    const dirOutZ = Math.SQRT1_2;

    const wx = dirAlongX * midAlong + dirOutX * lat;
    const wz = homeZ + dirAlongZ * midAlong + dirOutZ * lat;

    const wingWall = new THREE.Mesh(new THREE.BoxGeometry(span, 18.8, 1.3), facadeWhiteMat);
    wingWall.position.set(wx, 9.4, wz);
    wingWall.rotation.y = sideSign * (Math.PI / 4);

    const wingDeck = new THREE.Mesh(new THREE.BoxGeometry(span, 0.65, 4.5), concourseDeckMat);
    wingDeck.position.set(
      dirAlongX * midAlong + dirOutX * 42.4,
      9.4,
      homeZ + dirAlongZ * midAlong + dirOutZ * 42.4
    );
    wingDeck.rotation.y = sideSign * (Math.PI / 4);

    exteriorGroup.add(wingWall, wingDeck);

    for (let a = alongStart; a <= alongEnd; a += 6) {
      const px = dirAlongX * a + dirOutX * (lat + 0.8);
      const pz = homeZ + dirAlongZ * a + dirOutZ * (lat + 0.8);
      const col = new THREE.Mesh(wingColGeo, columnMat);
      col.position.set(px, 10.0, pz);
      col.rotation.y = sideSign * (Math.PI / 4);
      exteriorGroup.add(col);
    }
  };

  buildWingExteriorWall(-1, 18, 74);
  buildWingExteriorWall(1, 18, 66);

  const lfExtGroup = new THREE.Group();
  const lfMidAlong = 92.6;
  const lfExtLat = 26.8;
  lfExtGroup.position.set(
    -Math.SQRT1_2 * lfMidAlong - Math.SQRT1_2 * lfExtLat,
    0,
    homeZ - Math.SQRT1_2 * lfMidAlong + Math.SQRT1_2 * lfExtLat
  );
  lfExtGroup.rotation.y = -Math.PI / 4;

  const lfBackWall = new THREE.Mesh(new THREE.BoxGeometry(23.8, 13.8, 1.3), facadeWhiteMat);
  lfBackWall.position.y = 6.9;
  lfExtGroup.add(lfBackWall);

  const lfStair = new THREE.Mesh(new THREE.BoxGeometry(11.5, 1.4, 2.2), facadeWhiteMat);
  lfStair.position.set(5.5, 4.8, 1.6);
  lfStair.rotation.z = -0.52;
  lfExtGroup.add(lfStair);

  const lfBannerGeo = new THREE.BoxGeometry(1.3, 6.2, 0.2);
  for (const bx of [-7.5, -2.5, 2.5, 7.5]) {
    const b = new THREE.Mesh(lfBannerGeo, redBannerMat);
    b.position.set(bx, 7.2, 0.72);
    lfExtGroup.add(b);
  }
  exteriorGroup.add(lfExtGroup);

  const rfExtGroup = new THREE.Group();
  const rfMidAlong = 89.0;
  const rfExtLat = 28.0;
  rfExtGroup.position.set(
    Math.SQRT1_2 * rfMidAlong + Math.SQRT1_2 * rfExtLat,
    0,
    homeZ - Math.SQRT1_2 * rfMidAlong + Math.SQRT1_2 * rfExtLat
  );
  rfExtGroup.rotation.y = Math.PI / 4;

  const rfBackWall = new THREE.Mesh(new THREE.BoxGeometry(31.8, 15.2, 1.3), facadeWhiteMat);
  rfBackWall.position.y = 7.6;
  rfExtGroup.add(rfBackWall);
  exteriorGroup.add(rfExtGroup);

  const mainPlaza = new THREE.Mesh(
    new THREE.BoxGeometry(74, 0.22, 38),
    new THREE.MeshStandardMaterial({ color: '#cbd5e1', roughness: 0.72 })
  );
  mainPlaza.position.set(0, 0.11, homeZ + 70);
  exteriorGroup.add(mainPlaza);

  const yellowCurbMat = new THREE.MeshStandardMaterial({ color: '#facc15', roughness: 0.45 });
  const islandTurfMat = new THREE.MeshStandardMaterial({ color: '#15803d', roughness: 0.85 });

  [-26, -9, 9, 26].forEach((ix, idx) => {
    const islandGroup = new THREE.Group();
    islandGroup.position.set(ix, 0.24, homeZ + 76 + (idx % 2) * 3);
    islandGroup.rotation.y = (idx - 1.5) * 0.22;

    const curb = new THREE.Mesh(new THREE.BoxGeometry(10.5, 0.24, 6.2), yellowCurbMat);
    const turf = new THREE.Mesh(new THREE.BoxGeometry(9.4, 0.28, 5.1), islandTurfMat);
    islandGroup.add(curb, turf);
    exteriorGroup.add(islandGroup);
  });

  const parkingLot = new THREE.Mesh(
    new THREE.BoxGeometry(44, 0.12, 68),
    new THREE.MeshStandardMaterial({ color: '#111827', roughness: 0.9 })
  );
  parkingLot.position.set(106, 0.06, 38);
  exteriorGroup.add(parkingLot);

  const carMaterials = ['#f8fafc', '#94a3b8', '#334155', '#1e293b'].map(
    (c) => new THREE.MeshStandardMaterial({ color: c, roughness: 0.4 })
  );
  const carGeo = new THREE.BoxGeometry(2.1, 1.35, 4.2);
  for (let row = 0; row < 4; row++) {
    for (let col = 0; col < 8; col++) {
      if ((row + col) % 3 === 0) continue;
      const car = new THREE.Mesh(carGeo, carMaterials[(row + col) % carMaterials.length]);
      car.position.set(92 + row * 9.5, 0.72, 12 + col * 7.2);
      exteriorGroup.add(car);
    }
  }

  const treeOfLifeConfigs = [
    { x: 112, z: -65, color: '#ef4444' },
    { x: 122, z: -32, color: '#22d3ee' },
    { x: 132, z: 2, color: '#e879f9' }
  ];
  treeOfLifeConfigs.forEach(({ x, z, color }) => {
    const tolMat = new THREE.MeshStandardMaterial({
      color,
      emissive: color,
      emissiveIntensity: 1.8,
      roughness: 0.2
    });
    const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.45, 0.85, 8.5, 8), tolMat);
    trunk.position.set(x, 4.25, z);
    const canopy = new THREE.Mesh(new THREE.TorusGeometry(4.2, 0.42, 8, 20), tolMat);
    canopy.position.set(x, 10.5, z);
    canopy.rotation.y = 0.45;
    exteriorGroup.add(trunk, canopy);
  });

  const trunkMat = new THREE.MeshStandardMaterial({ color: '#451a03' });
  const foliageMat = new THREE.MeshStandardMaterial({ color: '#15803d', roughness: 0.85 });
  const trunkGeo = new THREE.CylinderGeometry(0.35, 0.5, 3.2, 8);
  const crownGeo = new THREE.DodecahedronGeometry(2.8, 1);

  const treeCoords = [
    [-72, 85],
    [-55, 98],
    [-32, 108],
    [32, 108],
    [55, 98],
    [72, 85],
    [-112, 22],
    [-118, 52],
    [132, 34],
    [132, 68]
  ];
  treeCoords.forEach(([tx, tz]) => {
    const trunk = new THREE.Mesh(trunkGeo, trunkMat);
    trunk.position.set(tx, 1.6, tz);
    const crown = new THREE.Mesh(crownGeo, foliageMat);
    crown.position.set(tx, 4.6, tz);
    exteriorGroup.add(trunk, crown);
  });

  scene.add(exteriorGroup);
}

// ============================================================================
// 3. ELEMENTOS ESPECIALES POR TIPO DE EVENTO
// ============================================================================
function buildEventOverlay() {
  disposeGroup(eventOverlayGroup);
  eventOverlayGroup = new THREE.Group();

  if (props.eventType === 'concert') {
    const stageDeck = new THREE.Mesh(
      new THREE.BoxGeometry(30, 2.2, 14),
      new THREE.MeshStandardMaterial({ color: '#09090b', roughness: 0.35, metalness: 0.4 })
    );
    stageDeck.position.set(0, 1.1, -54);

    const stageBackdrop = new THREE.Mesh(
      new THREE.BoxGeometry(28, 11.5, 0.8),
      new THREE.MeshStandardMaterial({
        color: '#1e1b4b',
        emissive: '#d4af37',
        emissiveIntensity: 0.35
      })
    );
    stageBackdrop.position.set(0, 7.5, -60.5);

    eventOverlayGroup.add(stageDeck, stageBackdrop);
  } else if (props.eventType === 'derby') {
    const cage = new THREE.Mesh(
      new THREE.BoxGeometry(5.5, 3.2, 6.5),
      new THREE.MeshStandardMaterial({
        color: '#38bdf8',
        transparent: true,
        opacity: 0.25,
        wireframe: true
      })
    );
    cage.position.set(0, 1.6, SOBERANIA_DIMENSIONS.homeZ);
    eventOverlayGroup.add(cage);
  }

  scene.add(eventOverlayGroup);
}

// ============================================================================
// 4. BUTACAS INSTANCIADAS + RESALTE DE ÁREA
// ============================================================================
function setSeatShellMatrix(index, seat, hidden = false) {
  if (!seatShellMesh) return;
  if (hidden) {
    tempPos.set(seat.x, -200, seat.z);
    tempScale.set(0.0001, 0.0001, 0.0001);
    tempQuat.identity();
    tempMatrix.compose(tempPos, tempQuat, tempScale);
    seatShellMesh.setMatrixAt(index, tempMatrix);
    tempScale.set(1, 1, 1);
  } else {
    tempPos.set(seat.x, seat.y, seat.z);
    tempEuler.set(0, seat.yaw, 0);
    tempQuat.setFromEuler(tempEuler);
    tempMatrix.compose(tempPos, tempQuat, tempScale);
    seatShellMesh.setMatrixAt(index, tempMatrix);
  }
}

function buildInstancedSeats() {
  [seatShellMesh, seatFrameMesh].forEach((m) => {
    if (m) {
      scene.remove(m);
      m.geometry.dispose();
      m.material.dispose();
    }
  });
  hiddenSeatIndex = -1;

  const rawSeats = toRaw(props.seats);
  const count = rawSeats.length;
  if (count === 0) return;

  const shellGeo = createOptimizedSeatShellGeometry();
  const frameGeo = createOptimizedSeatFrameGeometry();

  const shellMat = new THREE.MeshStandardMaterial({ roughness: 0.4, metalness: 0.12 });
  const frameMat = new THREE.MeshStandardMaterial({ color: '#111827', roughness: 0.65, metalness: 0.35 });

  seatShellMesh = new THREE.InstancedMesh(shellGeo, shellMat, count);
  seatFrameMesh = new THREE.InstancedMesh(frameGeo, frameMat, count);

  for (let i = 0; i < count; i++) {
    const s = rawSeats[i];
    tempPos.set(s.x, s.y, s.z);
    tempEuler.set(0, s.yaw, 0);
    tempQuat.setFromEuler(tempEuler);
    tempMatrix.compose(tempPos, tempQuat, tempScale);

    seatFrameMesh.setMatrixAt(i, tempMatrix);
    seatShellMesh.setMatrixAt(i, tempMatrix);
  }

  seatFrameMesh.instanceMatrix.needsUpdate = true;
  seatShellMesh.instanceMatrix.needsUpdate = true;
  seatFrameMesh.computeBoundingSphere();
  seatShellMesh.computeBoundingSphere();

  updateSeatColors();
  scene.add(seatFrameMesh, seatShellMesh);
}

function updateSeatColors() {
  if (!seatShellMesh) return;
  const rawSeats = toRaw(props.seats);
  const selId = props.selectedSeat?.id;
  const hlSector = props.highlightedSectorId;

  for (let i = 0; i < rawSeats.length; i++) {
    const s = rawSeats[i];
    if (s.id === selId) {
      tempColor.set('#10b981');
    } else if (s.blocked) {
      tempColor.set('#1e293b');
    } else if (hlSector) {
      if (s.sectorId === hlSector) {
        tempColor.set('#fbbf24');
      } else {
        tempColor.set(s.baseColor).multiplyScalar(0.38);
      }
    } else {
      tempColor.set(s.baseColor);
    }
    seatShellMesh.setColorAt(i, tempColor);
  }

  if (seatShellMesh.instanceColor) {
    seatShellMesh.instanceColor.needsUpdate = true;
  }
}

// ============================================================================
// 5. CÁMARA 360° Y RETORNO AL ÁREA CON ZOOM
// ============================================================================
function restoreHiddenSeat() {
  const rawSeats = toRaw(props.seats);
  if (hiddenSeatIndex >= 0 && rawSeats[hiddenSeatIndex] && seatShellMesh) {
    setSeatShellMatrix(hiddenSeatIndex, rawSeats[hiddenSeatIndex], false);
    seatShellMesh.instanceMatrix.needsUpdate = true;
    hiddenSeatIndex = -1;
  }
}

function enterSeat360(seat) {
  if (!seat || !camera || !controls) return;

  if (cameraMode.value === 'orbit') {
    preSeatCameraState = {
      pos: camera.position.clone(),
      target: controls.target.clone()
    };
  }

  cameraTransition = null;
  cameraMode.value = 'seat360';
  controls.enabled = false;
  hoveredSeat.value = null;

  restoreHiddenSeat();
  const rawSeats = toRaw(props.seats);
  const seatIdx = rawSeats.findIndex((s) => s.id === seat.id);
  if (seatIdx >= 0 && seatShellMesh) {
    setSeatShellMatrix(seatIdx, seat, true);
    seatShellMesh.instanceMatrix.needsUpdate = true;
    hiddenSeatIndex = seatIdx;
  }

  const sinY = Math.sin(seat.yaw);
  const cosY = Math.cos(seat.yaw);
  const eyeX = seat.x + sinY * 0.18;
  const eyeY = seat.y + 1.18;
  const eyeZ = seat.z + cosY * 0.18;
  camera.position.set(eyeX, eyeY, eyeZ);

  const target = SOBERANIA_EVENTS[props.eventType]?.focalTarget || { x: 0, y: 0.9, z: 21.5 };
  const dx = target.x - eyeX;
  const dy = target.y - eyeY;
  const dz = target.z - eyeZ;
  const horizDist = Math.hypot(dx, dz);

  baseSeatYaw = Math.atan2(-dx, -dz);
  headYaw = baseSeatYaw;
  headPitch = Math.max(-0.48, Math.min(0.42, Math.atan2(dy, horizDist)));

  camera.fov = firstPersonFov.value;
  camera.updateProjectionMatrix();
  applyFirstPersonRotation();
}

function exitSeat360() {
  restoreHiddenSeat();
  cameraMode.value = 'orbit';
  if (!camera || !controls) return;

  camera.fov = 48;
  camera.updateProjectionMatrix();
  controls.enabled = true;

  if (preSeatCameraState) {
    const saved = preSeatCameraState;
    preSeatCameraState = null;
    startCameraTransition(saved.pos, saved.target, 550);
  } else if (props.highlightedSectorId) {
    focusOnSector(props.highlightedSectorId);
  } else {
    startCameraTransition(new THREE.Vector3(0, 74, 134), new THREE.Vector3(0, 6, 4), 600);
  }

  emit('exit-seat-view');
}

function applyFirstPersonRotation() {
  if (!camera) return;
  camera.rotation.order = 'YXZ';
  camera.rotation.y = headYaw;
  camera.rotation.x = headPitch;
  camera.rotation.z = 0;
}

function lookPreset(dir) {
  if (!isSeated360.value) return;
  if (dir === 'focal') {
    const seat = props.selectedSeat;
    const sinY = Math.sin(seat.yaw);
    const cosY = Math.cos(seat.yaw);
    const target = SOBERANIA_EVENTS[props.eventType]?.focalTarget || { x: 0, y: 0.9, z: 21.5 };
    const dx = target.x - (seat.x + sinY * 0.18);
    const dy = target.y - (seat.y + 1.18);
    const dz = target.z - (seat.z + cosY * 0.18);
    headYaw = Math.atan2(-dx, -dz);
    headPitch = Math.atan2(dy, Math.hypot(dx, dz));
  } else if (dir === 'left') {
    headYaw = baseSeatYaw + Math.PI / 2;
    headPitch = 0;
  } else if (dir === 'right') {
    headYaw = baseSeatYaw - Math.PI / 2;
    headPitch = 0;
  } else if (dir === 'back') {
    headYaw = baseSeatYaw + Math.PI;
    headPitch = 0.1;
  }
  applyFirstPersonRotation();
}

function setCameraViewPreset(preset) {
  if (isSeated360.value) {
    preSeatCameraState = null;
    exitSeat360();
  }
  if (!camera || !controls) return;

  if (preset === 'panoramic') {
    startCameraTransition(new THREE.Vector3(0, 74, 134), new THREE.Vector3(0, 6, 4), 650);
  } else if (preset === 'exterior') {
    startCameraTransition(new THREE.Vector3(62, 34, 148), new THREE.Vector3(0, 10, 56), 650);
  } else if (preset === 'top') {
    startCameraTransition(new THREE.Vector3(0, 180, 0), new THREE.Vector3(0, 0, -0.1), 650);
  } else if (preset === 'homeplate') {
    startCameraTransition(new THREE.Vector3(0, 11, 66), new THREE.Vector3(0, 2, -25), 650);
  } else if (preset === 'outfield') {
    startCameraTransition(new THREE.Vector3(22, 26, -88), new THREE.Vector3(0, 10, 42), 650);
  }
}

// ============================================================================
// 6. INTERACCIÓN DE PUNTERO Y TECLADO
// ============================================================================
function pickSeatAtPointer(clientX, clientY) {
  if (!containerRef.value || !camera || !seatShellMesh) return null;
  const rect = containerRef.value.getBoundingClientRect();
  if (rect.width === 0 || rect.height === 0) return null;

  pointerNdc.x = ((clientX - rect.left) / rect.width) * 2 - 1;
  pointerNdc.y = -((clientY - rect.top) / rect.height) * 2 + 1;

  raycaster.setFromCamera(pointerNdc, camera);
  const hits = raycaster.intersectObject(seatShellMesh, false);
  if (hits.length > 0 && hits[0].instanceId !== undefined) {
    return toRaw(props.seats)[hits[0].instanceId] || null;
  }
  return null;
}

function onPointerDown(e) {
  if (cameraTransition && controls) {
    cameraTransition = null;
    controls.enableDamping = true;
  }
  pointerMoved = false;
  dragStart = { x: e.clientX, y: e.clientY };
  if (isSeated360.value) {
    isDraggingLook = true;
  }
}

function onPointerMove(e) {
  const dx = e.clientX - dragStart.x;
  const dy = e.clientY - dragStart.y;
  if (Math.hypot(dx, dy) > 5) {
    pointerMoved = true;
  }

  if (isSeated360.value) {
    if (isDraggingLook) {
      headYaw -= dx * 0.0045;
      headPitch = Math.max(-0.92, Math.min(0.85, headPitch - dy * 0.004));
      dragStart = { x: e.clientX, y: e.clientY };
      applyFirstPersonRotation();
    }
    return;
  }

  if (e.buttons !== 0) {
    if (hoveredSeat.value) hoveredSeat.value = null;
    return;
  }

  lastPointerEvent = { clientX: e.clientX, clientY: e.clientY };
  if (!hoverRafScheduled) {
    hoverRafScheduled = true;
    requestAnimationFrame(() => {
      hoverRafScheduled = false;
      if (isSeated360.value || !containerRef.value) return;
      const hitSeat = pickSeatAtPointer(lastPointerEvent.clientX, lastPointerEvent.clientY);
      hoveredSeat.value = hitSeat;
      if (hitSeat) {
        const rect = containerRef.value.getBoundingClientRect();
        hoverScreenPos.value = {
          x: lastPointerEvent.clientX - rect.left,
          y: lastPointerEvent.clientY - rect.top
        };
      }
    });
  }
}

function onPointerUp(e) {
  isDraggingLook = false;
  if (!pointerMoved) {
    const clickedSeat = pickSeatAtPointer(e.clientX, e.clientY);
    if (clickedSeat && !clickedSeat.blocked) {
      emit('select-seat', clickedSeat);
    }
  }
}

function onWheel(e) {
  if (cameraTransition && controls) {
    cameraTransition = null;
    controls.enableDamping = true;
  }
  if (!isSeated360.value || !camera) return;
  e.preventDefault();
  firstPersonFov.value = Math.min(88, Math.max(36, firstPersonFov.value + e.deltaY * 0.03));
  camera.fov = firstPersonFov.value;
  camera.updateProjectionMatrix();
}

function onKeyDown(e) {
  if (!isSeated360.value) return;
  const step = 0.07;
  if (e.key === 'ArrowLeft') {
    headYaw += step;
    applyFirstPersonRotation();
  } else if (e.key === 'ArrowRight') {
    headYaw -= step;
    applyFirstPersonRotation();
  } else if (e.key === 'ArrowUp') {
    headPitch = Math.min(0.85, headPitch + step * 0.7);
    applyFirstPersonRotation();
  } else if (e.key === 'ArrowDown') {
    headPitch = Math.max(-0.92, headPitch - step * 0.7);
    applyFirstPersonRotation();
  } else if (e.key === 'Escape') {
    exitSeat360();
  }
}

// ============================================================================
// 7. INICIALIZACIÓN THREE.JS
// ============================================================================
function handleResize() {
  if (!containerRef.value || !renderer || !camera) return;
  const { width, height, aspect } = getSafeContainerSize(containerRef.value);
  camera.aspect = aspect;
  camera.updateProjectionMatrix();
  renderer.setSize(width, height, false);
}

function initThreeScene() {
  const container = containerRef.value;
  if (!container) return;

  const { width, height, aspect } = getSafeContainerSize(container);

  scene = new THREE.Scene();
  scene.background = new THREE.Color(SOBERANIA_EVENTS[props.eventType]?.skyColor || '#070b14');
  scene.fog = new THREE.FogExp2('#070b14', 0.0017);

  camera = new THREE.PerspectiveCamera(48, aspect, 0.25, 540);
  camera.position.set(0, 74, 134);

  renderer = new THREE.WebGLRenderer({
    antialias: true,
    powerPreference: 'high-performance',
    stencil: false
  });
  renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.5));
  renderer.setSize(width, height, false);
  renderer.domElement.style.width = '100%';
  renderer.domElement.style.height = '100%';
  renderer.domElement.style.display = 'block';
  renderer.toneMapping = THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure = 1.12;
  container.appendChild(renderer.domElement);

  controls = new OrbitControls(camera, renderer.domElement);
  controls.enableDamping = true;
  controls.dampingFactor = 0.07;
  controls.maxPolarAngle = Math.PI / 2 - 0.025;
  controls.minDistance = 4;
  controls.maxDistance = 250;
  controls.target.set(0, 6, 4);

  ambientLight = new THREE.AmbientLight('#cbd5e1', 0.95);
  scene.add(ambientLight);

  const hemiLight = new THREE.HemisphereLight('#e0f2fe', '#0f172a', 0.7);
  scene.add(hemiLight);

  const lightCoords = [
    [-46, 36, 78],
    [46, 36, 78],
    [-76, 36, 12],
    [76, 36, 12],
    [0, 38, -72]
  ];
  towerLights = lightCoords.map(([lx, ly, lz]) => {
    const pt = new THREE.PointLight('#fefce8', 1750, 260, 1.25);
    pt.position.set(lx, ly, lz);
    scene.add(pt);
    return pt;
  });

  buildStadiumInterior();
  buildStadiumExterior();
  buildEventOverlay();
  buildInstancedSeats();

  if (props.highlightedSectorId) {
    focusOnSector(props.highlightedSectorId);
  }

  resizeObserver = new ResizeObserver(() => handleResize());
  resizeObserver.observe(container);

  const animate = (now) => {
    animFrameId = requestAnimationFrame(animate);

    if (cameraTransition && controls && controls.enabled) {
      const elapsed = now - cameraTransition.startTime;
      const t = Math.min(1, elapsed / cameraTransition.duration);
      const ease = 1 - Math.pow(1 - t, 3);

      camera.position.lerpVectors(cameraTransition.startPos, cameraTransition.endPos, ease);
      controls.target.lerpVectors(cameraTransition.startTarget, cameraTransition.endTarget, ease);
      controls.update();

      if (t >= 1) {
        cameraTransition = null;
        controls.enableDamping = true;
      }
    } else if (controls && controls.enabled) {
      controls.update();
    }

    renderer.render(scene, camera);
  };
  animFrameId = requestAnimationFrame(animate);
}

watch(
  () => props.selectedSeat,
  (seat) => {
    updateSeatColors();
    if (seat) {
      enterSeat360(seat);
    } else if (cameraMode.value === 'seat360') {
      exitSeat360();
    }
  }
);

watch(
  () => [props.highlightedSectorId, props.focusNonce],
  ([sectorId]) => {
    updateSeatColors();
    if (sectorId) {
      focusOnSector(sectorId);
    } else if (!isSeated360.value) {
      preSeatCameraState = null;
      setCameraViewPreset('panoramic');
    }
  }
);

watch(
  () => props.seats,
  () => {
    buildInstancedSeats();
  }
);

watch(
  () => props.eventType,
  (nextType) => {
    if (scene) {
      scene.background = new THREE.Color(SOBERANIA_EVENTS[nextType]?.skyColor || '#070b14');
    }
    buildStadiumInterior();
    buildEventOverlay();
    if (props.selectedSeat) {
      enterSeat360(props.selectedSeat);
    }
  }
);

watch(
  () => props.showGrandstandRoof,
  (val) => {
    if (roofGroup) roofGroup.visible = val;
  }
);

watch(
  () => props.showExteriorEnvironment,
  (val) => {
    if (exteriorGroup) exteriorGroup.visible = val;
  }
);

watch(
  () => props.stadiumLightsOn,
  (isOn) => {
    if (ambientLight) ambientLight.intensity = isOn ? 0.95 : 0.28;
    towerLights.forEach((l) => {
      l.intensity = isOn ? 1750 : 240;
    });
  }
);

onMounted(() => {
  initThreeScene();
  window.addEventListener('keydown', onKeyDown);
});

onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKeyDown);
  if (resizeObserver) resizeObserver.disconnect();
  if (animFrameId) cancelAnimationFrame(animFrameId);
  if (controls) controls.dispose();
  disposeGroup(stadiumGroup);
  disposeGroup(exteriorGroup);
  disposeGroup(eventOverlayGroup);
  if (renderer) {
    renderer.dispose();
    renderer.domElement?.remove();
  }
});
</script>

<template>
  <div class="relative w-full h-[700px] rounded-2xl overflow-hidden border border-slate-800 bg-slate-950 select-none">
    <div
      ref="containerRef"
      @pointerdown="onPointerDown"
      @pointermove="onPointerMove"
      @pointerup="onPointerUp"
      @wheel="onWheel"
      :class="[
        'w-full h-full',
        isSeated360 ? 'cursor-grab active:cursor-grabbing' : hoveredSeat ? 'cursor-pointer' : 'cursor-grab'
      ]"
    ></div>

    <!-- Tooltip flotante -->
    <div
      v-if="hoveredSeat && !isSeated360"
      class="pointer-events-none absolute z-30 -translate-x-1/2 -translate-y-full -mt-3 px-3 py-2 rounded-xl bg-slate-950/95 border border-[#D4AF37]/80 text-xs text-slate-100 shadow-2xl backdrop-blur-md whitespace-nowrap"
      :style="{ left: `${hoverScreenPos.x}px`, top: `${hoverScreenPos.y}px` }"
    >
      <div class="font-bold text-[#E6C55A]">{{ hoveredSeat.sectorName }}</div>
      <div class="text-[11px] text-slate-300 mt-0.5">
        Fila <strong class="text-white">{{ hoveredSeat.row }}</strong> • Asiento
        <strong class="text-white">#{{ hoveredSeat.number }}</strong>
        <span class="ml-1.5 text-slate-400">(Elev. {{ hoveredSeat.y }}m)</span>
      </div>
      <div v-if="hoveredSeat.blocked" class="text-[10px] text-amber-400 font-semibold mt-0.5">
        ⚠ Visibilidad obstruida por escenario
      </div>
      <div v-else class="text-[10px] text-emerald-400 mt-0.5">
        Clic para entrar en vista 360° desde esta butaca
      </div>
    </div>

    <!-- HUD Superior Izquierdo con Flecha Atrás -->
    <div class="absolute top-4 left-4 z-20 flex flex-wrap items-center gap-2.5">
      <button
        v-if="isSeated360"
        type="button"
        @click="exitSeat360"
        title="Regresar a la vista de gradería (Esc)"
        class="group flex items-center gap-2 px-3.5 py-2 rounded-xl bg-[#D4AF37] hover:bg-[#E8CC75] text-[#090a0d] font-bold text-xs shadow-xl transition-all cursor-pointer"
      >
        <svg
          class="w-4 h-4 transition-transform group-hover:-translate-x-0.5"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2.5"
          stroke-linecap="round"
          stroke-linejoin="round"
        >
          <path d="M19 12H5" />
          <path d="m12 19-7-7 7-7" />
        </svg>
        <span>Regresar</span>
      </button>

      <div class="flex flex-wrap items-center gap-2 bg-slate-950/85 border border-slate-700/80 backdrop-blur-md px-3.5 py-2 rounded-xl text-xs text-slate-200 shadow-xl">
        <span
          :class="[
            'w-2.5 h-2.5 rounded-full',
            isSeated360 ? 'bg-emerald-400 animate-pulse' : highlightedSectorId ? 'bg-amber-400 animate-pulse' : 'bg-[#D4AF37]'
          ]"
        ></span>
        <template v-if="isSeated360">
          <span>
            Vista 360° en <strong class="text-emerald-400">{{ selectedSeat.sectorName }}</strong>
            • Fila <strong>{{ selectedSeat.row }}</strong> • Silla <strong>#{{ selectedSeat.number }}</strong>
          </span>
        </template>
        <template v-else-if="highlightedSectorId">
          <span>
            Área enfocada: <strong class="text-amber-300">{{ highlightedSectorId }}</strong> • Selecciona cualquier butaca dorada
          </span>
          <button
            type="button"
            @click="emit('clear-sector')"
            class="ml-1.5 px-2 py-0.5 rounded bg-slate-800 hover:bg-slate-700 text-[11px] text-amber-300 border border-amber-400/30 transition cursor-pointer"
          >
            Ver todo
          </button>
        </template>
        <template v-else>
          <span>
            <strong>Estadio Nacional Soberanía</strong> • {{ seats.length.toLocaleString() }} butacas 3D mapeadas
          </span>
        </template>
      </div>
    </div>

    <!-- Barra Inferior de Cámaras -->
    <div class="absolute bottom-4 left-4 z-20 flex flex-wrap items-center gap-1.5 bg-slate-950/85 border border-slate-700/80 backdrop-blur-md p-1.5 rounded-xl text-xs text-slate-200 shadow-xl">
      <template v-if="isSeated360">
        <button
          type="button"
          @click="exitSeat360"
          class="flex items-center gap-1.5 px-3 py-1 rounded-lg bg-[#D4AF37] hover:bg-[#E8CC75] text-black font-bold transition cursor-pointer"
        >
          <span>←</span>
          <span>Regresar al Área</span>
        </button>
        <span class="px-2 py-1 text-emerald-400 font-semibold border-r border-slate-800">
          👁 Vista Real 360°
        </span>
        <button
          type="button"
          @click="lookPreset('left')"
          class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 transition cursor-pointer"
        >
          ← 3ra Base
        </button>
        <button
          type="button"
          @click="lookPreset('focal')"
          class="px-2.5 py-1 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white font-semibold transition cursor-pointer"
        >
          Mirar al Diamante
        </button>
        <button
          type="button"
          @click="lookPreset('right')"
          class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 transition cursor-pointer"
        >
          1ra Base →
        </button>
        <button
          type="button"
          @click="lookPreset('back')"
          class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 transition cursor-pointer"
        >
          Gradas Atrás ↻
        </button>
      </template>

      <template v-else>
        <span class="px-2 py-1 text-[#D4AF37] font-semibold border-r border-slate-800">
          🎥 Cámaras del Estadio
        </span>
        <button
          type="button"
          @click="setCameraViewPreset('panoramic')"
          class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 transition cursor-pointer"
        >
          Panorámica
        </button>
        <button
          type="button"
          @click="setCameraViewPreset('exterior')"
          class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 transition cursor-pointer text-[#E6C55A]"
        >
          Fachada Exterior
        </button>
        <button
          type="button"
          @click="setCameraViewPreset('homeplate')"
          class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 transition cursor-pointer"
        >
          Desde Home Plate
        </button>
        <button
          type="button"
          @click="setCameraViewPreset('outfield')"
          class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 transition cursor-pointer"
        >
          Desde Jardín Central
        </button>
        <button
          type="button"
          @click="setCameraViewPreset('top')"
          class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 transition cursor-pointer"
        >
          Cenital
        </button>
      </template>
    </div>
  </div>
</template>