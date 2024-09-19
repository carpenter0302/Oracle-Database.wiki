## redo logs 介紹
1.Multiplexing 機制
* 每一個 group 可以有一個以上的 member，同個 group 的 member 資料內容一樣，越多member容錯能力越高
* 當一個 group 寫滿時，oracle會 log switch 到下一個 group ，以循環方式連續寫入
* 通常會將同個group中的member，設定在不同disk driver上

## Multiplexing redo logs 指令

* 查詢redo log group/member

`select group#,member from v$logfile order by group#;`
* 新增一個 redo member 給 group 1

`alter database add logfile member '/opt/oracle/oradata/efgp16/redo01b.log' to group 1;`
* 檢視 log mode 是哪一個模式

`select log_mode from v$database;`