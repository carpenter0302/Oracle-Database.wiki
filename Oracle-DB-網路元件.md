## oracle net 是什麼?
用於管理客戶端和伺服器端之間通信的機制，由三個重要的組件組成的架構
* LISTENER.ORA : Oracle Net Listener 在 server 端的配置檔案，Oracle Net Listener是一個在伺服器運行的程序，負責監聽客戶端發出的請求，並將其轉發到適當的伺服器端資料庫程序。
* TNSNAMES.ORA : client端的配置檔案，讓使用者使用容易記得的名稱來連結資料庫。
* SQLNET.ORA ： 影響資料庫連結的安全性和性能，資料庫的加密和安全驗證都透過 SQLNET.ORA 來達成。
## listener 相關指令
* 查詢 listener 狀況和 listener.ora 位置

`lsnrctl status`
* 關閉、打開listener

`lsnrctl stop、start`