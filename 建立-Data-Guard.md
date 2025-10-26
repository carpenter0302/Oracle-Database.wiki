## 1.  開啟 Archivelog/Force logging 功能
Data Guard 要靠歸檔與 redo 傳輸；FORCE LOGGING 可避免非日誌化操作破壞一致性
### [Primary]
--Force logging <br>
`ALTER DATABASE FORCE LOGGING;`