# 首屏地图怎么画的

1. 用 Overpass 拉街区路网（只要 highway，不要标注）：

```
[out:json][timeout:60];
way["highway"](31.2215,121.4340,31.2385,121.4620);
out geom;
```

2. 用 Pillow 按道路等级画线：motorway 最粗，residential 细，footway 更细；先画细再画粗，粗的压在上面。
3. 导出一张浅色（白底 + #DEDEE6 小路 + #C0C0D0 主路）和一张深色（#0C0D10 底 + #1E222B / #2E3444）。
4. 存成 webp，浅色深色各一张，页面里按 `data-theme` 切换。

数据署名：© OpenStreetMap 贡献者（ODbL）。页脚已经写上。
