
WebAR 專案（MindAR + AR.js）
===========================

你有兩種方式可以立即測試：

A) index.html（MindAR 圖片追蹤）
   - 需要把你的圖片先用 MindAR Compiler 產生 `targets.mind`，放到 ./assets/ 資料夾。
   - 線上編譯器（打開即可用）：https://hiukim.github.io/mind-ar-js-doc/tools/compile/
   - 產生後，檔名請放：./assets/targets.mind
   - 打開網站（HTTPS），允許相機，對準編譯時的那張圖片（targets-0.png 或實體列印），就能看到 overlay 圖片。
   - 目前預設顯示 ./assets/overlay.png（已放入你上傳的圖片）。

B) index-hiro.html（AR.js HIRO 標記）
   - 這個版本「不需要」編譯檔，直接可跑。
   - 你只需要在另一台螢幕或列印出 HIRO 標記圖，就能看到畫面疊在標記上。
   - 官方 HIRO 圖（其中之一）：
     https://raw.githubusercontent.com/AR-js-org/AR.js/master/three.js/examples/marker-training/examples/pattern-files/hiro.png
   - 打開網站（HTTPS），允許相機，對準 HIRO 圖即可。

佈署：
   - 放到 GitHub Pages / Netlify / Vercel，務必使用 HTTPS。
   - 手機開網址測試。

自訂：
   - 要換成 3D 模型，參考 index.html 裡的註解，改用 <a-gltf-model src="./models/model.glb">。
   - 你可以把多張圖片加進 <a-assets>，在 image-swapper 裡加入更多 id 即可做點擊切換。

