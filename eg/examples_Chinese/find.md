# 搜尋檔案

搜尋 searchdir 資料夾內名為 file.txt 的檔案

    find ./searchdir -name file.txt


僅搜尋 searchdir 內的目錄

    find ./searchdir -type d


顯示更多資訊

    find ./searchdir -name 'file.txt' -ls



# 基本用法

搜尋符合名稱的檔案與資料夾：

    find <searchdir> -name <name>



# 依名稱搜尋

搜尋 `/searchdir` 資料夾內名為 `file.txt` 的檔案與目錄：

    find ./searchdir -name file.txt



## 不區分大小寫

使用 `-iname` 進行不區分大小寫的名稱搜尋：

    $ find ./searchdir -iname file.txt
    ./searchdir/file.txt
    ./searchdir/bar/FiLe.TxT



## 通配符

通配符需加上引號

搜尋以 `prefix` 開頭的檔案：

    $ find ./searchdir -name "prefix*"
    ./searchdir/prefix.txt
    ./searchdir/prefixAndMore.txt



# 依類型搜尋

## 僅檔案

Will find files (`-type f`) but not directories named `foo`:
僅搜尋名稱為 `foo` 的檔案 (`-type f`)，不搜尋資料夾：

    find ./searchdir -type f foo



## 僅目錄

僅列出目錄，需加上 `-type d`：

    $ find ./searchdir -type d -name 'directory'
    ./searchdir/directory



# 檔案大小

使用 `-size` 參數後接數字與單位，若不加單位則以區塊為單位進行比對

搜尋剛好兩個位元組的檔案 (`-size 2c`)，`c` 代表字元：

    find ./searchdir -size 2c


搜尋剛好 2 KB 的檔案 (`-size 2k`)：

    find ./searchdir -size 2k


搜尋剛好 2 MB 的檔案 (`-size 2M`)：

    find ./searchdir -size 2M



## 範圍搜尋

在數值前加上 `+` 代表大於等於此數值，`-` 代表小於等於此數值

搜尋大於 5 KB 的檔案 (`-size +5k`)：

    find /dir/to/search +5k


搜尋小於 5 KB 的檔案 (`-size -5k`)：

    find /dir/to/search -5k



# 時間

也可以依據檔案最後被更動、修改或存取的時間來過濾檔案

`-ctime` 參數會搜尋 inode 或檔案最後被更動的時間，包括更新檔案屬性（如擁有者或權限）以及檔案內容的修改

`-mtime` 參數會搜尋檔案最後被修改的時間

`-atime` 參數會搜尋檔案最後被存取的時間，包括被其他命令列工具存取

這些參數可以用秒（`s`）、分鐘（`m`）、小時（`h`）、天（`d`）或週（`w`）來表示。參數前加上 `+` 代表大於條件，`-` 代表小於條件

搜尋在 20 分鐘內被修改過的檔案 (`-mtime -20m`)：

    find /searchdir -mtime -20m


搜尋在 2 週前被存取的檔案 (`-atime -w2`)：

    find /searchdir -atime -w2


或者，你也可以用 `-newer` 參數搜尋比另一個檔案更新的檔案：

    find /searchdir -newer other.txt



# 深度

僅搜尋深度為兩層的檔案與目錄 (`-depth 2` 或 `-d 2`)：

    $ find ./one -depth 2
    ./one/two
    ./one/foo.txt


僅搜尋深度大於等於兩層 (`-mindepth 2`) 且小於等於三層 (`-maxdepth 3`) 的檔案 (`-type f`)：

    $ find ./one -type f -mindepth 2 -maxdepth 3
    ./one/twoLevels.txt
    ./one/two/threeLevels.txt



# 布林運算子

預設情況下，參數之間是 AND 的關係，但也可以使用 OR 和 NOT 運算子


## AND

列出大於 500 KB (`+500k`) 且檔名為 `bigFile.txt` (`-name bigFile.txt`) 的檔案，
以下兩個指令是等價的：

    $ find ./searchdir -size +500k -name bigFile.txt
    $ find ./searchdir -size +500k -and -name bigFile.txt


## OR

列出大於 500 KB (`+500k`) 或檔名為 `smallFile.txt` (`-or -name smallFile.txt`) 的檔案：

    find ./searchdir -size +500k -or -name smallFile.txt


## NOT

列出大於 50 MB (`-size +50M`) 且檔名不是 `unwanted.txt` (`-not -name unwanted.txt`) 的檔案：

    find ./searchdir -size +50M ! -name unwanted.txt



# 對搜尋結果執行指令

可以使用 `-exec` 參數對所有符合的檔案執行指令。
字串 `{}` 會被符合的檔案名稱取代，指令必須以跳脫的分號 (`\;`) 結尾


## 更改權限

將所有檔案 (`-type f`) 的權限改為 755 (`-exec chmod 755 '{}' \;`):

    find ./searchdir -type f -exec chmod 755 '{}' \;


## 刪除檔案

刪除有其專屬參數的檔案。搜尋所有以波浪號結尾的檔案 (`-name '*~'`)，並刪除它們 (`-delete`)：

    find ./searchdir -type f -name '*~' -delete


