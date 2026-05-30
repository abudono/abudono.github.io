# 3D 冰棱镜个人介绍面板 — 设计规格

## 概述

将现有个人介绍页（Ren Spazio）重构为具有真实3D空间感的冰棱镜风格面板。使用 Three.js 渲染真3D冰块几何体，GSAP编排动画。核心体验：鼠标作为全局光源在空间中移动，光线照射冰块边缘时自然折射出光谱色散。

## 技术栈

- **Three.js CDN** — 3D场景、MeshPhysicalMaterial（玻璃/冰材质）、光照系统
- **GSAP CDN** — 入场动画、浮动动画、相机微动
- **Vanilla JS** — 单HTML文件，零构建，直接部署 GitHub Pages
- **无依赖打包工具**

## 场景架构

```
Scene
├── PerspectiveCamera (fov ~50, 微随鼠标旋转 ±3°)
├── 光照系统
│   ├── AmbientLight — 冷珍珠白基调 #f4f6fa, intensity 0.4
│   ├── HemisphereLight — 天顶冰蓝白→地面冷灰白
│   ├── PointLight — 全局鼠标光源，XY跟随，Z悬浮
│   └── SpotLight — 可选补光
├── 冰块群
│   ├── BlockMain — 主卡片，大，Z=-1.5，左中
│   ├── BlockStatus — 当前状态，Z=+0.5，右上
│   ├── BlockPlan — 未来规划，Z=+0.3，左下
│   └── BlockTags — 关键词，Z=-1.0，右下
├── 粒子系统 — 少量悬浮冰晶粒子
└── CSS Overlay
    ├── 页面标题/导航 (HTML DOM)
    └── 底部文字 (HTML DOM)
```

## 冰块材质

- `MeshPhysicalMaterial`
  - roughness: 0.12
  - metalness: 0
  - transmission: 0.85（高透光）
  - thickness: 1.5（冰块厚度感）
  - ior: 1.31（冰的真实折射率）
  - specularIntensity: 0.8
  - clearcoat: 0.1
  - envMapIntensity: 0.6
- 颜色: `#f8faff`（冷白）
- 几何体: `BoxGeometry`，通过 `bevel` 参数或 ExtrudeGeometry+RoundedBoxShape 实现圆角冰块效果。若复杂度太高则用 BoxGeometry + edge lines 代替

## 棱镜色散效果（核心）

### 物理原理模拟
- 白光源（鼠标PointLight）照射冰块
- 光在冰块内部折射时，不同波长（R/G/B）折射角不同
- 光谱色散在冰块边缘（尤其是远离光源的对侧边缘）可见
- 光源远离时色散渐隐

### 实现方案（确定）
- **主方案**：预计算棱镜色散纹理（Canvas 生成），通过 CSS overlay 精确定位在冰块边缘
- Three.js 实时计算每个冰块在屏幕空间的投影位置和光源相对角度
- 将色散 overlay DOM 元素定位到冰块边缘，角度/强度/透明度由 JS 驱动
- 色散纹理：Canvas 绘制 RGB 三通道偏移的光谱条带
- 色散强度 = (1 - 光源距离/阈值) × 边缘可见度
- **优势**：CSS overlay 不受 Three.js shader 限制，颜色更鲜艳精准，且不阻塞 WebGL 渲染

### 色散颜色映射
- 近光源边缘：暖色（红橙 #ff6040）
- 中间：绿 #40ff80
- 远光源边缘：冷色（蓝紫 #6040ff）
- 光谱顺序：红→橙→黄→绿→蓝→靛→紫

## 色彩方案

| 元素 | 颜色 |
|------|------|
| 背景渐变 | `#eef0f5` → `#f4f6fa` → `#e8ecf4`（冷珍珠白） |
| 环境光 | `#f4f6fa` |
| 半球光-顶 | `#e8f0ff`（冰蓝白） |
| 半球光-地 | `#eceef2`（冷灰白） |
| 点光源 | `#fafcff`（冷纯白） |
| 冰块基色 | `#f8faff` |
| 冰块高光 | `#ffffff` |
| 文字主色 | `rgba(40,45,60,0.85)` |
| 文字辅色 | `rgba(50,55,70,0.5)` |
| 光谱-红 | `#ff5040` |
| 光谱-绿 | `#40e880` |
| 光谱-蓝紫 | `#6050ff` |

## 动画设计

### GSAP Timeline

1. **入场 (0-1.5s)**
   - 冰块从各自屏幕边缘外飞入
   - 带旋转（从面向外旋转到面向相机）
   - stagger: 0.2s
   - ease: `power3.out`

2. **空闲浮动 (循环)**
   - 每个冰块在Y轴上下浮动 ±15px
   - 周期各不相同（3-5s）
   - ease: `sine.inOut`, yoyo: true
   - Z轴微呼吸式前后移动

3. **鼠标交互 (实时)**
   - PointLight XY 平滑跟随鼠标（GSAP quickTo 或 RAF lerp）
   - 相机微旋转 ±3° 朝向鼠标方向
   - 棱镜色散强度响应光源距离

4. **粒子浮动**
   - 冰晶粒子缓慢上升飘动
   - 随机横向微移

## 内容映射

保持现有内容，映射到3D冰块：
- **主冰块**: "游民" + 阿布都诺介绍文字
- **状态冰块**: "当前状态 · 试着前进...Porsche"
- **规划冰块**: "未来规划 · 40岁退休"
- **关键词冰块**: 熬破头 / 能摸鱼 / 不会秃

冰块正面文字通过 CSS positioned DOM 元素覆盖在 Three.js canvas 上方，根据冰块屏幕坐标实时定位（`Vector3.project()`），保持文字清晰可读、可选中。

## 文件结构

```
/index.html  — 单一HTML文件，包含全部CSS/JS
```

## 性能考虑

- Three.js 场景仅在鼠标移动时更新渲染
- 冰块数量 ≤6，几何体简单
- 粒子数量 ≤50
- 无 post-processing（保持性能）
- 移动端降级：减少冰块数量，关闭粒子

## 浏览器兼容

- Chrome/Edge/Safari/Firefox 最新版
- 需要 WebGL 1.0+
- 移动端触摸支持

## 参考

- test4.h5ds.com — Three.js 空间感和玻璃材质参考
- 现有 index.html — 内容来源
