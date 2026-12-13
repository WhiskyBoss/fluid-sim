# 流體模擬 Fluid Sim

Jos Stam「穩定流體（Stable Fluids）」Navier–Stokes 即時模擬，單一 `index.html`、純前端、無相依套件。

## 功能

- 96×96 格點求解不可壓縮 Navier–Stokes 方程
- 半拉格朗日平流（semi-Lagrangian advection）、隱式擴散（Jacobi 迭代）
- 壓力投影（Poisson 方程）使速度場無散度
- 渦度侷限（vorticity confinement）補回小渦流
- RGB 染料平流，滑鼠／觸控拖曳注入染料與外力，色相自動變化
- 滑桿：黏滯係數、渦度侷限、染料消散、推力強度
- 按鈕：暫停、隨機噴濺、清除、速度向量顯示
- 即時統計：平均散度、動能、染料總量；分頁隱藏時自動暫停運算
- Canvas 不可用時優雅降級（模擬核心仍可透過 `window.__app` 操作）

## 演算法

每步依序：加外力 → 擴散 → 投影 → 平流 → 渦度侷限 → 投影 → 染料平流與消散。
邊界為封閉牆面（法向速度為零）。`window.__app` 暴露 `step / splat / project / diffuse / advect / meanDivergence / totalDye` 等核心函式供測試。

## 免責聲明

非營利教育／資訊用途的互動模擬，採簡化數值模型與低解析度格點，結果僅供學習與娛樂參考，不代表真實流體力學的精確預測。
