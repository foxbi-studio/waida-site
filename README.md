# 歪答官网（waida-site）

线上：https://foxbi-studio.github.io/waida-site/
隐私政策：https://foxbi-studio.github.io/waida-site/privacy.html
用户协议：https://foxbi-studio.github.io/waida-site/terms.html

## 内容

- `index.html`：单页官网（中文），纸感 + 朱红印章风。
- `privacy.html`：隐私政策 1.0.0（2026-12-16）。
- `terms.html`：用户协议 1.0.0（2026-12-16）。
- `assets/icon.png`：应用图标，取自 `D:\waida\design\waida_icon_1024.png`。

## 事实口径（写文案时以此为准）

| 项目 | 值 |
| --- | --- |
| 应用名 / 包名 | 歪答 / `com.xianxintang.waida` |
| 版本 | 1.0.0（versionCode 1000000） |
| 题库 | `zh.json` 6,145 道：谐音+歇后语 3,007、脑筋急转弯 2,722、数字 283、字谜 133 |
| 玩法 | 2–8 人，3–60 题，1–60 分钟；速度赛 / 限时赛 |
| 判题 | 规范化 → 精确命中 → 编辑距离/包含 → 出题人裁决 |
| 计分 | 无提示 3 分、一次提示 2 分、多次提示 1 分；无人答出时出题人得分 |
| 摄录 | 双摄 / 前摄 / 后摄 / 关；成片 30fps；沙箱 `filesDir/records`，可经系统保存框存入相册 |
| 权限 | 相机、麦克风、震动；无 INTERNET |
| 主题 | 3 套 |

## 发布

```powershell
cd D:\waida\website
.\publish-site.ps1     # 默认发布 waida-site
```
