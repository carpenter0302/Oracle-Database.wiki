## 容器資料庫(CDB)和可插式資料庫(PDB)
Oracle DB 從21c版本之後，強制使用多租戶架構
1. CDB
* 能包含零個或一個以上 PDB，每個 PDB 都是一個獨立的資料庫
* 本身包含一個根容器資料庫(Root container)，儲存Matadata 和 Data Dictionary
2. PDB

