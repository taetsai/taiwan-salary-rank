# 114 年薪資落點 · Taiwan Salary Rank 2025

輸入全年總薪資（或月薪 × 月數）與性別、年齡，估算你在臺灣本國籍全時受僱員工中的百分位排名。支援中文／English 切換（網址加 `#zh` 或 `#en` 可直接指定語言）。

Enter your annual pay (or monthly pay × months), gender and age to estimate your percentile rank among Taiwan's full-time employees in 2025. Switch between Chinese and English with the toggle, or link directly with `#zh` / `#en`.

## 部署到 GitHub Pages / Deploy

1. 建立新的 repository，上傳 `index.html` 與 `README.md`。
2. Settings → Pages → Source 選 **Deploy from a branch**，Branch 選 `main` / `/ (root)`，按 Save。
3. 約一分鐘後網址為 `https://<帳號>.github.io/<repo 名稱>/`。

單一檔案、無建置步驟、無外部相依（僅載入 Google Fonts）。

## 資料來源 / Data

行政院主計總處〈114 年受僱員工薪資中位數統計結果〉新聞稿（附表 2、5、7 等）。
DGBAS, Executive Yuan — 2025 (ROC 114) employee earnings median release.

## 估算方法 / Method

- 以官方 D1–D9 十分位數與 Q1、Q3 為錨點，在對數薪資上做單調三次插值求累積比例；平均數 80.6 萬推估約 P68，與官方「低於平均數比率 68.11%」相符。
- 性別、年齡排名：將該族群 Q1／中位數／Q3 對應至全體四分位數後套用全體曲線。官方未公布性別 × 年齡交叉資料。
- D1 以下、D9 以上無官方切點，為外推估計，僅供參考。
