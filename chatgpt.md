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