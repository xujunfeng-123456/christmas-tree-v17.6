# Grand Luxury Tree v17.6.5（离线单文件版）

原项目：https://github.com/Hwescon/christmas-tree-v17.6

## 这是什么
一棵 Three.js 渲染的金色豪华圣诞树，带粒子星尘、雪花、挂饰、祝福语自定义、照片墙、背景音乐、
聚合/散开两种形态。原版是单文件 HTML，但依赖从 jsDelivr / Google 在线拉取。

## 本仓库的改动
- 把 three.js r160、后处理（Bloom）等依赖全部内联进 `index.html`，**不联网也能跑**
- 移除了 Google Fonts 引用（国内网络会卡首屏）
- MediaPipe 手势识别需要 Google 的 wasm 与模型，离线包内未包含，已做安全降级：
  摄像头/手势部分会自动跳过，其余功能（按钮、快捷键 Space/Z/X）全部正常

## 直接打开
双击 `index.html` 即可（建议 F11 全屏）。

## GitHub Pages
把 `index.html` 和本 README 传到仓库，Settings → Pages → Deploy from a branch → main / (root)，
稍等 1~2 分钟即可通过 `https://<用户名>.github.io/<仓库名>/` 访问。