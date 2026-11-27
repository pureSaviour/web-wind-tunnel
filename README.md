# 绕流小风洞

基于 three.js 的纯静态网页（three.js r170 已放在 `lib/`，不依赖外网）。

在线演示：<https://puresaviour.github.io/projects/web-wind-tunnel/>

## 运行

ES 模块不能通过 `file://` 加载，需要在本目录启动任意静态服务器：

```powershell
python -m http.server 8765
```

然后打开 http://localhost:8765 。需要支持 WebGL2 和 `EXT_color_buffer_float` 的浏览器（桌面版 Chrome / Edge / Firefox 均可）。

## 两种模式

| 模式 | 方法 | 用途 |
|---|---|---|
| 流线预览（默认） | CPU：三维势流（红黑 SOR，物面 Neumann 条件）+ 经验尾迹模型（沿来流推进的扩散"阴影"、近尾回流、St≈0.2 的涡脱落摆动） | 计算量小，用来看绕流的大致形状 |
| 流场（速度 / 压力 / 密度 / 涡量 / Q） | GPU：D3Q19 格子玻尔兹曼，BGK + Smagorinsky LES，半步反弹壁面，速度入口、零梯度出口加海绵层 | 真实求解；切片、体渲染和粒子都来自求解结果 |

切回预览模式时求解器只暂停、不重置，再次查看流场会接着算。

## 文件

- `js/lbm.js`：GPU 求解器（着色器由 JS 生成并展开，三维网格以 z 切片平铺成二维浮点纹理）
- `js/previewFlow.js`：快速近似流场
- `js/voxelize.js`：网格 → 体素（按三角形朝向累计绕数，重叠部件取并集）
- `js/model.js`：预设奶娃 / 圆球，glb / gltf / obj / stl 导入
- `js/particles.js`、`js/visual.js`：示踪粒子、切片、体渲染、色表
- `js/main.js`：界面与主循环

## 物理量换算

格子速度固定为 U_lat = 0.08，按真实 Re = U·H/ν 换算松弛时间 τ₀。
压力 p = (ρ_lat − 1)/3 · ρ∞ · (U/U_lat)²；密度 ρ = ρ∞ + p/c²。
真实 Re 太高、网格解析不了时，τ₀ 取下限，耗散由 LES 亚格子模型承担，面板上会给出提示。
