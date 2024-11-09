## Control File 
### 介紹
* Oracle 用於存儲和維護有關資料庫結構和配置的資訊，紀錄資料庫名稱、版本、重要檔案與Online redo logs 存放路徑、Tablespaces 等關鍵資訊，進行DB復原和故障轉移操作扮演重要腳色。
* 預設有2個 Control File 來提升容錯率，且會同步更新。
* 因為是 binary file，所以並不能拿來讀取。
### 如何建置第三個 Control File 
1. `shutdown immediate`
2. `cp source.txt /path/to/dest.txt` 在作業系統中複製檔案
3. `startup nomount`不能掛載DB，不然第三個 Control File 不會同步更新
4. `alter system set control_files = <'control_file01路徑'>,<'control_file02路徑'>,<'control_file03路徑'> scope=spfile;`
5. `shutdown immediate`
6. `startup`
7. `create pfile from spfile`
## PFILE/SPFILE 
PFILE 和 SPFILE 是兩種類型的參數文件，都是負責管理資料庫的初始化參數設定，主要功能是高速資料庫如何啟動和運行。
### PFILE
* 是一個普通文本文件，可供使用者讀取和編輯。
* 通常命名為init<DB_Name>.ora。
* 對於用來修改系統參數的語句(例如:`ALTER SYSTEM`)，只會影響當前 session，重啟後會失效。
* 使用方式:`STARTUP PFILE = <路徑>`。
### SPFILE
* binary file，沒辦法用文字編輯器讀取修改。
* 通常命名為 spfile<DB_Name>.ora。
* 允許DB運作時更改參數值，能使管理和調整參數更靈活和方便，支援`ALTER SYSTEM`，且可以透過`SCOPE`選擇變更範圍。
> `SCOPE=MOMERY`:變更只會作用於當前 session，不保存到 SPFILE<br>
> `SCOPE=SPFILE`:變更只寫入 SPFILE，重啟後生效<br>
> `SCOPE=BOTH`: 作用於當前 session 並寫入 SPFILE，重啟後持續生效
* 使用方式:`STARTUP`，所以才說 SPFILE 會預設先讀取。
### PFILE 和 SPFILE 對比
* SPFILE提供更好的靈活性，所以用在正式環境比較適合。PFILE因為可以編輯能夠調整內容，所以用在測試環境比較適合。
* Oracle啟動時，會先找SPFILE，找不到才找PFILE，然後透過SPFILE同步更新所有Control File。
* 當想要讀取 SPFILE，能透過指令讓 SPFILE 轉換成 PFILE。
### 如何修改 SPFILE (兩種方式)
### 1. 使用 `ALTER SYSTEM SET` 修改參數
舉例:將 DB_CACHE_SIZE 的值改為 1024M，並將更改保存至 SPFILE 中：<br>

`ALTER SYSTEM SET DB_CACHE_SIZE = 1024M SCOPE=SPFILE;`
### 2. 從 SPFILE 轉換為 PFILE，手動編輯後再轉換回 SPFILE
在某些情況下，可能需要一次性修改多個參數，就透過轉換方式。
1. 將 SPFILE 轉換為 PFILE：`CREATE PFILE = '/path/to/pfile.ora' FROM SPFILE;`
2. 編輯 PFILE： 打開生成的 PFILE 文件 (/path/to/pfile.ora) 並修改所需的參數值。
3. 將修改後的 PFILE 轉換回 SPFILE：`CREATE SPFILE FROM PFILE = '/path/to/pfile.ora';`
4. 重啟資料庫
## 相關指令
* 找尋 control_files

`show parameter control_files;` <br>
* 檢查哪些參數是在 SPFILE 中設置的：

`SHOW PARAMETER;`<br>
* 查詢有幾個controlfile

`select name from v$controlfile;`<br>


