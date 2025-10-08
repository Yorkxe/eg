# 網路介面設定

顯示所有網路介面

    ifconfig


啟用 eth0 介面

    ifconfig eth0 up


停用 eth0 介面

    ifconfig eth0 down


指定 IP 給 eth0

    ifconfig eth0 192.168.1.100



# 基本用法

顯示所有網路介面：

    ifconfig

顯示網路介面資訊

    ifconfig

顯示 MAC 地址

    ifconfig | grep ether


將 en0 設置新 MAC 地址

    sudo ifconfig en0 ether aa:bb:cc:dd:ee:ff


顯示本地 IP 地址

    ifconfig | grep 'inet ' | grep -v '127.0.0.1' | cut -d' ' -f2


設置網路參數

    sudo ifconfig <interface> <family> <new_address>


