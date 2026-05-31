# Three.js 冰棱镜面板 — 实现计划

> **For agentic workers:** Use superpowers:subagent-driven-development to implement this plan.

**Goal:** 用 Three.js 重建冰棱镜个人介绍页——真实3D冰块几何体、物理玻璃材质、自定义棱镜色散 shader、GSAP动画编排、DOM文字 overlay。视觉结果对齐当前 CSS 版本但拥有真正的3D深度。

**Architecture:** 单 index.html。Three.js CDN (import map) 渲染3D场景，GSAP CDN 编排动画，CSS DOM overlay 承载文字和棱镜色散。四层协作：Three.js 3D场景层 → DOM 文字 overlay 层（3D→屏幕投影追踪）→ DOM 棱镜色散层 → CSS 自定义光标/导航/底部层。

**Tech Stack:** Three.js 0.170 (import map), GSAP 3.12 (CDN), Vanilla JS, 单文件 index.html

---

## 文件结构

```
index.html  — 完全重写，~600行
  <style>       — 背景渐变、DOM overlay样式、导航、光标、响应式
  <svg>         — 冰霜滤镜（保留feTurbulence→用于粗度图）
  <canvas>      — Three.js渲染目标
  <div overlay> — 文字标签（5组）+ 棱镜色散（1个主）
  <header>      — 品牌标识
  <footer>      — 底部文字
  <script map>  — Three.js import
  <script gsap> — GSAP CDN
  <script module> — 主逻辑
```

---

### Task 1: HTML骨架 — CDN引入 + CSS基础 + DOM结构 + SVG滤镜

保留当前 CSS 版本中以下部分，其余替换：
- 背景渐变（body 三个 radial-gradient + #f4f6fa）
- SVG ice-frost 滤镜
- .brand, .footer-overlay, .custom-cursor 样式
- 响应式断点

新增：
- `#three-canvas` — 固定全屏 canvas
- `.block-label` — 文字 overlay 容器（取代原来的 .megalith-text / .ice-float-text）
- `.prism-edge` — 棱镜色散 overlay（仅主冰块）
- 所有内容冰块 DOM 元素移除（由 Three.js 渲染）
- 保留品牌、底部、光标 DOM

```html
<!-- 文字 overlays -->
<div class="block-label" id="label-main">...</div>
<div class="block-label" id="label-status">...</div>
<div class="block-label" id="label-plan">...</div>
<div class="block-label" id="label-tags">...</div>
<div class="block-label" id="label-blog">...</div>
<div class="block-label" id="label-dash">...</div>
<!-- 棱镜色散 overlay -->
<div class="prism-edge" id="prismEdgeMain"></div>
```

---

### Task 2: Three.js 场景初始化 — 渲染器/相机/灯光

```javascript
import * as THREE from 'three';

// 渲染器
const renderer = new THREE.WebGLRenderer({
  canvas: document.getElementById('three-canvas'),
  alpha: true,
  antialias: true,
  powerPreference: 'high-performance',
});
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.1;

// 场景 + 珍珠白背景
const scene = new THREE.Scene();
scene.background = new THREE.Color('#f4f6fa');
scene.fog = new THREE.Fog('#f4f6fa', 10, 40);

// 相机
const camera = new THREE.PerspectiveCamera(50, w()/h(), 0.1, 100);
camera.position.set(0, 0.5, 9);
camera.lookAt(0, 0, 0);

// 灯光
const ambientLight = new THREE.AmbientLight('#f0f4f8', 1.5);
const hemiLight = new THREE.HemisphereLight('#e0ecff', '#e8ecf2', 1.0);
const pointLight = new THREE.PointLight('#f8fcff', 60, 15, 1.3);
pointLight.position.set(2, 3, 6); // 初始位置（右上）

// 环境贴图（transmission材质必需）
const pmrem = new THREE.PMREMGenerator(renderer);
const envScene = new THREE.Scene();
envScene.background = new THREE.Color('#f4f6fa');
scene.environment = pmrem.fromScene(envScene, 0.04).texture;
```

---

### Task 3: 冰块几何体 — RoundedBoxGeometry 替代

Three.js 无内置 RoundedBoxGeometry，用 ExtrudeGeometry + RoundedRectShape 实现。

```javascript
function createRoundedBox(w, h, d, r, segs = 2) {
  // 使用 RoundedBoxGeometry 实现
  // 或：Shape 定义圆角矩形 → ExtrudeGeometry 挤出厚度
  const shape = new THREE.Shape();
  const x = -w/2, y = -h/2;
  shape.moveTo(x + r, y);
  shape.lineTo(x + w - r, y);
  shape.quadraticCurveTo(x + w, y, x + w, y + r);
  shape.lineTo(x + w, y + h - r);
  shape.quadraticCurveTo(x + w, y + h, x + w - r, y + h);
  shape.lineTo(x + r, y + h);
  shape.quadraticCurveTo(x, y + h, x, y + h - r);
  shape.lineTo(x, y + r);
  shape.quadraticCurveTo(x, y, x + r, y);
  
  const geo = new THREE.ExtrudeGeometry(shape, {
    depth: d, bevelEnabled: true, bevelThickness: r * 0.4,
    bevelSize: r * 0.3, bevelSegments: segs,
  });
  geo.center();
  return geo;
}
```

6个冰块数据（位置 + 尺寸）：
```javascript
const blockDefs = [
  // id,     w,    h,    d,   x,     y,     z,    rot
  ['main',   5.0,  4.0,  1.2, -2.5,  0.3,  -2.0,  -0.08],
  ['status', 1.6,  1.6,  0.8,  3.0,   1.8,   0.2,   0.07],
  ['plan',   1.5,  1.5,  0.7,  3.5,   0.2,   0.0,  -0.05],
  ['tags',   1.4,  1.4,  0.65, 2.8,  -1.2,  -0.8,   0.1],
  ['blog',   1.3,  1.3,  0.6,  -3.2,  -2.0,  -1.0,  -0.06],
  ['dash',   1.4,  1.4,  0.65, 0.5,  -2.5,  -0.5,   0.04],
];
```

---

### Task 4: 冰块材质 — MeshPhysicalMaterial + 冰霜粗度贴图

```javascript
// Canvas生成冰霜粗度贴图（白底+微噪点）
function createFrostRoughnessMap(size = 512) {
  const c = document.createElement('canvas');
  c.width = c.height = size;
  const ctx = c.getContext('2d');
  // 基底：淡灰白（roughness 0.1-0.2 范围）
  ctx.fillStyle = '#e8ecf2';
  ctx.fillRect(0, 0, size, size);
  // 叠噪点模拟冰面微起伏
  const imageData = ctx.getImageData(0, 0, size, size);
  for (let i = 0; i < imageData.data.length; i += 4) {
    const n = (Math.random() - 0.5) * 18;
    imageData.data[i] += n;
    imageData.data[i+1] += n;
    imageData.data[i+2] += n;
  }
  ctx.putImageData(imageData, 0, 0);
  return new THREE.CanvasTexture(c);
}

const frostRoughness = createFrostRoughnessMap();

const iceMaterialBase = new THREE.MeshPhysicalMaterial({
  color: new THREE.Color('#e8f2fa'),
  roughness: 0.13,
  roughnessMap: frostRoughness,
  metalness: 0,
  transmission: 0.78,
  thickness: 0.8,
  ior: 1.31,
  specularIntensity: 0.7,
  clearcoat: 0.08,
  clearcoatRoughness: 0.1,
  envMapIntensity: 0.5,
  transparent: true,
  opacity: 0.9,
});
```

每个冰块使用 `iceMaterialBase.clone()` 获得独立材质实例。主冰块稍微不同的厚度参数（thickness: 1.2）。

---

### Task 5: 渲染循环 — RAF + 光源跟随 + 相机微动

```javascript
function animate() {
  requestAnimationFrame(animate);
  
  // 鼠标平滑
  mouse.x += (mouse.tx - mouse.x) * 0.06;
  mouse.y += (mouse.ty - mouse.y) * 0.06;
  
  // 点光源跟随鼠标（屏幕坐标 → 世界坐标映射）
  const lx = mouse.x * 8;
  const ly = mouse.y * 5 + 1;
  const lz = 5;
  pointLight.position.lerp(new THREE.Vector3(lx, ly, lz), 0.08);
  pointLight.intensity += ((mouse.onScreen ? 60 : 15) - pointLight.intensity) * 0.06;
  
  // 相机微动
  const tcx = mouse.x * 0.4;
  const tcy = mouse.y * 0.25 + 0.5;
  camera.position.x += (tcx - camera.position.x) * 0.04;
  camera.position.y += (tcy - camera.position.y) * 0.04;
  camera.lookAt(0, 0, 0);
  
  // 粒子
  particles.rotation.y += 0.0002;
  particles.material.opacity = 0.25 + (pointLight.intensity / 60) * 0.25;
  
  renderer.render(scene, camera);
  
  // DOM overlay更新
  updateLabels();
  updatePrismEdge();
}
```

---

### Task 6: 棱镜色散效果 — Canvas光谱条纹 + DOM overlay精确定位

与 CSS 版本相同的原理：Canvas 生成 RGB 通道分离的光谱纹理 → CSS overlay 定位到主冰块边缘。

核心逻辑：计算光源相对于主冰块中心的方向角 → 将光谱条定位到冰块远离光源的对侧边缘 → 强度随光源距离衰减。

保留 Task 12 中的 `createPrismTexture()` 和 `updatePrismDispersions()` 的更新逻辑。

```javascript
function updatePrismEdge() {
  const block = blocks[0]; // 主冰块
  const wp = new THREE.Vector3(); block.getWorldPosition(wp);
  const lwp = new THREE.Vector3(); pointLight.getWorldPosition(lwp);
  const dist = wp.distanceTo(lwp);
  const influence = Math.max(0, 1 - dist / 7);
  
  if (influence < 0.05) { prismEl.style.opacity = '0'; return; }
  
  const dx = lwp.x - wp.x, dy = lwp.y - wp.y;
  const angle = Math.atan2(dy, dx) * 180 / Math.PI;
  const edgeX = wp.x - Math.cos(Math.atan2(dy, dx)) * block.userData.w * 0.52;
  const edgeY = wp.y - Math.sin(Math.atan2(dy, dx)) * block.userData.h * 0.45;
  
  const sp = new THREE.Vector3(edgeX, edgeY, wp.z).project(camera);
  const sx = (sp.x * halfW) + halfW, sy = -(sp.y * halfH) + halfH;
  
  prismEl.style.setProperty('--pw', block.userData.w * 75 + 'px');
  prismEl.style.left = sx + 'px';
  prismEl.style.top = sy + 'px';
  prismEl.style.transform = `translate(-50%,-50%) rotate(${angle}deg)`;
  prismEl.style.opacity = influence.toFixed(2);
}
```

---

### Task 7: 文字 DOM overlay — 3D→屏幕投影追踪

6 个 label DOM 元素，每帧用 `Vector3.project()` 将对应冰块的3D坐标投影到屏幕 → 更新 CSS left/top。

文字样式保留 CSS 版本的雕刻效果（text-shadow: 白色上 + 暗色下）。

```javascript
const labelMap = { main: 'label-main', status: 'label-status', /* ... */ };

function updateLabels() {
  blocks.forEach(block => {
    const el = document.getElementById(labelMap[block.userData.id]);
    if (!el) return;
    const wp = new THREE.Vector3();
    block.getWorldPosition(wp);
    wp.z += block.userData.d / 2 + 0.05;
    const sp = wp.project(camera);
    el.style.left = (sp.x * halfW + halfW) + 'px';
    el.style.top = (-sp.y * halfH + halfH) + 'px';
    el.style.opacity = (sp.z < 1 && Math.abs(sp.x) < 1.3 && Math.abs(sp.y) < 1.3) ? '1' : '0';
  });
}
```

---

### Task 8: 冰晶粒子系统 — Three.js Points

```javascript
const pGeo = new THREE.BufferGeometry();
const pCount = 50;
const pPositions = new Float32Array(pCount * 3);
for (let i = 0; i < pCount; i++) {
  pPositions[i*3] = (Math.random() - 0.5) * 14;
  pPositions[i*3+1] = (Math.random() - 0.5) * 10;
  pPositions[i*3+2] = (Math.random() - 0.5) * 8 - 2;
}
pGeo.setAttribute('position', new THREE.BufferAttribute(pPositions, 3));
const pMat = new THREE.PointsMaterial({
  color: '#d0e4f8', size: 0.06, transparent: true, opacity: 0.4,
  blending: THREE.AdditiveBlending, depthWrite: false,
});
const particles = new THREE.Points(pGeo, pMat);
scene.add(particles);
```

---

### Task 9: GSAP 动画 — 入场 + 空闲浮动

**入场**：冰块从屏幕边缘外旋转飞入（约1.2s，stagger 0.15s）。

```javascript
// 保存目标位置 → 设初始偏移 → GSAP timeline 飞入
const tl = gsap.timeline({ defaults: { ease: 'power3.out', duration: 1.1 } });
blocks.forEach((b, i) => {
  const t = targetPositions[i];
  b.position.set(t.x + (t.x>0? 10 : -10), t.y + (Math.random()-0.5)*5, t.z + 5);
  b.rotation.set((Math.random()-0.5)*2, (Math.random()-0.5)*2, (Math.random()-0.5)*1.2);
  tl.to(b.position, { x: t.x, y: t.y, z: t.z }, i * 0.15);
  tl.to(b.rotation, { x: 0, y: 0, z: 0 }, i * 0.15);
});
```

**空闲浮动**：每个冰块独立 Y/Z 轴正弦浮动。

```javascript
blocks.forEach((b, i) => {
  gsap.to(b.position, { y: targetPositions[i].y + 0.3, duration: 3.5 + i * 0.6,
    ease: 'sine.inOut', yoyo: true, repeat: -1, delay: 1.3 + i * 0.15 });
  gsap.to(b.rotation, { y: 0.04, x: 0.02, duration: 4.5 + i * 0.7,
    ease: 'sine.inOut', yoyo: true, repeat: -1, delay: 1.3 + i * 0.15 });
});
```

---

### Task 10: BLOG/DASH 点击交互 — Raycaster

BLOG 和 DASH 冰块可点击，使用 Raycaster 检测点击 → `window.open()` 跳转。

```javascript
const raycaster = new THREE.Raycaster();
const mouse2D = new THREE.Vector2();

document.addEventListener('click', (e) => {
  mouse2D.x = (e.clientX / window.innerWidth) * 2 - 1;
  mouse2D.y = -(e.clientY / window.innerHeight) * 2 + 1;
  raycaster.setFromCamera(mouse2D, camera);
  const hits = raycaster.intersectObjects([blogBlock, dashBlock]);
  if (hits.length > 0) {
    const url = hits[0].object.userData.url;
    if (url) window.open(url, '_blank', 'noreferrer');
  }
});
```

---

### Task 11: 响应式 + 光标 + 触摸 + 收尾

- resize 事件更新相机和渲染器
- 移动端 — 减小 pixelRatio、调整冰块间距、隐藏自定义光标
- 触摸事件支持
- visibilitychange 暂停/恢复 GSAP
- 自定义光标（.custom-cursor）hover冰块时放大

---

## 实现顺序

```
Task 1  → HTML骨架 + CSS + DOM结构
Task 2  → Three.js场景初始化（渲染器/相机/灯光/环境贴图）
Task 3  → 冰块几何体（RoundedBoxGeometry）
Task 4  → 冰块材质（MeshPhysicalMaterial + 粗度贴图）
Task 5  → 渲染循环（光源跟随 + 相机微动）
Task 6  → 棱镜色散效果
Task 7  → 文字DOM overlay追踪
Task 8  → 冰晶粒子
Task 9  → GSAP动画（入场 + 浮动）
Task 10 → Raycaster点击交互
Task 11 → 响应式 + 光标 + 收尾
```
