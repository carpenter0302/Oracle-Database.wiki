ORACLE DB 還原演練
每季針對關鍵系統做還原演練，需與其他部門協同合作，完成公司資安政策
1.VMWare ESXi 建置虛擬環境，配置與正式環境相同資源
2.架設 Linux RedHat，LVM 磁碟配置、Hostname/iptables/DNS...等設定
3.安裝 Oracle DB，創建群組與帳戶、設定環境變數，執行 silent installation，並使用rsp檔來回覆安裝過程中的設定
4.建置 listener.ora、tnsnames.ora，並到NAS取得備份檔，透過 RMAN 指令還原資料庫

轉移 MS SQL 服務
將快EOS主機上的資料庫服務轉移至最新上線的主機，過程中透過高可用性達成服務不中斷
1.


改善資料庫容量的監控
既有的 Stored Procedure 只記錄 MDF 檔已分配空間，而實際使用空間卻沒紀錄，撰寫新的 Stored Procedure 改善此問題
1.提供更精確的磁碟空間分析，協助判斷可否壓縮，縮減20%以上空間
2.對於資料庫成長趨勢更能掌握，以利未來申請擴充空間







### 當執行了 SET UNTIL SCN 非完整恢復（不包含所有日誌的恢復）後，Oracle 資料庫必須以 RESETLOGS 模式開啟，以重新初始化聯機日誌並重置日誌序號。





觀念1 :
archivelog 之所以能用 restore，是因為 redo log 寫滿後歸檔就會變成 archivelog ，而archivelog 已經是一個實體文件 (在 linux 路徑上的一個文件)。
recover 使用還在 redo log  中的資料

觀念2 :
當做非完全復原時，也就是有指定時間或scn，開啟資料庫alter database open 需要再加  resetlogs
所以當跑以下這一段
run{
restore database;
recover database;
}
就不能加 resetlogs，對嗎?因為那一段是完全復原，也因為是完全復原，舊的 log 沒有跑掉，所以不用再做一次完整備份


