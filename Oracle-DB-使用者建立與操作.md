## DBA 最常使用的帳戶有 SYS、SYSTEM
Oracle一開始就會有許多的使用者帳號，為了安全性，SYS、SYSTEM 以外的帳號都是鎖住狀態，要使用時需要使用 SYS 來解鎖
1. SYS : 
* 最高特權使用者。
* 通常用於管理和維護 DB 內部結構和元數據 (Meta data)，元數據是指定義資料庫的資料。
* 可以進行資料庫的任何操作，包括建置、刪除、修改使用者等。
* 沒辦法直接登入，要 `sys as sysdba`。
2. SYSTEM
* 權限比 SYS 低。
* 通常用於資料庫的備份、恢復、監視等日常營運。建議不要用 SYS 去做日常營運避免發生意外。
* DBA 的大部分的任務基本上使用 SYSTEM 帳號即可。
* 登入方式，`system@ip/server_name`。
## 建立 Schema
1. 先建立新的使用者

`create user <新帳號> profile <profile名稱> identified by <密碼>`

2. 創建 tablespace

`create tablespace <tablespace名稱> datafile <'datafile 的儲存位置'> size 10G`

3. 將空間分配給使用者

`alter user <新帳號> default tablespace <tablespace名稱>`

4. 給用戶權限

`grant CONNECT, DBA to <新帳號>`

5. 登入

`sqlplus <新帳號>/<密碼>@efgp16`

## Schema 常用指令
* 查看帳號的相關資訊(例如:名稱、狀態、所屬的tablespace...等)

`select * from sys.dba_users;`
* 解鎖帳號

`alter user <名稱> account unlock;`
* 查看帳號下的 table

`select table_name from sys.dba_tables where owner = <'帳號'>;`

