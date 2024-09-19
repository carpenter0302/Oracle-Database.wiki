## redo logs 介紹
1.機制
* 每一個 group 預設就一個 member
* 當一個 group 寫滿時，oracle會 log switch 到下一個group 

## Multiplexing redo logs 指令

* 查詢redo log group/member

`select group#,member from v$logfile order by group#;`
* 新增一個 redo member 給 group 1

`alter database add logfile member '/opt/oracle/oradata/efgp16/redo01b.log' to group 1;`
* 檢視 log mode 是哪一個模式

`select log_mode from v$database;`