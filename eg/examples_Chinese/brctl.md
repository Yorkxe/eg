# brctl

列出所有橋接器：

    brctl show


建立橋接器 `br1`：

    brctl addbr br1


將介面 `eth0` 加入橋接器 `br1`：

    brctl addif br1 eth0


從橋接器 `br1` 刪除介面 `eth0`：

    brctl delif br1 eth0


刪除橋接器 `br1`：

    brctl delbr br1



# 進階用法

顯示橋接器 `br1` 學到的 MAC 位址及來源埠：

    brctl showmacs br1


在橋接器 `br1` 開啟 STP：

    brctl stp br1 on


將橋接器 `br1` 的 MAC 位址老化時間設為 0 秒，這會讓橋接器不學習 MAC 位址：

    brctl setageing br1 0


顯示橋接器 `br1` 的詳細資訊：

    brctl showstp br1


