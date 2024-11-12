在oracle資料庫中，先做一次備份，完成後把其中一筆資料update成錯的，再做資料庫還原，但還原出來的資料還是錯誤資料，以下是我下的指令，哪裡錯了?以及指令該怎麼修改

1.備份
run {
backup as compressed backupset database format '/backup/efgp16/db_full/2024-11-12/%d_DB_%s_%T_%U.rman' filesperset 5;
sql 'alter system archive log current';
backup as compressed backupset archivelog all format '/backup/efgp16/db_full/2024-11-12/%d_ARC_%s_%T_%U.rman' skip inaccessible filesperset 20 delete all input;
backup current controlfile format '/backup/efgp16/db_full/2024-11-12/%d_CTL_%s_%T_%U.rman';
backup spfile format '/backup/efgp16/db_full/2024-11-12/%d_SPFILE_%s_%T_%U.rman';
crosscheck archivelog all;
delete noprompt force expired archivelog all;
delete force noprompt obsolete;
}

2.把資料 update 成錯的
UPDATE jonathankao.employees SET email = 'xxfdlfdgfrtgvbrhoo' WHERE id = '04181';

3.做歸檔
 alter system archive log current;

4.刪除 /opt/oracle/arclog/efgp16 的.arc

5.復原
shutdown immediate;
startup nomount;
alter database mount;
run {
RESTORE DATABASE;
RECOVER DATABASE;
}
alter database open;


### 因為缺乏使用還原點（restore point）或還原至特定時間點的步驟，這可以通過 TIME 或 SCN 指定恢復目標。


`shutdown immediate;`<br>

`startup nomount;`<br>
`alter database mount;`<br>
`run {`<br>
`    set until scn 123456;  -- 將 SCN 設置為備份時的 SCN`<br>
`    RESTORE DATABASE;`<br>
`   RECOVER DATABASE;`<br>
`}<br>`
`alter database open resetlogs;`<br>
### 當執行了 SET UNTIL SCN 非完整恢復（不包含所有日誌的恢復）後，Oracle 資料庫必須以 RESETLOGS 模式開啟，以重新初始化聯機日誌並重置日誌序號。

