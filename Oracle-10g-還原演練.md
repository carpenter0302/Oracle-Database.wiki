### 建置listener.ora 
[oracle@tpeerpdr01]# vi /opt/oracle/product/10.2.0.db_1/network/admin/listener.ora 

### 建置tnsnames.ora
[oracle@tpeerpdr01]# vi /opt/oracle/product/10.2.0.db_1/network/admin/tnsnames.ora

### 掛載網路硬碟 (第一次)
[root@tpeerpdr01]# mkdir /mnt/nfs_dbbak

### 把目的主機的備份檔複製到local主機上 
[root@tpeerpdr01]# mount 10.14.33.27:/DBS_LNXDBBAK /mnt/nfs_dbbak <br>
[root@tpeerpdr01]# cp -r /mnt/nfs_dbbak/from_tpemisep12/topprod/db_full/2025-06-17 /backup  <br>
[root@tpeerpdr01]# chown -R oracle:oinstall /backup/2025-06-17  <br>
[root@tpeerpdr01]# chown -R oracle:oinstall /opt <br>
