# FM Operators — DX7 風格六運算子合成器

單檔 `index.html`，無外部相依。6 個運算子、8 種簡化演算法路由、每運算子 Ratio/Level/ADSR、回授、6 種預設音色、螢幕與電腦鍵盤演奏、即時/離線 FFT 頻譜。純 DSP 函式（`renderFM`、`besselJ`、`envelopeValue` 等）經 `window.__app` 暴露供測試。

簡化：非 Yamaha DX7 原廠 32 演算法與 rate/level 包絡，僅重現核心 FM 概念。教育用途，非營利。
