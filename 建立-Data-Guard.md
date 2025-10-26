## 1.  開啟 Archivelog/Force logging 功能
Data Guard 要靠歸檔與 redo 傳輸；FORCE LOGGING 可避免非日誌化操作破壞一致性
### [Primary]
--Force logging <br>
`ALTER DATABASE FORCE LOGGING;`

## 2. 設定 tnsnames.ora / listener.ora
日誌傳輸與 RMAN Duplicate 需要 Net 連線

## 3. 初始化參數
讓 primary 知道要把 redo log 送往誰、怎麼送