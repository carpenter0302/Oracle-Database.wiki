## redo logs 介紹
### 1. Multiplexing 機制
* 每一個 group 可以有一個以上的 member，同個 group 的 member 資料內容一樣，越多 member 容錯能力越高
* 通常會將同個 group 中的 member，設定在不同 disk driver 上
* 當一個 group 寫滿時，oracle會 log switch 到下一個 group ，在這同時 Oracle 會指派一個 LSN(log sequence number)給即將寫入的 log file，以循環方式連續寫入

### 2. archivelog 和 noarchivelog 模式
* noarchivelog 不會執行 online redo logs 存檔，因此當所有 member 寫滿時，新的資料將會從 member1 開始寫並覆蓋之前寫的資料，noarchivelog 像 SQL Server 的簡單復原模式，只能從完整備份復原
* archivelog 會執行 online redo logs 存檔，因此舊資料不會被覆蓋，像 SQL Server 的完整復原模式，能進行特定時間的還原

## 歸檔 (Archive) 
### 介紹
* 指將已經寫滿的 redo logs 的副本保存到指定的歸檔位置，這段過程在 archivelog 模式下自動執行。
### 運作方式
1.在 archivelog 模式下當一個 redo logs 被填滿後，Oracle 會觸發日誌切換，開始使用下一個 redo logs<br>
2.被填滿的 redo logs 會被歸檔，將其保存在歸檔路徑<br>
3.歸檔的 redo logs 可供日後進行 recovery

### 相關指令
* 檢視 redo logs 歸檔的路徑

`archive log list;`
* 修改歸檔的路徑

`alter system set log_archive_dest = '<路徑>';`
* 對當前 logs 進行手動歸檔

`alter system archive log current;`

## Multiplexing redo logs 指令

* 查詢redo log group/member

`select group#,member from v$logfile order by group#;`
* 新增一個 redo member 給 group 1

`alter database add logfile member '/opt/oracle/oradata/efgp16/redo01b.log' to group 1;`
* 檢視 log mode 是哪一個模式

`select log_mode from v$database;`
* log mode 轉換，從 noarchivelog >>> archivelog 為例

1. `shutdown immediate;`
2. `startup mount;`
3. `alter database archivelog;`
4. `alter database open;`
5. `select log_mode from v$database;`
6. `archive log list;`
7. 把目前的 log file 強制做備份並switch 下一個 logfile <br>
`alter system switch logfile;`<br>




