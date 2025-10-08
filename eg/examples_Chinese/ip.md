# 網路介面管理

顯示所有網路介面

    ip addr

啟用 eth0 介面

    ip link set eth0 up


停用 eth0 介面

    ip link set eth0 down


顯示路由表

    ip route



# 基本用法

顯示所有網路介面：

    ip addr


使用 `ip` 指令顯示並設定主機介面的網路參數。
`ip` 後面的第一個參數稱為物件 (OBJECT)。
輸入 `ip` 即可查看電腦上有效的物件參數清單。
在物件後面輸入 `help`即可提供更詳細的資訊。
這將顯示有關 `addr` 物件的資訊：

    ip addr help



# 地址解析協定 Address Resolution Protocol (ARP)

顯示 ARP 快取

    ip neigh show


新增新的 ARP 條目。有效的 STATE 參數包括「permanent」、「noarp」、「stale」和「reachable」：

    ip neigh add <IPAddress> lladdr <MAC/LLADDRESS> dev <DEVICE> nud <STATE>


刪除 ARP 條目

    ip neigh del <IPAddress> dev <DEVICE>


刷新 ARP 條目

    ip -s -s n f <IPAddress>



# OSX

OSX 系統預設不提供 `ip` 功能。
請安裝 `iproute2mac` 來啟用 `ip`（`brew install iproute2mac`）。
這個工具與 Linux 上的 `ip` 類似，但並不完全相同，此處的一些範例可能無法運行。

