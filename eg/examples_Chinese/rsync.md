# 檔案同步工具

同步目錄到遠端伺服器

    rsync -avz ./dir user@host:/path/


同步並刪除目標端不存在的檔案

    rsync --delete -avz ./dir user@host:/path/


顯示傳輸進度

    rsync --progress -avz ./dir user@host:/path/



# 基本用法

同步目錄到遠端伺服器：

    rsync -avz <source> <user>@<host>:<destination>


