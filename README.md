# Azeroth Raid Assets（艾泽拉斯五人团本自有轻量图床仓）

本目录已按 `src/asset-loader.js` 的标准路径整理完毕，共 **120 张素材、总计约 1.15 MB**，直接推送到你的公开 GitHub 仓库即可通过 jsDelivr 全球 CDN 高速加载。

## 目录结构

- `talent-bg/`：全部 **36 专精**天赋树背景图（`paladin_ret.jpg` ～ `evoker_pres.jpg`，`800px` 压缩高清 JPG，共 ~692 KB）
- `icons/`：当前用到的 **76 张**技能 / 职业徽记 / 装备战利品 / 微型菜单图标（PNG）
- `ui/`：**8 张**暴雪界面框体贴图（银色狮鹫/雄狮端饰、动作条格框、悬浮摸尸窗框）

## 3 步上传到 GitHub

1. 在 GitHub 新建一个 **Public** 空仓库（例如 `azeroth-raid-assets`）。
2. 在本文件夹内打开终端执行：

```powershell
git init
git add .
git commit -m "feat: initial 120 raid assets (36 talent-bg + 76 icons + 8 UI textures)"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
git tag v1.0.0
git push origin v1.0.0
```

3. 把 `<你的用户名>/<仓库名>` 和标签名（如 `v1.0.0`）发给助手，改 `src/asset-loader.js` 里的 2 行配置（`githubRepo` 与 `githubTag`）即可一键全量切到你的自有图床（保留 `Gethe/wow-ui-textures` 与卡内 5 首发底图自动兜底）。
