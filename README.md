# 歪答官网（waida-site）

线上：https://foxbi-studio.github.io/waida-site/
隐私政策：https://foxbi-studio.github.io/waida-site/privacy.html
用户协议：https://foxbi-studio.github.io/waida-site/terms.html

## 内容

- `index.html`：单页官网（中文），纸墨朱印视觉，含对局手机示意图、题库抽卡互动、功能亮点与 FAQ。
- `privacy.html`：隐私政策 v1.0.0（生效 2026-12-22），含权限清单、本机数据与回收站说明。
- `terms.html`：用户协议 v1.0.0（生效 2026-12-22），含许可范围、录制规范、判题与免责说明。
- `assets/icon.png`：应用图标，取自 `D:\waida\design\waida_icon_1024.png`。

## 事实口径（写文案时以此为准）

| 项目 | 值 |
| --- | --- |
| 应用名 / 包名 | 歪答 / `com.jian2248.waida` |
| 开发者 / 联系邮箱 | Fox-bi / qq345243@gmail.com |
| 版本 | 1.0.0（versionCode 1000000） |
| 题库 | `zh.json` 6,145 道：谐音+歇后语 3,007、脑筋急转弯 2,722、数字题 283、字谜 133 |
| 玩法 | 2–8 人，3–60 题，1–60 分钟；速答 / 计时 |
| 判题 | 规范化 → 精确命中 → 编辑距离 / 包含 → 出题人裁决 |
| 计分 | 无提示 3 分、一次提示 2 分、多次提示 1 分；无人答出时出题人得分 |
| 摄录 | 双摄 / 前摄 / 后摄 / 关；成片 30fps；沙箱 `filesDir/records`，可经系统保存框存入相册 |
| 权限 | 相机、麦克风、震动；系统屏幕录制（每次系统弹窗确认）；无 INTERNET |
| 录像管理 | 播放、重命名、多选删除；删除进回收站，7 天内可恢复，超期自动清理 |

## 发布

通过 GitHub 更新 `foxbi-studio/waida-site` 的 `main` 分支，GitHub Pages 自动从根目录发布。
