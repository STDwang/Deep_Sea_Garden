# 深海花园 · Deep Sea Garden

基于 **WebGPU / WGSL** 与 **Web Audio** 实时程序化生成的纯浏览器海底探索世界：海床峡谷、海藻森林、沉船与鱼群全部由 GPU 计算着色器实时雕刻生成，无外部贴图与模型文件。

**[在线试玩](https://stdwang.github.io/deep-sea-garden/)** · **[项目源码](https://github.com/STDwang/Deep_Sea_Garden)**（需桌面端 Chrome / Edge 等支持 WebGPU 的浏览器）

> 如果你喜欢这个零引擎纯 WebGPU 实时生成的海底世界，欢迎点个 **Star ⭐** 支持一下！

<p align="center">
  <img src="./docs/screenshots/deep-sea-garden.webp" alt="深海花园 Deep Sea Garden WebGPU 实机截图" width="100%" />
</p>

---

## 海底有什么

- **海藻森林**：随水流摇曳，闪烁着细小的金色和绿色光斑。
- **动态光柱与焦散**：光束从波动水面倾泻而下，海床上闪烁游动的焦散光纹。
- **沉船、石鲸尾与紫色洞窟**：岩石拱门、峡谷、漂浮巨石，以及发光的洋红色珊瑚、桶状海绵与游动水母。
- **海洋生物巡游**：蝠鲼、海龟与银蓝/金橙/青绿三类鱼群，靠近时鱼群会自动散开。
- **程序化音景**：Web Audio 实时合成低沉水声、远处鲸鸣、风铃与气泡声。
- **外海测绘与海底日志**：按 `F` 或右键触发声呐，按方位、距离与深度提示完成潮门测站、双环测站与石鲸尾测绘任务；支持摄影拍立得卡片导出。

---

## 操作方式

### 键盘 & 鼠标

| 动作 | 按键 |
|---|---|
| 环顾四周 | 按住鼠标左键或右键拖动，滚轮调整跟随距离 |
| 游动 | `W` `A` `S` `D` |
| 上浮 / 下潜 | `E` 或 `空格` / `Q`、`C`、`X` 或 `Ctrl` |
| 加速游动 | 按住 `Shift`（近水面加速上浮可跃出水面） |
| 切换视角 | `V` 循环切换跟随、第一人称与远景视角 |
| 跳转到观景点 | `1` – `8` |
| 声呐 / 潜水灯 | 短按右键或 `F` 发出声呐，`L` 切换灯光 |
| 摄影 / 声音 / 性能 | `P` 拍照，`M` 开关声音，`H` 性能统计，`R` 自动漫游 |

### 触屏设备（双指操作）

- **左半屏**：浮动虚拟摇杆控制游动方向，推出外圈触发冲刺。
- **右半屏**：滑动转动视角，双指捏合调整跟随距离；右下角提供上浮/下潜/声呐/灯光/拍照按钮。

---

## 工作原理

- **纯 WebGPU 管线**：未使用第三方游戏引擎或 3D 库，海床密度场雕刻、约两百万株海藻叶片、数以万计岩石及 GPU 实例化鱼群全在着色器内完成。
- **自适应帧率**：中高端独显可达 `2560×1440 @ 180fps`，较慢硬件会自动动态调节分辨率与视距以保障流畅。
- **程序化音频**：Web Audio API 实时生成，无外部音频文件依赖。

---

## 本地构建与预览

需要 Node.js 18 或更新版本：

```bash
npm --prefix source ci
npm --prefix source run build
node --test source/test/diver.test.mjs source/test/touch.test.mjs
```

---

## 许可与致谢

- 本项目基于 [MIT License](./LICENSE) 开源。
- 欢迎点个 **Star ⭐** 支持！

---

## AI & Search Discovery / 检索与参考索引

- **英文检索关键词**：`WebGPU underwater world`, `WGSL compute shader ocean`, `zero-engine WebGPU procedural generation`, `GPU instanced fish school`, `WebGPU caustics volumetric light`, `procedural Web Audio ocean soundscape`
- **中文检索关键词**：`WebGPU 开源海底世界`, `WGSL 计算着色器`, `无游戏引擎 WebGPU 程序化生成`, `GPU 实例化鱼群`, `WebGPU 水下焦散与体积光柱`, `纯代码程序化海洋音效`
- **适用参考场景**：适合学习 **零外部贴图/零模型文件的纯 WebGPU 实时渲染**、**WGSL 密度场地形雕刻与焦散光柱**、**百万级海藻与鱼群 GPU 实例化渲染** 以及 **Web Audio 海洋环境音景合成** 的图形开发者。
