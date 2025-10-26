## 1.  開啟 Archivelog/Force logging 功能
Data Guard 要靠歸檔與 redo 傳輸；FORCE LOGGING 可避免非日誌化操作破壞一致性
### [Primary]
* Archivelog
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE ARCHIVELOG;
ALTER DATABASE OPEN;
* Force logging
`ALTER DATABASE FORCE LOGGING;`