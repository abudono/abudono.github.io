# 3D 冰棱镜个人介绍面板 — 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将 index.html 重构为使用 Three.js 真3D渲染的冰棱镜风格个人介绍页——冰块漂浮在空间中，鼠标作为光源触发棱镜色散。

**Architecture:** 单一 HTML 文件，Three.js CDN 渲染3D场景（冰块物理材质+光照），GSAP CDN 编排动画，CSS DOM overlay 负责文字内容和棱镜色散效果。核心循环：鼠标XY → RAF lerp平滑 → PointLight跟随 + 相机微转 + 冰块面亮度变化 + 色散overlay定位。

**Tech Stack:** Three.js 0.170+ (ES import map), GSAP 3.12 (CDN script), Vanilla JS, 单文件 index.html

---

## 文件结构

```
index.html  — 完全重写，包含全部 HTML/CSS/JS
```

单文件内部结构：
```
<style>          — 全量CSS：背景、DOM overlay样式、文字层、棱镜色散层
<canvas>         — Three.js渲染目标
<div> overlay层  — 文字标签（4组，对应4个冰块）
<div> prism层    — 棱镜色散光谱overlay（4组，对应4个冰块边缘）
<header>         — 顶部导航DOM
<footer>         — 底部文字DOM
<script map>     — Three.js import map
<script gsap>    — GSAP CDN
<script module>  — 主逻辑：场景、冰块、动画、交互
```

---

### Task 1: HTML 骨架 — CDN引入 + CSS基础 + DOM结构

**Files:**
- Overwrite: `index.html`

- [ ] **Step 1: 写入新 index.html 基础骨架**

包含：import map 引入 Three.js、GSAP CDN script、canvas容器、overlay容器、header/footer DOM。

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#f4f6fa">
  <title>Ren</title>
  <meta name="description" content="Ren 的状态与入口。">
  <link rel="shortcut icon" href="./index/favicon.ico">
  <link rel="apple-touch-icon-precomposed" href="./index/apple-touch-icon.png">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/Ukenn2112/UkennWeb@2.0/ttf/YingHuaYuLuo-subfont.css">
  <style>
    :root {
      --bg: #eef0f5;
      --pearl: #f4f6fa;
      --ice: #f8faff;
      --text: rgba(40,45,60,0.85);
      --sub: rgba(50,55,70,0.5);
      --font: "YingHuaYunLuo","HarmonyOS Sans",-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background: radial-gradient(circle at 30% 30%, #f8faff, transparent 50%),
                  radial-gradient(circle at 70% 70%, #eef2f8, transparent 50%),
                  #f4f6fa;
      font-family: var(--font);
      color: var(--text);
      min-height: 100vh;
      overflow-x: hidden;
      letter-spacing: 0.04em;
      cursor: none;
    }

    /* Three.js canvas 全屏覆盖 */
    #three-canvas {
      position: fixed;
      inset: 0;
      z-index: 0;
      pointer-events: none;
    }

    /* 文字 overlay 层 */
    .block-label {
      position: fixed;
      pointer-events: none;
      z-index: 10;
      transform: translate(-50%, -50%);
      text-align: center;
      will-change: left, top, opacity;
    }

    /* 棱镜色散 overlay 层 */
    .prism-dispersion {
      position: fixed;
      pointer-events: none;
      z-index: 5;
      opacity: 0;
      will-change: left, top, transform, opacity;
      transition: opacity 0.15s ease;
    }

    /* 导航 */
    .shell {
      position: relative;
      z-index: 20;
      max-width: 1120px;
      margin: 0 auto;
      padding: 24px clamp(20px,5vw,64px) 32px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      min-height: 100vh;
      pointer-events: none;
    }

    .shell > * { pointer-events: auto; }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
    }

    .mark {
      font-size: 14px;
      letter-spacing: 0.35em;
      text-transform: uppercase;
      color: var(--sub);
    }

    .nav-links { display: flex; gap: 12px; }

    .ghost-btn {
      padding: 10px 18px;
      border-radius: 999px;
      border: 1px solid rgba(0,0,0,0.08);
      background: rgba(255,255,255,0.4);
      backdrop-filter: blur(12px);
      color: var(--text);
      text-decoration: none;
      font-size: 13px;
      letter-spacing: 0.2em;
      transition: border-color 0.2s, transform 0.2s;
    }

    .ghost-btn:hover {
      border-color: rgba(0,0,0,0.18);
      transform: translateY(-2px);
    }

    footer {
      font-size: 12px;
      letter-spacing: 0.3em;
      text-align: center;
      color: var(--sub);
    }

    /* 自定义光标 */
    .custom-cursor {
      position: fixed;
      width: 12px;
      height: 12px;
      border-radius: 50%;
      background: rgba(80,100,140,0.3);
      border: 1px solid rgba(80,100,140,0.4);
      pointer-events: none;
      z-index: 200;
      transform: translate(-50%, -50%);
      transition: width 0.2s, height 0.2s, background 0.2s;
    }

    @media (max-width: 800px) {
      header { flex-direction: column; gap: 12px; }
    }
  </style>
</head>
<body>
  <canvas id="three-canvas"></canvas>

  <!-- 文字 overlays -->
  <div class="block-label" id="label-main">
    <div style="font-size:11px;letter-spacing:0.3em;color:var(--sub);margin-bottom:6px">QUIET BUILD · 2099</div>
    <div style="font-size:clamp(22px,3vw,30px);font-weight:300;letter-spacing:0.08em;margin-bottom:6px">游民</div>
    <div style="font-size:12px;color:var(--sub);line-height:1.6">我叫阿布都诺，正在收束噪音、打磨情绪，<br>只留下必要的信号。</div>
  </div>

  <div class="block-label" id="label-status">
    <div style="font-size:10px;letter-spacing:0.2em;text-transform:uppercase;color:var(--sub);margin-bottom:4px">当前状态</div>
    <div style="font-size:12px;color:var(--sub);line-height:1.5">试着前进 · 先试着整辆 Porsche 玩玩吧。</div>
  </div>

  <div class="block-label" id="label-plan">
    <div style="font-size:10px;letter-spacing:0.2em;text-transform:uppercase;color:var(--sub);margin-bottom:4px">未来规划</div>
    <div style="font-size:12px;color:var(--sub);line-height:1.5">不要牛马 · 先试着 40 岁退休吧。</div>
  </div>

  <div class="block-label" id="label-tags">
    <div style="font-size:10px;letter-spacing:0.2em;text-transform:uppercase;color:var(--sub);margin-bottom:4px">关键词</div>
    <div style="display:flex;flex-wrap:wrap;gap:5px;justify-content:center">
      <span style="padding:3px 10px;border-radius:999px;border:1px solid rgba(0,0,0,0.08);font-size:10px;color:var(--sub);background:rgba(255,255,255,0.3)">熬破头</span>
      <span style="padding:3px 10px;border-radius:999px;border:1px solid rgba(0,0,0,0.08);font-size:10px;color:var(--sub);background:rgba(255,255,255,0.3)">能摸鱼</span>
      <span style="padding:3px 10px;border-radius:999px;border:1px solid rgba(0,0,0,0.08);font-size:10px;color:var(--sub);background:rgba(255,255,255,0.3)">不会秃</span>
    </div>
  </div>

  <!-- 棱镜色散 overlays -->
  <div class="prism-dispersion" id="prism-main"></div>
  <div class="prism-dispersion" id="prism-status"></div>
  <div class="prism-dispersion" id="prism-plan"></div>
  <div class="prism-dispersion" id="prism-tags"></div>

  <!-- 光标 -->
  <div class="custom-cursor" id="cursor"></div>

  <!-- 页面UI层 -->
  <div class="shell">
    <header>
      <span class="mark">Ren Spazio</span>
      <div class="nav-links">
        <a class="ghost-btn" href="https://blog.igotu.top/" target="_blank" rel="noreferrer">BLOG</a>
        <a class="ghost-btn" href="https://dash.igotu.top" target="_blank" rel="noreferrer">DASH</a>
      </div>
    </header>
    <div></div> <!-- spacer -->
    <footer>REN · STILL KEEPING REAL</footer>
  </div>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
  <script type="importmap">
  {
    "imports": {
      "three": "https://unpkg.com/three@0.170.0/build/three.module.js"
    }
  }
  </script>
  <script type="module">
    // Task 2 onwards fills this
  </script>
</body>
</html>
```

- [ ] **Step 2: 在浏览器中打开验证**

打开 index.html，确认无JS错误、DOM结构正确渲染、header/footer可见。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: 重写index.html骨架 — Three.js+GSAP CDN + DOM overlay结构"
```

---

### Task 2: Three.js 场景初始化

**Files:**
- Modify: `index.html`（`<script type="module">` 内部，下同）

- [ ] **Step 1: 在 module script 中初始化渲染器、场景、相机**

```javascript
import * as THREE from 'three';

// ---- 渲染器 ----
const renderer = new THREE.WebGLRenderer({
  canvas: document.getElementById('three-canvas'),
  alpha: true,
  antialias: true,
});
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.2;

// ---- 场景 ----
const scene = new THREE.Scene();
scene.background = new THREE.Color('#f4f6fa');
scene.fog = new THREE.Fog('#f4f6fa', 8, 35);

// ---- 相机 ----
const camera = new THREE.PerspectiveCamera(
  50, // fov
  window.innerWidth / window.innerHeight,
  0.1,
  100
);
camera.position.set(0, 0.5, 8);
camera.lookAt(0, 0, 0);

// ---- 响应式 ----
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});
```

- [ ] **Step 2: 验证场景渲染**

打开 index.html，应看到纯冷珍珠白背景（#f4f6fa）。无控制台错误。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: Three.js场景初始化 — 渲染器/相机/冷珍珠白背景"
```

---

### Task 3: 光照系统

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 添加环境光、半球光、点光源**

在 scene 初始化之后追加：

```javascript
// ---- 环境光：冷珍珠白基调 ----
const ambientLight = new THREE.AmbientLight('#f4f6fa', 1.8);
scene.add(ambientLight);

// ---- 半球光：天顶冰蓝白 → 地面冷灰白 ----
const hemiLight = new THREE.HemisphereLight('#e8f0ff', '#eceef2', 1.2);
scene.add(hemiLight);

// ---- 点光源：全局鼠标光源 ----
const pointLight = new THREE.PointLight('#fafcff', 80, 12, 1.5);
pointLight.position.set(0, 2, 5);
scene.add(pointLight);

// 小辅助点光源（加深立体感）
const fillLight = new THREE.PointLight('#e8f0ff', 15, 8, 2);
fillLight.position.set(-3, -1, 3);
scene.add(fillLight);
```

- [ ] **Step 2: 验证光源**

保存后在浏览器中检查——场景仍然显示冷白背景。可以临时添加一个测试球体确认光照工作。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: 光照系统 — 环境光+半球光+鼠标点光源"
```

---

### Task 4: 环境贴图生成（传输材质必需）

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 用 PMREMGenerator 生成场景环境贴图**

MeshPhysicalMaterial 的 transmission 属性需要环境贴图才能正确渲染透光效果。在光照设置之后添加：

```javascript
// ---- 环境贴图（transmission材质必需） ----
const pmremGenerator = new THREE.PMREMGenerator(renderer);
pmremGenerator.compileEquirectangularShader();

// 用场景背景色生成环境贴图
const envScene = new THREE.Scene();
envScene.background = new THREE.Color('#f4f6fa');
const envMap = pmremGenerator.fromScene(envScene, 0.04).texture;
scene.environment = envMap;
envScene.background = null; // 释放
```

- [ ] **Step 2: 验证**

浏览器中无错误。环境贴图已绑定到 scene.environment。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: PMREMGenerator环境贴图 — 支撑transmission材质"
```

---

### Task 5: 冰块几何体与材质

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 创建4个冰块 mesh**

```javascript
// ---- 冰块材质 ----
const iceMaterial = new THREE.MeshPhysicalMaterial({
  color: new THREE.Color('#f8faff'),
  roughness: 0.12,
  metalness: 0.0,
  transmission: 0.85,
  thickness: 1.5,
  ior: 1.31,
  specularIntensity: 0.8,
  clearcoat: 0.1,
  clearcoatRoughness: 0.1,
  envMapIntensity: 0.6,
  transparent: true,
  opacity: 0.92,
});

// ---- 冰块数据定义 ----
const blockDefs = [
  { id: 'main',  w: 2.8, h: 1.8, d: 0.5,  x: -1.2, y: -0.3, z: -1.5 },
  { id: 'status', w: 1.5, h: 1.0, d: 0.4, x: 1.6,  y: 0.8,  z: 0.5 },
  { id: 'plan',  w: 1.5, h: 1.0, d: 0.4,  x: -0.0, y: 0.6,  z: 0.3 },
  { id: 'tags',  w: 1.5, h: 0.85, d: 0.35, x: 1.2,  y: -1.0, z: -1.0 },
];

const blocks = [];

blockDefs.forEach(def => {
  const geo = new THREE.BoxGeometry(def.w, def.h, def.d, 4, 4, 4);
  const mesh = new THREE.Mesh(geo, iceMaterial.clone());
  mesh.position.set(def.x, def.y, def.z);
  mesh.castShadow = false;
  mesh.receiveShadow = false;
  mesh.userData = { id: def.id, w: def.w, h: def.h, d: def.d };
  scene.add(mesh);
  blocks.push(mesh);
});
```

- [ ] **Step 2: 初始渲染验证**

临时在渲染循环中添加 `renderer.render(scene, camera);` 调用（如果还没有的话），打开浏览器确认看到4个冰块。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: 4个冰块 — BoxGeometry + MeshPhysicalMaterial冷白透光"
```

---

### Task 6: 渲染循环

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 添加 RAF 渲染循环**

```javascript
// ---- 渲染循环 ----
function animate() {
  requestAnimationFrame(animate);
  renderer.render(scene, camera);
}
animate();
```

- [ ] **Step 2: 验证**

浏览器中应看到持续渲染的3D冰块场景。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: RAF渲染循环"
```

---

### Task 7: 鼠标追踪 + 全局光源跟随

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 添加鼠标状态追踪和光源平滑跟随**

```javascript
// ---- 鼠标状态 ----
const mouse = { x: 0, y: 0, tx: 0, ty: 0, onScreen: false };
const cursorEl = document.getElementById('cursor');

document.addEventListener('pointermove', (e) => {
  mouse.tx = (e.clientX / window.innerWidth) * 2 - 1;  // NDC: -1..1
  mouse.ty = -(e.clientY / window.innerHeight) * 2 + 1;
  mouse.onScreen = true;
  cursorEl.style.left = e.clientX + 'px';
  cursorEl.style.top = e.clientY + 'px';
});

document.addEventListener('pointerleave', () => {
  mouse.onScreen = false;
});

// 在 animate() 中添加光源平滑跟随（lerp）
// 放在 renderer.render 之前：
// 鼠标平滑
mouse.x += (mouse.tx - mouse.x) * 0.08;
mouse.y += (mouse.ty - mouse.y) * 0.08;

// 点光源跟随（世界坐标映射）
const lx = mouse.x * 6;
const ly = mouse.y * 4 + 1;
const lz = 4;
pointLight.position.lerp(new THREE.Vector3(lx, ly, lz), 0.1);

// 光源可见性
const lightTarget = mouse.onScreen ? 80 : 20;
pointLight.intensity += (lightTarget - pointLight.intensity) * 0.08;
```

- [ ] **Step 2: 验证**

浏览器中移动鼠标——观察冰块上的光照变化（高光面随光源移动）。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: 鼠标追踪+点光源平滑跟随(lerp)"
```

---

### Task 8: 相机微动响应

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 在渲染循环中添加相机微旋转**

```javascript
// 相机微动（在 animate() 中 renderer.render 之前）
const targetCamX = mouse.x * 0.3;
const targetCamY = mouse.y * 0.2 + 0.5;
camera.position.x += (targetCamX - camera.position.x) * 0.05;
camera.position.y += (targetCamY - camera.position.y) * 0.05;
camera.lookAt(0, 0, 0);
```

- [ ] **Step 2: 验证**

移动鼠标——相机微妙地跟随，产生空间视差感。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: 相机微动——随鼠标平滑旋转±3°"
```

---

### Task 9: 文字DOM overlay — 3D→2D投影追踪

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 实现3D坐标→屏幕坐标投影，实时更新文字overlay位置**

```javascript
// ---- 文字 overlay 映射 ----
const labelMap = {
  main: document.getElementById('label-main'),
  status: document.getElementById('label-status'),
  plan: document.getElementById('label-plan'),
  tags: document.getElementById('label-tags'),
};

function updateLabels() {
  const halfW = window.innerWidth / 2;
  const halfH = window.innerHeight / 2;

  blocks.forEach(block => {
    const id = block.userData.id;
    const label = labelMap[id];
    if (!label) return;

    // 使用冰块前方表面中心点
    const worldPos = new THREE.Vector3();
    block.getWorldPosition(worldPos);
    // 偏移到冰块前面
    worldPos.z += block.userData.d / 2 + 0.1;

    const screenPos = worldPos.clone().project(camera);
    const sx = (screenPos.x * halfW) + halfW;
    const sy = -(screenPos.y * halfH) + halfH;

    // 冰块是否在屏幕范围内
    const onScreen = screenPos.z < 1 && Math.abs(screenPos.x) < 1.3 && Math.abs(screenPos.y) < 1.3;

    label.style.left = sx + 'px';
    label.style.top = sy + 'px';
    label.style.opacity = onScreen ? '1' : '0';
  });
}

// 在 animate() 中，renderer.render 之后调用 updateLabels()
```

- [ ] **Step 2: 验证**

打开浏览器——文字的CSS overlay应追踪冰块3D位置。旋转视角时文字跟随冰块移动。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: 文字DOM overlay — Vector3.project()实时追踪3D→屏幕"
```

---

### Task 10: GSAP入场动画

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 实现冰块从屏幕外飞入的入场动画**

```javascript
// ---- GSAP 入场动画 ----
// 入场前隐藏文字overlay
Object.values(labelMap).forEach(el => { el.style.opacity = '0'; });

// 保存初始目标位置
const targetPositions = blocks.map(b => ({
  mesh: b,
  x: b.position.x,
  y: b.position.y,
  z: b.position.z,
}));

// 设置初始状态——从边缘外飞入
blocks.forEach((b, i) => {
  const def = blockDefs[i];
  // 从屏幕边缘外启动
  b.position.x = def.x + (def.x > 0 ? 8 : -8);
  b.position.y = def.y + (Math.random() - 0.5) * 4;
  b.position.z = def.z + 4;
  b.rotation.set(
    (Math.random() - 0.5) * 1.5,
    (Math.random() - 0.5) * 1.5,
    (Math.random() - 0.5) * 0.8
  );
});

// GSAP timeline
const tl = gsap.timeline({ defaults: { ease: 'power3.out' } });

blocks.forEach((b, i) => {
  const target = targetPositions[i];
  tl.to(b.position, {
    x: target.x,
    y: target.y,
    z: target.z,
    duration: 1.2,
    ease: 'power3.out',
  }, i * 0.18)
  .to(b.rotation, {
    x: 0,
    y: 0,
    z: 0,
    duration: 1.2,
    ease: 'power3.out',
  }, i * 0.18);
});

// 入场完成后显示文字
tl.call(() => {
  Object.values(labelMap).forEach(el => { el.style.opacity = '1'; });
});
```

- [ ] **Step 2: 验证**

刷新页面——冰块应从屏幕边缘旋转飞入到各自位置，带stagger延迟。文字在入场完成后显示。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: GSAP入场动画 — 冰块从边缘旋转飞入+stagger"
```

---

### Task 11: GSAP空闲浮动动画

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 每个冰块添加独立的Y轴浮动 + Z轴呼吸**

```javascript
// ---- GSAP 空闲浮动 ----
// 在入场动画完成回调中启动

blocks.forEach((b, i) => {
  const baseY = targetPositions[i].y;
  const baseZ = targetPositions[i].z;

  // Y轴浮动
  gsap.to(b.position, {
    y: baseY + 0.25,
    duration: 3 + i * 0.7,
    ease: 'sine.inOut',
    yoyo: true,
    repeat: -1,
    delay: 1.5 + i * 0.2, // 入场完成后启动
  });

  // Z轴微呼吸
  gsap.to(b.position, {
    z: baseZ + 0.3,
    duration: 4 + i * 0.5,
    ease: 'sine.inOut',
    yoyo: true,
    repeat: -1,
    delay: 1.5 + i * 0.2,
  });

  // 微旋转
  gsap.to(b.rotation, {
    y: 0.05,
    x: 0.03,
    duration: 5 + i * 0.8,
    ease: 'sine.inOut',
    yoyo: true,
    repeat: -1,
    delay: 1.5 + i * 0.2,
  });
});
```

- [ ] **Step 2: 验证**

页面加载后等待入场完成——冰块各自以不同周期上下浮动，带Z轴呼吸和微旋转。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: GSAP空闲浮动 — Y浮+Z呼吸+微旋转，各自不同周期"
```

---

### Task 12: 棱镜色散效果（Canvas纹理 + CSS overlay）

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Canvas生成光谱色散纹理**

```javascript
// ---- 棱镜色散纹理生成 ----
function createPrismTexture() {
  const size = 256;
  const canvas = document.createElement('canvas');
  canvas.width = size;
  canvas.height = 32;
  const ctx = canvas.getContext('2d');

  // RGB通道分别偏移绘制，模拟光谱分离
  const gradient = ctx.createLinearGradient(0, 0, size, 0);
  // 光谱: 红→橙→黄→绿→蓝→靛→紫
  gradient.addColorStop(0,    '#ff5040'); // 红
  gradient.addColorStop(0.17, '#ff9040'); // 橙
  gradient.addColorStop(0.33, '#ffe040'); // 黄
  gradient.addColorStop(0.5,  '#40e880'); // 绿
  gradient.addColorStop(0.67, '#40c0ff'); // 蓝
  gradient.addColorStop(0.83, '#6050ff'); // 靛
  gradient.addColorStop(1,    '#c040ff'); // 紫

  // 通道分离
  // R通道右移
  ctx.fillStyle = 'transparent';
  ctx.fillRect(0, 0, size, 32);

  ctx.save();
  ctx.globalCompositeOperation = 'screen';
  ctx.globalAlpha = 0.5;

  // R通道偏移右
  ctx.fillStyle = gradient;
  ctx.fillRect(3, 0, size, 32);

  // G通道居中
  ctx.fillStyle = gradient;
  ctx.fillRect(0, 0, size, 32);

  // B通道偏移左
  ctx.fillStyle = gradient;
  ctx.fillRect(-3, 0, size, 32);

  ctx.restore();

  return canvas.toDataURL();
}

const prismTextureUrl = createPrismTexture();

// CSS注入棱镜光谱样式
const prismStyle = document.createElement('style');
prismStyle.textContent = `
  .prism-dispersion {
    width: var(--pw, 200px);
    height: var(--ph, 6px);
    background: url(${prismTextureUrl}) repeat-x;
    background-size: auto 100%;
    border-radius: 3px;
    filter: blur(2px);
    mix-blend-mode: screen;
  }
`;
document.head.appendChild(prismStyle);
```

- [ ] **Step 2: 创建棱镜色散DOM元素的更新逻辑**

```javascript
// ---- 棱镜色散 overlay 更新 ----
const prismEls = {
  main: document.getElementById('prism-main'),
  status: document.getElementById('prism-status'),
  plan: document.getElementById('prism-plan'),
  tags: document.getElementById('prism-tags'),
};

function updatePrismDispersions() {
  const halfW = window.innerWidth / 2;
  const halfH = window.innerHeight / 2;

  blocks.forEach(block => {
    const id = block.userData.id;
    const el = prismEls[id];
    if (!el) return;

    // 光源相对于冰块的位置
    const worldPos = new THREE.Vector3();
    block.getWorldPosition(worldPos);
    const lightWorldPos = new THREE.Vector3();
    pointLight.getWorldPosition(lightWorldPos);

    const dist = worldPos.distanceTo(lightWorldPos);
    const maxDist = 6;
    const influence = Math.max(0, 1 - dist / maxDist);

    if (influence < 0.05) {
      el.style.opacity = '0';
      return;
    }

    // 光源方向角（用于旋转色散条）
    const dx = lightWorldPos.x - worldPos.x;
    const dy = lightWorldPos.y - worldPos.y;
    const angle = Math.atan2(dy, dx) * 180 / Math.PI;

    // 色散条定位在冰块远离光源的对侧边缘
    const edgeOffset = block.userData.w * 0.55;
    const edgeX = worldPos.x - Math.cos(Math.atan2(dy, dx)) * edgeOffset;
    const edgeY = worldPos.y - Math.sin(Math.atan2(dy, dx)) * edgeOffset * 0.6;
    const edgeZ = worldPos.z;

    const screenPos = new THREE.Vector3(edgeX, edgeY, edgeZ).project(camera);
    const sx = (screenPos.x * halfW) + halfW;
    const sy = -(screenPos.y * halfH) + halfH;

    const blockW = block.userData.w;
    const pxWidth = blockW * 80;

    el.style.setProperty('--pw', pxWidth + 'px');
    el.style.setProperty('--ph', (4 + influence * 4) + 'px');
    el.style.left = sx + 'px';
    el.style.top = sy + 'px';
    el.style.transform = `translate(-50%, -50%) rotate(${angle}deg)`;
    el.style.opacity = (influence * 0.7).toFixed(2);
  });
}

// 在 animate() 中 updateLabels() 之后调用 updatePrismDispersions()
```

- [ ] **Step 2: 验证**

鼠标靠近冰块——冰块远离光源的一侧边缘出现光谱色散条带，颜色从红到紫。鼠标移开则消失。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: 棱镜色散效果 — Canvas光谱纹理+CSS overlay定位到冰块边缘"
```

---

### Task 13: 冰晶粒子系统

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 创建悬浮冰晶粒子**

```javascript
// ---- 粒子系统 ----
const particlesGeo = new THREE.BufferGeometry();
const particleCount = 40;
const positions = new Float32Array(particleCount * 3);
const sizes = new Float32Array(particleCount);

for (let i = 0; i < particleCount; i++) {
  positions[i * 3] = (Math.random() - 0.5) * 12;
  positions[i * 3 + 1] = (Math.random() - 0.5) * 8;
  positions[i * 3 + 2] = (Math.random() - 0.5) * 8 - 2;
  sizes[i] = Math.random() * 0.04 + 0.01;
}

particlesGeo.setAttribute('position', new THREE.BufferAttribute(positions, 3));
particlesGeo.setAttribute('size', new THREE.BufferAttribute(sizes, 1));

const particlesMat = new THREE.PointsMaterial({
  color: '#ffffff',
  size: 0.04,
  transparent: true,
  opacity: 0.5,
  blending: THREE.AdditiveBlending,
  depthWrite: false,
  sizeAttenuation: true,
});

const particles = new THREE.Points(particlesGeo, particlesMat);
scene.add(particles);
```

- [ ] **Step 2: 在渲染循环中添加粒子动画**

```javascript
// 在 animate() 中添加：
particles.rotation.y += 0.0003;
particles.rotation.x += 0.0002;
// 粒子整体跟随光源区域亮度
particles.material.opacity = 0.3 + (pointLight.intensity / 80) * 0.3;
```

- [ ] **Step 3: 验证**

场景中可见少量白色光点缓慢漂浮旋转。

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: 冰晶粒子系统 — 40个白色光点缓慢漂浮"
```

---

### Task 14: 自定义光标 + 交互打磨

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 完善光标效果**

```css
/* 在 <style> 中更新 .custom-cursor */
.custom-cursor {
  position: fixed;
  width: 14px;
  height: 14px;
  border-radius: 50%;
  background: rgba(100,130,180,0.25);
  border: 1.5px solid rgba(100,130,180,0.45);
  pointer-events: none;
  z-index: 200;
  transform: translate(-50%, -50%);
  transition: width 0.25s ease, height 0.25s ease, background 0.25s ease, border-color 0.25s ease;
  mix-blend-mode: difference;
}
```

- [ ] **Step 2: 添加光标hover效果**

```javascript
// 光标在冰块区域变大
document.addEventListener('pointermove', (e) => {
  // ... 已有代码 ...

  // 检测是否在冰块投影区域内
  const nearBlock = blocks.some(b => {
    const wp = new THREE.Vector3();
    b.getWorldPosition(wp);
    const sp = wp.clone().project(camera);
    const sx = (sp.x * window.innerWidth/2) + window.innerWidth/2;
    const sy = -(sp.y * window.innerHeight/2) + window.innerHeight/2;
    const blockW = b.userData.w * 35;
    const blockH = b.userData.h * 35;
    return Math.abs(e.clientX - sx) < blockW && Math.abs(e.clientY - sy) < blockH;
  });

  if (nearBlock) {
    cursorEl.style.width = '28px';
    cursorEl.style.height = '28px';
    cursorEl.style.background = 'rgba(140,170,220,0.35)';
    cursorEl.style.borderColor = 'rgba(140,170,220,0.6)';
  } else {
    cursorEl.style.width = '14px';
    cursorEl.style.height = '14px';
    cursorEl.style.background = 'rgba(100,130,180,0.25)';
    cursorEl.style.borderColor = 'rgba(100,130,180,0.45)';
  }
});
```

- [ ] **Step 3: 移动端触摸适配**

```javascript
// 触摸事件
document.addEventListener('touchmove', (e) => {
  mouse.tx = (e.touches[0].clientX / window.innerWidth) * 2 - 1;
  mouse.ty = -(e.touches[0].clientY / window.innerHeight) * 2 + 1;
  mouse.onScreen = true;
}, { passive: true });

document.addEventListener('touchend', () => {
  mouse.onScreen = false;
});
```

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: 自定义光标+冰块hover放大+移动端触摸支持"
```

---

### Task 15: 响应式 + 性能优化 + 最终打磨

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 添加移动端降级和缩放适配**

```javascript
// ---- 响应式检测 ----
const isMobile = /Android|iPhone|iPad|iPod/i.test(navigator.userAgent) || window.innerWidth < 768;

// 移动端调整
if (isMobile) {
  renderer.setPixelRatio(1);
  particleCount = 20; // 减少粒子
  camera.fov = 60;    // 更宽视角
  camera.updateProjectionMatrix();
  // 调整冰块位置——更紧凑
  blockDefs.forEach((def, i) => {
    def.x *= 0.7;
    def.y *= 0.7;
  });
}
```

- [ ] **Step 2: 窗口resize处理**

```javascript
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});
```

- [ ] **Step 3: 添加页面可见性处理（节省资源）**

```javascript
document.addEventListener('visibilitychange', () => {
  if (document.hidden) {
    // 暂停GSAP动画
    gsap.globalTimeline.pause();
  } else {
    gsap.globalTimeline.resume();
  }
});
```

- [ ] **Step 4: 最终验证**

在桌面和移动端测试：冰块渲染、光照跟随、棱镜色散、入场动画、空闲浮动。

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: 响应式适配+性能优化+移动端降级"
```

---

## 实现顺序

```
Task 1  → HTML骨架+CSS+DOM
Task 2  → Three.js场景初始化
Task 3  → 光照系统
Task 4  → 环境贴图
Task 5  → 冰块几何体+材质
Task 6  → 渲染循环
Task 7  → 鼠标追踪+光源跟随
Task 8  → 相机微动
Task 9  → 文字overlay追踪
Task 10 → GSAP入场动画
Task 11 → GSAP空闲浮动
Task 12 → 棱镜色散效果
Task 13 → 粒子系统
Task 14 → 光标+交互打磨
Task 15 → 响应式+最终打磨
```
