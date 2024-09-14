### Control File 是什麼 ?
* Oracle 用於存儲和維護有關資料庫結構和配置的資訊，紀錄資料庫名稱、版本、重要檔案與Online redo logs 存放路徑、Tablespaces等關鍵資訊，進行DB復原和故障轉移操作扮演重要腳色。
* 預設有2個Control File來提升容錯率，且會同步更新。
* 因為是binary file，所以並不能拿來讀取。
* show parameter control_files : 找尋control_files
### PFILE SPFILE 是什麼 ?