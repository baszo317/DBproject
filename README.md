1.執行那個 schema 密碼要改的話去 api.split 的nev
2.cd 到api npm start 啟用api port 看你高興 預設3000
3.cd 到front npx serve . -p 看你高興 3000 以外
.env環境變數設定，存放 DB 帳密、JWT 金鑰、Port 
app.js 伺服器主程式，載入所有路由 
pool.js 建立 MySQL 連線 
auth.js 驗證 每個需要登入的 API 都會先過這裡 
space.js 確認使用者是否為該空間的成員 
error.js 統一錯誤格式回應 
然後各個其他就是實體的api
