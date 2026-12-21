# 赤焰玫瑰 · Crimson Rose

Three.js 实时渲染的水晶玫瑰礼物馆（星河玫瑰主题改色版），5 个页面，纯静态：

| 页面 | 内容 |
| --- | --- |
| `index.html` | 赤焰玫瑰（酒红晶体 · 熔金描边 · 内部流光） |
| `gallery.html` | 礼物馆（四款礼物入口） |
| `ephemeral.html` | 昙花一现 |
| `pink.html` | 粉雪圣诞树 |
| `starlit.html` | 星光圣诞树 |

## 线上地址

https://sccsunchen.github.io/crimson-rose/

## 部署方式

`.github/workflows/pages.yml`：checkout → `actions/configure-pages` → `upload-pages-artifact`（仓库根目录）→ `actions/deploy-pages` → 部署后用 curl 自检首页返回 200 才算成功。

改完代码 push 到 `main` 即自动发布。

## 说明

原站视觉与着色器来自 `mc.prismsdev.com/rose`，本仓库做了主题配色（赤焰）与工程修复：底栏工具栏（颜色 / 音效 / 复位 / 全屏 / 复制链接）、音效改为自有 `<audio>` 在点击手势内同步播放、复制链接改为纯前端复制。
