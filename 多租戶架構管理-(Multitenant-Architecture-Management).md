## 容器資料庫(CDB)和可插式資料庫(PDB)
### Oracle DB 從21c版本之後，強制使用多租戶架構
1. CDB
* 能包含零個或一個以上 PDB，每個 PDB 都是一個獨立的資料庫
* 本身包含一個根容器資料庫(Root container)，儲存Matadata 和 Data Dictionary
2. PDB
* 雖然 PDB 是一個完全隔離的資料庫，但可以使用共有CDB的一些資源
* 內建設定中，會建立一個名叫 Seed 的 PDB，它就像SQL Server的 Model系統資料庫
* 每個 PDB 都能獨立進行備份、復原、拷貝
### 每個 PDB 共享的組件
1. SGA
2. Background Processes
3. Redo Log Files
4. Control Files

因為共享同一個 Redo Log Files/Control Files，所以 PDB 的 archivelog/noarchivelog 模式要一樣
### 每個 PDB 獨立的組件
1. Data Files 和 Tablespaces
2. Local user 和 Schemas
3. Local Temporary Tablespaces

### 查看掛載在CDB底下中，所有的PDB
`alter session set container = CDB$ROOT;`<br>
`select name, open mode from v$pdbs;`<br>

## 建立新的 PDB
都得用sys as dba才有權限，剛建好的 PDB 會處於關閉的狀況，必須open才能使用，有以下兩種方式建立

1.1 使用 Seed 建立 PDB

`create pluggable database <New pdb名稱>`<br>
`admin user <admin名稱> identified by <密碼>`<br>
`file_name_convert = (<'PDB$Seed路徑'>,<'New PDB路徑'>);`

1.2 複製現有的 PDB

`create pluggable database <新pdb名稱> from <舊pdb名稱>`<br>
`file_name_convert = (<'Old PDB路徑'>,<'New PDB路徑'>);`

2. 把 PDB 開起來並儲存狀態

`alter pluggable database <New pdb名稱> open;`<br>
`alter pluggable database <New pdb名稱> save state;`

3. 在 tnsname.ora 新增 PDB 的 tnsname 並將其設定連線

## 建立 Application Container
1. Application Container 也是依附在 CDB Root，建立要用 sys as dba

`create pluggable database <新Application container名稱> as application container`<br>
`admin user <admin名稱> identified by <密碼>`<br>
`file_name_convert = (<'PDB$Seed路徑'>,<'New Application container路徑'>);`

2. 把 Application Container 開起來並儲存狀態

`alter pluggable database <New Application Container名稱> open;`<br>
`alter pluggable database <New Application Container名稱> save state;`

3. 在 tnsname.ora 新增 Application Container 的 tnsname 並將其設定連線

## 先從 CDB$ROOT unplug PDB 並刪除，但保留相關資料庫檔案。之後重新 plug 回去

1. 用 sys as dba

2. 關閉 PDB

`alter pluggable database <PDB 名稱> close immediate;`

3. 把 metadata 儲存在 xml 這個檔案裡

`alter pluggable database <PDB 名稱> unplug into <'xml路徑'>;`

4. 刪除 PDB

`drop pluggable database <PDB 名稱> keep datafiles;`

5. plug 回去

`create pluggable database <pdb名稱> using <'xml路徑'> nocopy;`<br>
`alter pluggable database <pdb名稱> open;`<br>
`alter pluggable database <pdb名稱> save state;`






