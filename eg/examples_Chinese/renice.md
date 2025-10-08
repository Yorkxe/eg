# 調整程序優先權

依 PID 調整程序優先權

    renice 10 1234


調整某使用者所有程序的優先權

    renice 5 -u username



# 基本用法

調整程序優先權：

    renice <priority> <pid>

優先權範圍從 -20 (最高優先權) 到 19 (最低優先權)
