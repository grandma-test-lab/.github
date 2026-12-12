# 阿嬤的測試實驗室

阿嬤以前做手動測試，後來開了餐廳。孫子幫她把菜單搬到網路上，她還是會問：「兩張便當單都在備餐，我按了其中一張，另一張會不會也跟著變成待取餐？」

這裡收錄了我的兩本測試書的範例，以及一個可以自己找 Bug 的練習網站。第一本從生活裡的問題練習設計測試。第二本把這些判斷寫成 Playwright 測試，再看看 AI 寫的版本有沒有檢查到同一件事。

## 書籍與範例

| 書名 | 可以動手做什麼 | 從哪裡開始 |
| --- | --- | --- |
| 《我阿嬤都比你會測試》 | 以購物車為例，選出值得測的商品數量，寫出每種情況的預期結果。 | [各章範例](https://github.com/grandma-test-lab/grandma-tests-better) |
| 《阿嬤，這次讓 AI 測試就好！》 | 在 Food Grandma 完成一筆訂餐，比較自己寫的測試和 Playwright Agent 產生的版本。 | [執行範例](https://github.com/grandma-test-lab/food-grandma-playwright) · [體驗訂餐](https://food-grandma-demo.dev/) |

## 找 Bug 挑戰

「阿嬤的 Bug 獵場」是一個故意留下問題的線上買菜練習。選一樣菜放進購物車，改個數量，再用一張優惠券。你算出來的金額，跟網站要收的錢一樣嗎？

[開始找 Bug 挑戰](https://github.com/grandma-test-lab/grandma-bughunt-challenge)
