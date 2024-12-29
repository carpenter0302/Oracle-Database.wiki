# 搬移datafile
1. 確認資料檔案的當前位置
在搬移之前，先查詢資料檔案的位置：
SELECT file_name, tablespace_name
FROM dba_data_files;

2. 關閉資料庫（如果需要）
SHUTDOWN IMMEDIATE;

3. 搬移檔案到新位置
mv /u01/app/oracle/oradata/orcl/datafile01.dbf /u02/oracle/data/datafile01.dbf

4. 更新控制檔案中資料檔案的路徑
有兩種方式更新檔案位置，根據是否關閉資料庫決定。

方法一：資料庫關閉（ALTER DATABASE）
1啟動資料庫到 MOUNT 模式：
STARTUP MOUNT;

2指定新路徑：
ALTER DATABASE RENAME FILE '/u01/app/oracle/oradata/orcl/datafile01.dbf' TO '/u02/oracle/data/datafile01.dbf';

3打開資料庫：
ALTER DATABASE OPEN;

方法二：資料庫開啟（ONLINE 表空間）
如果資料檔案不屬於 SYSTEM 或 SYSAUX 表空間，可以使用 OFFLINE 表空間 方法：

1將表空間設為離線：
ALTER TABLESPACE users OFFLINE;

2搬移檔案並更新路徑：
ALTER DATABASE RENAME FILE '/u01/app/oracle/oradata/orcl/datafile01.dbf' TO '/u02/oracle/data/datafile01.dbf';

3將表空間設為在線：
ALTER TABLESPACE users ONLINE;

5. 驗證變更
搬移完成後，檢查新路徑是否已更新：
SELECT file_name, tablespace_name
FROM dba_data_files
WHERE file_name LIKE '/u02/oracle/data%';

# 搬移spfile
1. 查看目前 SPFILE 的路徑：
SHOW PARAMETER spfile;
2. SHUTDOWN IMMEDIATE;
3. 將 SPFILE 移動到新路徑
mv /u01/app/oracle/product/19c/dbs/spfileORCL.ora /u02/new_location/spfileORCL.ora
4. 更新指向 SPFILE 的參考
STARTUP NOMOUNT;
CREATE PFILE='/u01/app/oracle/product/19c/dbs/initORCL.ora' FROM SPFILE='/u02/new_location/spfileORCL.ora';
修改 PFILE 的內容，確認指向新 SPFILE 路徑：
SPFILE='/u02/new_location/spfileORCL.ora'
5. 啟動資料庫並確認 SPFILE 是否被正確加載：
STARTUP;
SHOW PARAMETER spfile;