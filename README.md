# 🏔️ Lucas · 个人主页

> **Where possible begins**
> 山川、河流、草原、公路和夜——一个纯手写的单文件个人主页，部署在 GitHub Pages：**[https://jiuyuan233.github.io/](https://jiuyuan233.github.io/)**

---

## 🧭 这是什么

Lucas 的个人主页，六个章节：

| 章节 | 内容 |
|---|---|
| 01 首屏 | 雪山背景 + `LUCAS` 大字 + 逐字打字标语 + 彩虹猫随机划过（上半屏，不遮文字） |
| 02 关于我 | 学生 / Linux 用户 / 鼓手 / 滑板 |
| 03 技术栈 | Linux 运维 · 网络与路由 · Python 自动化 · Android · Web |
| 04 项目 | 5 个 GitHub 仓库链接（wool-gathering / personal-assistant / netdisk-actions / college-info-gap / hacknetgame） |
| 05 日常 | 正在学的东西、生活、**车载电台**（点击播放真音乐，Apple Music 风格歌词逐行浮现） |
| 06 夜 | 结尾语 + GitHub / Bilibili / linux.do 链接 |

---

## ✨ 动效（参考 shany.cc 复刻）

- 开机动效、元素分节拍从上方落下（-24px · 0.8s ease-out）
- 桌面端滚轮**平滑滚动**（指数逼近，连续滚动不顿挫）
- 背景图 / 取景标记 / 星星三者同源**跟随鼠标**视差
- 首屏标语逐字打字 + 光标闪烁；`LUCAS` 大字悬停 glitch 抖动
- **彩虹猫**：官方像素形象（B 站原版视频抠像的循环动画），随机 8~14 秒从左飞到右，路径上散发十字/菱形星星
- `prefers-reduced-motion` 不做降级——动效永远播放

## 🎵 车载电台

- 点击歌单行即播放，播放中行名变橙 + 音柱跳动
- 带歌词的歌（3 首）：歌词固定高度窗口上下渐隐，当前行走到 42% 处，Apple Music 风格
- 纯音乐（2 首）不显示歌词
- 歌单与歌词数据都在 `index.html` 的 `TRACKS` 数组里，换歌改数据即可

---

## 📦 仓库结构

```
├── index.html          # 全部页面与逻辑（单文件，无构建、无第三方脚本）
└── assets/
    ├── hero/river/pass/grass/road/night.jpg   # 六章背景图（Pixiv 手绘风景插画，2000px 内）
    ├── nyan.webp       # 彩虹猫循环动画（原版视频抠像，60 帧 2.5s 无缝循环，透明底）
    └── music/          # 01~05.mp3（车载电台音源）+ 3 个 .lrc 歌词源文件
```

## 🔧 改动与自测

无构建步骤，改完直接双击 `index.html` 或刷新 Pages 即可。改动动效后用 Playwright 无头浏览器过一遍：滚动平滑性（逐帧采样）、猫/星星/视差、音乐播放、console 零报错。

## 📝 背景

- 六章背景图来自 Pixiv 画师的手绘风景插画（画师与作品 ID 记录在 CHANGELOG），版权归画师，仅个人非商业主页使用
- 彩虹猫形象来自 2011 年网络迷因 Nyan Cat
- 页面上的文字均为本人确认过的内容