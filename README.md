# 免費與便宜 GPU 試算 | GPU Rental Guide

互動式 GPU 租用成本試算工具，整理免費運算額度、台灣與國際 GPU 服務、模型推論及部署選擇。

[線上 Muse 版](https://muse.ai/s/mian-fei-yu-bian-yi-gpu-shi-suan-xzxt7exixcxcrxyxyxh/5zNlrWOGPbQThN2qIv8QXA3ISZIXzsIptq14Be8noQA) · [離線 HTML](index.html) · [免費 LLM API 比較](https://gist.github.com/HaruLerrz/b390ad2529ba4845b37eb909a535954d)

## 功能

- 每月使用時數、匯率與 Modal CPU／RAM 配置試算。
- 依供應商類型、工作用途、VRAM、機房及免費額度篩選。
- 免費方案、價格限制、模型規模與部署架構比較。

## 使用與維護

下載 `index.html` 後以瀏覽器開啟即可；使用原生 HTML、CSS 與 JavaScript，無須建置。外部來源連結需要網路。

`main` 根目錄的 `index.html` 為 GitHub 最新維護版。更新價格時同步核對來源、計費單位、免費額度、限制與查核日期；市場報價及試算均供規劃參考。以本機瀏覽器測試試算、篩選、重置、輸入驗證及窄螢幕版面後再提交。

## 版本紀錄

Muse 分享版與 GitHub 版可能不同步。v1～v12 均保留於 Git 歷史，可由下列固定 commit 查閱當時的 HTML。後續以 Git commit 管理版本，正式發布可使用 Git tag。

| 版本 | 原始版本 | 內容 |
|---|---|---|
| v1 | [`790e61e`](https://github.com/HaruLerrz/gpu-rental-guide/blob/790e61ec2154a3b2a25acbbbe816d3680dae7f3d/index.html) | 初版：試算器、免費方案、查證修正 |
| v2 | [`cddf6d5`](https://github.com/HaruLerrz/gpu-rental-guide/blob/cddf6d5fe5cf2b536a8ccdcf8e13ab08fb47681d/index.html) | 擴充供應商清單 |
| v3 | [`d46b712`](https://github.com/HaruLerrz/gpu-rental-guide/blob/d46b71247c76be13aa9e589a1345afad92bf0ada/index.html) | 適合工作 A–H 標籤與篩選 |
| v4 | [`0668b39`](https://github.com/HaruLerrz/gpu-rental-guide/blob/0668b398a307e23bb1a0e919f1c94fde6c3f743d/index.html) | RunPod Community/Secure 說明 |
| v5 | [`6658e12`](https://github.com/HaruLerrz/gpu-rental-guide/blob/6658e1223760a3a2cd50353c19d7b6afbd1abd92/index.html) | 供應商類型篩選 |
| v6 | [`ed41978`](https://github.com/HaruLerrz/gpu-rental-guide/blob/ed4197885ac80ed96dadda1d79ab5094362b3b88/index.html) | RunPod 兩層方案獨立顯示 |
| v7 | [`071f6c6`](https://github.com/HaruLerrz/gpu-rental-guide/blob/071f6c61b7fa5a333b6e4c263ff50e602f37205b/index.html) | 價格陷阱獨立表述 |
| v8 | [`4845a73`](https://github.com/HaruLerrz/gpu-rental-guide/blob/4845a73f027b4115da9c72e4b6af0a94d3407230/index.html) | 全站文案精簡 |
| v9 | [`613a8b5`](https://github.com/HaruLerrz/gpu-rental-guide/blob/613a8b5c36b47f5f13ede6ff00a33fd11b844653/index.html) | 重複資訊去重 |
| v10 | [`6e3c675`](https://github.com/HaruLerrz/gpu-rental-guide/blob/6e3c6756630248b6314079443764afd281decab6/index.html) | 最後四處去重 |
| v11 | [`19da2d5`](https://github.com/HaruLerrz/gpu-rental-guide/blob/19da2d53779daa15729205b1df4c44764b331272/index.html) | Modal 成本、分類與篩選、匯率驗證、手機版及來源連結改善 |
| v12 | [`ae6dece`](https://github.com/HaruLerrz/gpu-rental-guide/blob/ae6dece3a13fd44195ac8bfdf3850423962c4576/index.html) | 修正窄螢幕卡片網格的最小欄寬 |

v12 來源：Muse commit `9dc46d28e1efb780a9d77fae14b4127137cb9f5b`；原始 HTML blob `935607d0cf45bf014fc5dd2f1f136ec1d0bd4538`。Muse v11 的原始 commit 與本庫匯入 commit 不同，但 HTML blob 一致；本次接續 GitHub 歷史並保留專案頁尾連結。

## 授權與來源

本專案可由維護者授權的原創程式碼及文件採用 [MIT License](LICENSE)。第三方商標、服務內容及來源資料的權利仍歸各權利人，依各自適用條款使用；本工具與所列供應商無隸屬關係，價格與服務條件以各官方頁面及結帳資訊為準。

由 HaruLerrz 維護，Muse 協助原型製作，ChatGPT 協助查核與維護。
