## 0. 前置作業
### [Primary]
DB_NAME=ORCL，DB_UNIQUE_NAME=ORCL_PR<br>

### [Standby]
DB_NAME=ORCL，DB_UNIQUE_NAME=ORCL_SB<br>

* 主備能互相用 tnsping

## 1.  開啟 Archivelog/Force logging
Data Guard 要靠歸檔與 redo 傳輸；FORCE LOGGING 強制所有操作都要產生 redo，確保一致性
### [Primary]
`ALTER DATABASE FORCE LOGGING;`


## 2. 建立 Standby Redo Logs（SRL）
SRL = 備援角色在用的 redo 檔，要比 Primary 的 online redo group 多於一個以上<br>
### [Primary]
查看Primary 的 online redo 大小與組數<br>
`SELECT GROUP#, BYTES/1024/1024 AS SIZE_MB FROM V$LOG ORDER BY GROUP#;`<br>
### [Primary] & [Standby]
假設 online redo = 3 組、每組 1024MB <br>
`ALTER DATABASE ADD STANDBY LOGFILE SIZE 1024M;`<br>
`ALTER DATABASE ADD STANDBY LOGFILE SIZE 1024M;`<br>
`ALTER DATABASE ADD STANDBY LOGFILE SIZE 1024M;`<br>
`ALTER DATABASE ADD STANDBY LOGFILE SIZE 1024M;`<br>

## 3. 設定 tnsnames.ora / listener.ora
日誌傳輸與 RMAN Duplicate 需要 Net 連線

## 4. 設定 Data Guard 初始化參數
讓 primary 知道要把 redo log 送往誰、怎麼送<br>
### [Primary]
**第一個參數:LOG_ARCHIVE_CONFIG** <br>
在 Data Guard 架構中，每個成員的 DB_UNIQUE_NAME 必須不同，查 DB_UNIQUE_NAME <br>
`SELECT db_unique_name, db_name, database_role FROM   v$database;` <br>
<br>
假設 Primary : DB_UNIQUE_NAME 叫 ORCL_PR；Standby : ORCL_SB <br>
`ALTER SYSTEM SET LOG_ARCHIVE_CONFIG='DG_CONFIG=(ORCL_PR,ORCL_SB)' SCOPE=BOTH;`<br>

**第二個參數:LOG_ARCHIVE_DEST_2**<br>
`ALTER SYSTEM SET LOG_ARCHIVE_DEST_2= 'SERVICE=ORCL_SB LGWR SYNC AFFIRM VALID_FOR=(ONLINE_LOGFILE,PRIMARY_ROLE) DB_UNIQUE_NAME=ORCL_SB' SCOPE=BOTH;` <br>

**第三個參數:LOG_ARCHIVE_DEST_STATE_2**<br>
`ALTER SYSTEM SET LOG_ARCHIVE_DEST_STATE_2=ENABLE SCOPE=BOTH;` <br>

**第四個參數:STANDBY_FILE_MANAGEMENT=AUTO**<br>
`ALTER SYSTEM SET STANDBY_FILE_MANAGEMENT=AUTO SCOPE=BOTH;` <br>

**第五個參數:FAL_SERVER**<br>
`ALTER SYSTEM SET FAL_SERVER=ORCL_SB SCOPE=BOTH;`<br>

## 5. 準備 Standby 的 spfile
調整在 Primary 產生的 pfile 內容，並複製丟至 Standby<br>
### [Primary]
`CREATE PFILE='/tmp/initORCL_SB.ora' FROM SPFILE;`<br>
-- 編輯裡面至少要有：<br>
-- DB_NAME=ORCL<br>
-- DB_UNIQUE_NAME=ORCL_SB<br>
-- CONTROL_FILES=/u03/oradata/ORCL/control01.ctl （或使用 OMF）<br>
-- STANDBY_FILE_MANAGEMENT=AUTO<br>
-- 若路徑不同，加入 *_FILE_NAME_CONVERT<br>

## 6. 用 RMAN「從 Primary 直接複製」建 Standby
RMAN 透過主庫連線把資料檔、控制檔複製到備庫，建立備庫的 spfile，並把資料庫放在 MOUNT 並可恢復 的狀態。
### [Standby]
`export ORACLE_SID=<standby_sid>` <br>
`sqlplus / as sysdba` <br>
`STARTUP NOMOUNT PFILE='/tmp/initORCL_SB.ora';` <br>
`EXIT` <br>
`RMAN TARGET sys@ORCL_PR AUXILIARY sys@ORCL_SB` <br>
`DUPLICATE TARGET DATABASE FOR STANDBY FROM ACTIVE DATABASE` <br>
`  DORECOVER` <br>
`  SPFILE` <br>
`    SET DB_UNIQUE_NAME='ORCL_SB'`<br>
`    SET CONTROL_FILES='/u03/oradata/ORCL/control01.ctl'`<br>
`    SET STANDBY_FILE_MANAGEMENT='AUTO'`<br>
`    SET LOG_ARCHIVE_CONFIG='DG_CONFIG=(ORCL_PR,ORCL_SB)'`<br>
`    SET FAL_SERVER='ORCL_PR'`<br>
`    SET FAL_CLIENT='ORCL_SB'`<br>
`    SET DB_FILE_NAME_CONVERT='/u02/oradata/ORCL','/u03/oradata/ORCL'`<br>
`    SET LOG_FILE_NAME_CONVERT='/u02/oradata/ORCL','/u03/oradata/ORCL'`<br>
`  NOFILENAMECHECK`;




