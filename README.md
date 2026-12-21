# christmas-tree-v17.6

- `index.html`：冰蓝光粒版，自动演出约一分钟一轮
- `color.html`：彩色三维版，支持手势（下面的操作表说的是这一版）

极光雪山下的三维圣诞树，单个 `index.html`，双击就能打开。

## 放到 GitHub Pages

1. 打开 https://github.com/new ，仓库名填 `christmas-tree-v17.6`，选 **Public**，点 **Create repository**。
2. 点页面里的 **uploading an existing file**，把 `index.html` 拖进去，点 **Commit changes**。
3. 进入 **Settings → Pages**，Branch 选 **main**，点 **Save**。
4. 等一两分钟，打开 https://nansthershi-pixel.github.io/christmas-tree-v17.6/。

## 换成自己的照片和祝福

打开网页，在「写祝福」和「相册」里改好，再点「相册 → 导出我的网页」，用导出的 `index.html` 覆盖仓库里的同名文件。
公开仓库里的照片任何人都能看到，请只放愿意公开的照片。

## 操作

| 操作 | 效果 |
| --- | --- |
| 不操作 | 自动循环播放 |
| 拖动 / 滚轮 | 旋转 / 缩放 |
| 按住画面或空格键 | 散开、聚拢 |
| 点空白处 | 放一朵烟花 |
| 点照片 | 放大，再点一下放回 |
| 手势：张开手掌 / 握拳 / 捏合 | 散开 / 聚拢 / 看照片 |

手势识别首次打开时需要联网下载约 10 MB，摄像头画面只在本机处理。

使用了 three.js（MIT）、MediaPipe Hands（Apache-2.0）和 Cormorant Garamond、Pinyon Script 字体（OFL）。
