# 蛊真人自用版 · 自动更新

在 SillyTavern 或 TauriTavern 中打开自用版角色卡，放行该角色的酒馆助手脚本。自用版 v0.4 起随卡带有「蛊真人自动更新」。已有 v0.3 可以在酒馆助手的角色脚本库导入一次 [更新器 JSON](https://raw.githubusercontent.com/Faust114514/gu-card-updates/v0.4/updater.json) 并启用。

打开角色时会检查版本。更新器依次安装缺少的组件与主世界书修订，并将当期《蛊虫补遗》绑定为角色附加书。只有代码需要重新载入时才刷新页面，生成期间会等待。

本仓库的 `latest.json` 提供版本顺序，每一版的 `update.json`、`supplement.json` 和 `updater.json` 均以该版本的固定 Git 标签读取。首个版本为 v0.4，配套补遗 v0.2 含 420 条启用资料和一条关闭的索引。作品及上游素材归各自作者所有。
