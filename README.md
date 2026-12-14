# Song·Qi 个人站

灯里有山河。极光流动 + 彩色胖兔子贝拉跳舞的 AI 视频背景单页站，玻璃质感按钮链接到 X。

- 线上地址：https://songqi.dpdns.org
- X：https://x.com/shan_song86113
- 技术：单文件 `index.html`（内联 CSS/JS，无构建步骤），背景视频 `bg.mp4` 静音自动播放循环，`poster.webp` 为封面，支持 `prefers-reduced-motion`。

> 说明：`bg.mp4` 与 `poster.webp` 为二进制媒体文件，未随本仓库分发，可在线上站点查看。本仓库保存页面源码。

## 本地运行

把 `bg.mp4`、`poster.webp` 放到与 `index.html` 同目录后：

```bash
python3 -m http.server 8000
```

打开 http://localhost:8000
