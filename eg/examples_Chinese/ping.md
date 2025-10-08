# 網路連線測試

檢查是否能夠訪問 www.google.com

    ping www.google.com


10 秒後結束 ping

    ping -w 10 www.google.com


封包之間等待 3 秒

    ping -i 3 www.google.com


傳送 2 次封包後即停止

    ping -c 2 www.google.com


傳送 10 位元組大小的封包而非預設的 56 位元組大小

    ping -s 10 www.google.com



# 基本用法

對主機進行 ping 測試：

    ping <host>


預設情況下，「ping」會傳送一個資料包，包含 56 個字節，外加 8 個位元組的標頭 (header)，共 64 個位元組。您可以使用 size (“-s”) 選項進行調整：

    ping -s <size> <host>


使用 `<CTRL>-c` 停止 `ping`


