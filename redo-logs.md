## redo logs 機制


## Multiplexing redo logs 指令

* 查詢redo log group/member

`select group#,member from v$logfile order by group#;`
* 新增一個 redo member 給 group 1

`alter database add logfile member '/opt/oracle/oradata/efgp16/redo01b.log' to group 1;`
* 檢視 log mode 是哪一個模式

`select log_mode from v$database;`