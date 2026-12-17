# 馬崙山 Exploded View

谷關七雄老二・馬崙山（2,305 m）的立體分層等高線模型。拖曳旋轉，滾輪拉開分層，拉動日照看一天的光影，點路線點看走到哪裡。

**線上看：** https://nibuchoo.github.io/malun_mountain/

![馬崙山分層模型](preview.png)

- **地形：** SRTM-3 90 m 高程（取自 [Teschl/DEMs](https://github.com/Teschl/DEMs)），重取樣成 209 × 209 網格，步道兩側約 150 m 內依實測 GPX 高度校正。地圖 4.5 km 見方，北朝上（UTM 51N）。
- **路線：** 實際走的 GPX 軌跡，斯可巴登山口（1,051 m）→ 三叉路（1.8K）→ 新山遺址（5.1K）→ 三角點（2,305 m），單程以告示牌 7.0 km 計。
- **等高線：** 800 m 起每 150 m 一層。
- **瀏覽器：** 需要 Chrome 或 Edge 157 以上（用到 HTML-in-Canvas）；其他瀏覽器會顯示說明頁。

## 檔案

- `index.html`：頁面、地形切層、WebGL 打光
- `track.js`：步道軌跡（無時間戳）與地形高度網格
