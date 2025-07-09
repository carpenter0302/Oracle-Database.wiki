### 建置listener.ora 
[oracle@tpeerpdr01]# `vi /opt/oracle/product/10.2.0.db_1/network/admin/listener.ora `

### 建置tnsnames.ora
[oracle@tpeerpdr01]# `vi /opt/oracle/product/10.2.0.db_1/network/admin/tnsnames.ora`

### 掛載網路硬碟 (第一次)
[root@tpeerpdr01]# mkdir /mnt/nfs_dbbak

### 把目的主機的備份檔複製到local主機上 
[root@tpeerpdr01]# `mount 10.14.33.27:/DBS_LNXDBBAK /mnt/nfs_dbbak` <br>
[root@tpeerpdr01]# `cp -r /mnt/nfs_dbbak/from_tpemisep12/topprod/db_full/2025-06-17 /backup`  <br>
[root@tpeerpdr01]# `chown -R oracle:oinstall /backup/2025-06-17`  <br>
[root@tpeerpdr01]# `chown -R oracle:oinstall` /opt 

### 建立dump資料夾，到時 startup nomount 才不會出錯 
[oracle@tpeerpdr01]# `cd /opt/oracle/admin/topprod` <br>
[oracle@tpeerpdr01]# `mkdir adump` <br>
[oracle@tpeerpdr01]# `mkdir bdump` <br>
[oracle@tpeerpdr01]# `mkdir cdump` <br>
[oracle@tpeerpdr01]# `mkdir udump`

### Restore SPFILE
[oracle@tpeerpdr01]# `mkdir /opt/oracle/flash_recovery_area` <br>
[oracle@tpeerpdr01]# `rman target / nocatalog`  <br>
RMAN >  `startup nomount;` <br>
RMAN >  `restore spfile from ‘/backup/2025-06-17/TOPPROD_SPFILE_308494_20250617_8e3s78f8_1_1.rman’;` <br>
RMAN >  `shutdown immediate;`

### 修改spfile內容完後，能正常開啟資料庫
SQL >  `create pfile from spfile;` <br>
[oracle@tpeerpdr01]# `vi /opt/oracle/product/10.2.0.db_1/dbs/inittopprod.ora` <br>
調整 job_queue_processes=0 <br>
刪除 *.local_listener=’LISTENER_TOPPROD’ <br>
SQL >  `create spfile from pfile;`<br>
SQL >  `startup nomount;`

### 把資料庫處在 nomount 狀態，Restore Control File 
[oracle@tpeerpdr01]# `cd /opt/oracle/oradata` <br>
[oracle@tpeerpdr01]# `mkdir topprod` <br>
[oracle@tpeerpdr01]# `rman target / nocatalog` <br>
RMAN >  `restore controlfile from ‘/backup/2025-06-17/TOPPROD_CTL_308493_20250617_8d3s78f7_1_1.rman’;`

### 把資料庫處再mount起來，檢查RMAN 狀態
RMAN >  `alter database mount;` <br>
RMAN >  `LIST BACKUP OF DATABASE;`

### 用來檢查 catalog 或 control file 登記的備份檔是否還存在硬碟中，如果找不到檔案就標記 expired，並清除標記 expired 的資訊，不會實際動到檔案 (因為檔案已經不存在)
RMAN >  `CROSSCHECK BACKUP;` <br>
RMAN >  `DELETE EXPIRED BACKUP;`

### control file 可能沒有紀錄新的備份位置(將其他主機的rman檔搬到local)。以下指令能把 RMAN 不認識的備份登記到 catalog 中，重新識別/backup/2025-06-17下的備份檔
RMAN >  `CATALOG START WITH ‘/backup/2025-06-17/’;` <br>
RMAN >  `RESTORE DATABASE;` <br>
RMAN >  `RECOVER DATABASE;` <br>

### 這錯訊表示Seq 811748之前的 archivelog 都沒記錄到，導致資料庫無法一致地 open ，打開看 archivelog 的資訊確認最早的 Seq 只到 811749
RMAN >  `LIST BACKUP OF ARCHIVELOG ALL;`

### 解決辦法是要補齊 controlfile 遺漏的 archivelog ，這段指令顯示需要從多少的 Seq 開始補齊 archivelog 
SQL >  `SELECT MIN(SEQUENCE#)` <br>
       `FROM V$ARCHIVED_LOG` <br>
       `WHERE FIRST_CHANGE# >= (SELECT MIN(CHECKPOINT_CHANGE#) FROM V$DATAFILE_HEADER) ` <br>
       `ORDER BY SEQUENCE#; `

### 找一下 Seq 811633 的時間點，發現時間點大致吻合預期的時間 
SQL >  `SELECT SEQUENCE#, TO_CHAR(FIRST_TIME,'YYYY/MM/DD HH24:MI:SS'), TO_CHAR(NEXT_TIME,'YYYY/MM/DD HH24:MI:SS') FROM V$ARCHIVED_LOG;` <br>

### 可能要去 NAS 上搬檔案 <br>
[root@tpeerpdr01]# `cd /mnt/nfs_dbbak/from_tpemisep12/topprod/arclog` <br>
[root@tpeerpdr01]# `cp TOPPROD_ARC_302893_20250428_pd3o0o2m_1_1.rman /backup/2025-06-17/` <br>
  <br>
[root@tpeerpdr01]# `cp TOPPROD_ARC_302859_20250428_ob3o06g3_1_1.rman /backup/2025-06-17/` <br>
 
[root @tpeerpdr01]# `chown -R oracle:oinstall /backup/2025-04-28/TOP*` <br>

