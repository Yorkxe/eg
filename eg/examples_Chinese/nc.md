# 網路連線工具

連線到 TCP 埠口

    nc example.com 80


監聽某個埠口

    nc -l 1234


透過 TCP 傳送檔案

    nc -l 1234 > received.txt
    nc host 1234 < file.txt



# 基本用法

連線到 TCP 埠口：

    nc <host> <port>


