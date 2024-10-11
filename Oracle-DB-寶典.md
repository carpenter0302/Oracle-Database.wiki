## Oracle 常用指令
`CL SCR` : 相當於 clear<br>
`disconnect` : 離線<br>
`connect` : disconnect 輸入後想重新連線，提示自要顯示SQL，第一次連線還是要乖乖地下 `帳號@ip`<br>
system 帳號當範例，有以下寫法<br>
* connect system@ip : 
* connect system@service_name : service_name 可以到 tnsnames.ora 找
* connect system : 因 listener.ora 內容中 DEFAULT_SERVICE_LISTENER 代表預設主機監聽

sys 帳號當範例<br>
* connect sys@localhost as sysdba

透過 cmd 連 Oracle<br>
* sqlplus system
* sqlplus sys as sysdba
* sqlplus system as <service名稱>

## Oracle 開關機指令
### 開機分為三步驟
`startup nomount`<br>
`alter database mount`<br>
`alter database open`<br>
### 可簡化成
`startup` : 啟動資料庫。
### 關機
`shutdown normal` : 在關閉資料庫前會等連線的sessions自己斷開連線<br>
`shutdown immediate` : 立即中止所有sessions，強制關閉資料庫<br>
`column <欄位名稱> format A50;` : 限定這欄位只能50字元就換行，之後select一目了然。要先下這指令再下select。
## Oracle 常用SQL
* 查詢linux有哪些instance(兩種方法)

`ps -ef | grep pmon`<br>
`lsnrctl status`

* 查詢目前在哪一個instance

`select instance_name,status from v$instance;`

* 查詢DB

`select NAME from v$database;`

* 查詢 datafile 在哪裡

`select name from v$datafile;`

* 查詢PDBS模式

`select name,open_mode from v$pdbs;`

* 切換不同PDB

`alter session set container = <DB名稱>;`

* 確認現在在哪個PDB

`select name from v$containers;`

* 查詢table的欄位schma

`describe <Table名稱>`

## 經常使用的 DBA View
**DBA_DATA_FILES** : 有關資料庫中所有資料檔案的資訊<br>
**DBA_FREE_SPACE** : 資料庫中各個 Tablespace 可用空間資訊<br>

* 顯示每個Tablespace中空間的總和

`select TABLESPACE_NAME, ROUND(SUM(BYTES)/1024/1024,2) as SPACE_MB`<br>
`from DBA_DATA_FILES`<br>
`group by TABLESPACE_NAME;`

* 顯示每個Tablespace中所有未分配空間的總和

`select TABLESPACE_NAME, ROUND(SUM(BYTES)/1024/1024,2) as FREE_SPACE_MB`<br>
`from DBA_FREE_SPACE`<br>
`group by TABLESPACE_NAME;`

* 新增一個 datafile 至 tablespace 且可以自動延展，每次延展1MB，上限10MB

`alter tablespace <"tablespace_名稱"> add datafile`<br>
`<'datafile_路徑'> size 5M`<br>
`autoextend ON next 1M maxsize 10M;`


## Oracle 通用觀念
* 當 tablespace 容量快不夠時，增加 datafile 來擴充 tablespace 的容量

* 新建一個PDB時，要儲存它的state，之後才不用每次開機都要下open <PDB_Name><br>
`alter pluggable database <PDB_Name> save status;`