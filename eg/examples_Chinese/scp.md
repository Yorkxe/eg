# 安全複製檔案


複製檔案到遠端伺服器

    scp foo.txt user@host:/path/


遞迴複製目錄

    scp -r mydir user@host:/path/


從遠端伺服器複製檔案到本地

    scp user@host:/path/foo.txt .



# 基本用法

複製檔案到遠端伺服器：

    scp <file> <user>@<host>:<destination>


