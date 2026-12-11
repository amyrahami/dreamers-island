# ASUS Dreamers 夢想島（2026 記憶長廊版）

這是一個用瀏覽器玩的小遊戲。同事輸入夢想家名稱和 AD 帳號後進入小島，
到「2026 記憶長廊」回顧今年的貼文，在夢想神殿寫下 2027 願望，到星光森林祝福同事，
完成任務後取得抽獎資格。電腦和手機都能玩。

## 檔案結構

    index.html        遊戲本體
    data/posts.js     長廊的 12 則貼文（標題、內文、圖片影片路徑）
    assets/           壓縮後的照片和影片（約 34 MB）
    README.md         這份說明

## 在自己的電腦開啟

直接雙擊 index.html 就能玩，不需要安裝任何東西。

## 上傳到 GitHub

1. 在 GitHub 建立一個新的 repository。
2. 把 index.html、data、assets 三個項目上傳到最上層。
3. 到 repository 的 Settings → Pages，Source 選擇 main 分支、根目錄。
4. 幾分鐘後會得到一個網址，可以用它產生 QR Code。

上傳前請先確認：免費帳號的 Pages 網址是公開的，任何人都能打開。
遊戲裡有同事的照片和員工故事，請先確認公司同意對外公開，
否則請改用公司內部的網站空間。

## 新增或修改貼文

打開 data/posts.js，每則貼文長這樣：

    { id:"p01", m:2, title:"華碩夢想家開台", tag:"社群貼文",
      summary:"一句話摘要",
      zh:"中文內文", en:"English text", cover:"assets/0225-poster.jpg",
      media:[ {type:"video", src:"assets/0225.mp4", poster:"assets/0225-poster.jpg"} ] }

- m 是月份，長廊會依月份排序。
- media 的 type 可以是 image（照片）、video（影片）、loop（無聲循環影片）。
- 新的照片和影片放進 assets 資料夾，路徑寫在這裡就會出現。
- 影片建議壓成 720p，單檔控制在 10 MB 以內。

## 上線前要確認的事

- 照片和影片裡有同事的正面，請確認同意公開的範圍。
- 7 月貼文有員工 Kenneth 的個人故事和補助金額。
- 5 月的照片有拍到《快打旋風 6》的遊戲畫面。
- 目前的 AD 欄位只檢查格式，沒有真的驗證，紀錄也只存在各人的瀏覽器。
  正式抽獎需要後端依任務紀錄核對，並串接公司登入。
