### Instance 由 SGA(System Global Area)和 background process 後臺運作程式，所共同組成 
* SGA負責管理控制和儲存共享資料，以下為它的重要元件和功用
1. Shared Pool : 儲存共享SQL以及PL/SQL(ex:搜尋的執行計畫)，所以當執行重複的搜尋時，DB可以在這裡迅速取得執行計畫。
2. Large Pool :
