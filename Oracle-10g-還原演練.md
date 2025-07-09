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
