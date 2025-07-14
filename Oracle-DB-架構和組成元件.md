## Instance 和 DB 的關係
* 一個DB，可以被一個或是多個Instance來管理。
* 一個Instance，不能管理多個DB。
* 一個主機，可以安裝一個或是多個Instance。
## Instance 組成元件由 SGA(System Global Area)和 background process 後臺運作程式，所共同組成 
###  * SGA 負責管理控制和儲存共享資料的重要記憶體區域，資料會因為主機重啟而消失，以下為它的重要元件和功用
1. Shared Pool : 儲存共享 SQL 以及 PL/SQL(ex:搜尋的執行計畫)，所以當執行重複的搜尋時，DB 可以在這裡迅速取得執行計畫。
2. Large Pool : 能幫助DB管理大量的記憶體分配，尤其是備份/還原。
3. Buffer Cache : 佔有最大的記憶體空間，負責存放暫時從資料檔案讀取的資料，能加速 input/output。
4. Redo Log Buffer : Redo Logs 是 DB 變動更改的資訊，也就是當執行 update/insert/delete 時，DB會將這些操作生成相對應的log，藉此保障一致性。當DB有操作變動時，這些操作就會被寫入 Redo Log Buffer 中。
### * Background process 會互相協調合作管理 DB 各個面向，確保運作正常
1. Process Monitor : 程序執行失敗時，負責復原程序並退回進行中的交易，清理閒置的 sessions 以及解鎖上鎖(Lock)的物件。
2. System Monitor : DB 故障時，執行 Instance 的復原，也會清理與失敗程序相關的記憶體空間和CPU資源。總之跟segment/extent相關的管理都是SMON負責。
3. Database Writer : 定期將 Buffer Cache 暫存的資料寫入磁碟裡的 Data Files。
4. Log Writer : 將重做的 DB 活動紀錄從 Redo Log Buffer 寫入磁碟裡的 Online Redo Log。
5. Checkpoint : 向 Database Writer 發出信號，使 Database Writer 寫入磁碟裡，頻率越高代表 Instance 復原時間會越短。
## DB 組成元件由以下三個所組成
1. Data Files : 存在 OS 上的實體檔案，有 table、index、views、sequences、function 和 triggers，檔案不會因主機重啟而消失
2. Control Files : 詳細記錄 DB 的重要資訊(ex:DB名稱、建立的時間、各個 Files 的名稱和位置)，啟動 DB 時必須先讀取 Control Files 的資料才能正常啟動，因此 Control Files 損毀 DB 也會掛掉，官方建議複製多個 Control Files 來提高容錯率。Control Files 也對於 DB 的復原和操作極為重要，因此要定期監控和備份。
3. Online Redo Log : 存放所有發生在 DB 的變動(ex:DB物件的建置和資料的新增、修改以及刪除...)，當一個日誌檔案被寫滿後，新的資料會被寫入下一個 Redo Log，這叫做動態循環，這設計有助於 DB 發生異常時確保 DB 一致性和可復原性，DBA 需要密切關注 Online Redo Log 使用情況。
## Oracle DB 高可用性由 RAC (Real Application Cluster) 和 Data Guard 所達成
### 1. RAC : 
* 是一個強大的叢集技術，能讓多個Instance來共同管理一個DB和資料儲存空間，通常一個Instance對應一個節點。
* Oracle VIP (Virtual IP) 是RAC中的虛擬IP，用來實現節點故障轉移，當RAC啟動時，Oracle會將叢集中的節點做VIP的分配，當其中一個節點故障時，VIP能馬上重新分配給其他健康的節點。
* 屬於 active/active 擴展性方案。
### 2. Data Guard : 
* 由一個 Pirmary DB 和多個 Standby DB 組成，Pirmary 會透過 Redo Log 將資料變更同步到 Standby。
* Data Guard 會透過 Broker/Observer 持續檢視 Pirmary 的狀況，當 Pirmary 故障時，Data Guard 就會切換到 Standby。
* 屬於 active/passive 異地備援方案。


