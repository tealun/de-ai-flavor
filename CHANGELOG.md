# Changelog

## 仓库基建 — 2026-12-28（不升版本）

- 新增 `scripts/build_package.py`：单技能 WorkBuddy 包构建脚本（校验 SKILL.md 的 WorkBuddy 字段与包规范，构建扁平包 dist/de-ai-flavor-<版本>.zip）。
- 新增 `docs/workbuddy-rules.md`：WorkBuddy 上架规则对照表单技能版，改写自 Tealun-Dev-PDCA 的同名文档。
- 新增 `.github/workflows/release.yml`：推送 `v*` tag 时自动校验、构建，并把 zip 附到 GitHub Release。
- WorkBuddy 包改由仓库构建：今后发版推 tag 出 Release 附包，不再手工打包上传。
- SKILL.md 补齐 WorkBuddy 字段（display_name、display_name_en、description_zh、description_en、examples_zh、examples_en、category），原有字段保留。

## de-ai-flavor 1.2.0 — 2026-12-28

- 公开版并入 8 条脱敏通用增量（写作画像提炼的通用候选，经公开/本地分界清单筛选）：对应失配判据、分量与依据相称、先堵错误读法、判断归属、核心句承托判据、免责/让步对冲分界、改稿两轮章法、标题先立统领判断。
- 个人判例与个人正向范本未进公开版，只留在本地个人版。
