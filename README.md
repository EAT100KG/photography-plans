# 摄影拍摄方案库

这个仓库用于发布和沉淀系列摄影拍摄方案。站点通过 GitHub Pages 发布，根目录 `index.html` 是方案目录页，每个方案放在 `plans/` 下的独立目录中。

## 当前方案

- [夏日氛围感人像摄影拍摄方案](plans/summer-vibes-pocket4-z8/)
- [美式复古风格写真拍摄方案](plans/american-retro-portrait/)

## 新增方案约定

1. 在 `plans/` 下新建一个英文 slug 目录，例如 `plans/autumn-cafe-portrait/`。
2. 将该方案页面命名为 `index.html`。
3. 将参考图放在方案目录内的 `frames/` 或 `assets/` 下。
4. 在根目录 `index.html` 的方案列表中新增一张入口卡片。

## 本地预览

直接打开根目录的 `index.html`，或在本目录启动一个静态服务器：

```bash
python3 -m http.server 8080
```

然后访问 `http://localhost:8080/`。
