# course-tools（cot）專案規則

全域規則見 `C:\Users\User\.claude\CLAUDE.md`，本檔只放本專案特有的事。

## 是什麼
東海學分／選課管理工具的公開前端：純靜態 HTML/CSS/JS，零 npm，GitHub Pages 部署。說明見 `README.md`。

## 規則
- 公開 repo：個人資料（選課紀錄、成績、評價、獎助）一律放私密 repo `course-data-private`，不進本 repo。判準見 `README.md`「資料分流原則」。
- 無 server、無 build pipeline；不要引入 npm 或打包流程。
- 離線驗證：`PROJECT_PROFILE.yaml` 的 `offline_check`。
- 開發教訓與模式：`Meta_Dev_Knowledge.md`；資安：`SECURITY.md`；驗證流程：`.claude/skills/verify/SKILL.md`。
