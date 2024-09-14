### Control File 是什麼 ?
* Oracle 用於存儲和維護有關資料庫結構和配置的資訊，紀錄資料庫名稱、版本、重要檔案與Online redo logs 存放路徑、Tablespaces等關鍵資訊，進行DB復原和故障轉移操作扮演重要腳色。
* 預設有2個Control File來提升容錯率，且會同步更新。
* 因為是binary file，所以並不能拿來讀取。
* show parameter control_files : 找尋control_files
### PFILE 是什麼 ?
* 當DB啟動時，需要一個初始化參數設定檔來指定各種配置得參數。
* 通常命名為init<DB_Name>.ora。
* 可編輯，修改後須重啟才能生效。
### SPFILE 是什麼 ?
* 允許DB運作時更改參數值，能使管理和調整參數更靈活和方便。
* 通常命名為spfile<DB_Name>.ora。
* binary file，需使用Oracle提供的特殊指令來修改SPFILE中的參數。