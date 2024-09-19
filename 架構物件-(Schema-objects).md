## Schema 介紹
* 每當我們建立一個user，oracle 就會自動建立一個同名稱的 schema 給該 user 使用。
* tables、indexes、views......等都是一種 Schema objects，預設上並沒有權限能讀取/使用其他 user 的 Schema objects。
## Table Cluster 介紹
* 一種特殊儲存資料的結構，可以讓多個tables中相關的資料存在磁碟的同一個區塊中
* 能提高查詢的性能
* 減少磁碟讀取所需要的時間
## Synonym 介紹
* 讓 user 替一個 DB 的物件(EX:table、view......等)建立一個別名
* 簡化SQL並提升安全性
* 可分為 private 和 public
> private : 由一個特定 user 擁有，使用的範圍只限定在這個 user 自己的 Schema 內使用<br>
> public : 由 DB 內所有的使用者共同擁有，在這個 DB 內的使用者都可以使用
* 假如分別有兩個 PDB1 跟 PDB2，在PDB1設定一個 public synonym ，PDB2是沒辦法使用該 public synonym