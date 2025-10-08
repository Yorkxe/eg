# 快速尋找檔案

尋找路徑中任何部分符合 foo 的檔案

    locate foo


僅檔名本身（非路徑）符合 foo 的檔案

    locate -b foo


忽略大小寫

    locate -i FoO


計算符合 foo 的檔案數量

    locate -c foo



# 基本用法

`locate` 透過資料庫快速尋找符合模式的檔案：

    locate <pattern>


並非所有檔案都會被納入 locate 資料庫，僅限那些可被所有人存取的檔案（即所有父目錄都將所有人權限設定為可讀的檔案）。
因此，它最常用於查找系統檔案。




# 建立資料庫

`locate` 依賴資料庫，系統通常會自動建立，但有時需手動初始化或更新。



## OSX 10.9

更新資料庫：

    $ cd /
    $ sudo /usr/libexec/locate.updatedb



## Linux

更新資料庫：

    sudo updatedb


