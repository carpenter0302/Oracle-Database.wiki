oracle備份


run {
    backup as compressed backupset database format '/backup/efgp16/db_full/2024-11-07/%d_DB_%s_%T_%U.rman' filesperset 5;
    sql 'alter system archive log current';
    backup as compressed backupset archivelog all format '/backup/efgp16/arclog/2024-11-07/%d_ARC_%s_%T_%U.rman' skip inaccessible filesperset 20 delete all input;
    backup current controlfile format '/backup/efgp16/db_full/2024-11-07/%d_CTL_%s_%T_%U.rman';
    backup spfile format '/backup/efgp16/db_full/2024-11-07/%d_SPFILE_%s_%T_%U.rman';
    crosscheck archivelog all;
    delete noprompt force expired archivelog all;
    delete force noprompt obsolete;
}



ASSM assigns blocks to one of four fullness categories based on what percentage of the block is allocated for rows<br>
這個敘述是正確的。在 ASSM 模式中，Oracle 資料庫根據區塊的填充程度（以已使用空間的百分比為基準）將其分類為四個不同的類別，這些類別用於更有效地分配和管理段內的區塊。這四個類別通常包括幾個階段，例如「空」、「部分滿」、「幾乎滿」和「滿」，以幫助分配操作定位適當的區塊。<br>


Insert operations always attempt to find blocks with free space appropriate to the length of the row being inserted<br>
這個敘述是正確的。對於插入操作，ASSM 會嘗試定位包含足夠空間的區塊來存放新插入的資料行。這樣可以幫助減少區塊的碎片化，提高插入操作的效率，並確保資料行適當地分佈在不同的區塊中。<br>


