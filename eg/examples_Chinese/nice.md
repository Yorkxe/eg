# 設定程序優先權

以較低優先權執行指令

    nice -n 10 command


以較高優先權執行指令（需 root 權限）

    sudo nice -n -10 command



# 基本用法

以特定優先權執行指令：

    nice -n <priority> <command>


優先值範圍從 -20 ( 最高優先權 ) 至 19 ( 最低優先權 )
Niceness values range from -20 (highest priority) to 19 (lowest priority).


