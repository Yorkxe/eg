# 字元轉換

將 g 轉為 y，p 轉為 o

    tr gp yo


移除重複（壓縮）e 與 f 字元

    tr -s ef


刪除 e、f、g 字元

    tr -d efg


將小寫字母轉為大寫

    tr '[a-z]' '[A-Z']



# 基本用法

將 `<1st>` 內的字元轉換為 `<2nd>`：

    tr <1st> <2nd>



# 翻譯或替換字符

將 g 轉為 y，p 轉為 o

    $ echo "tgripn" | tr gp yo
    tyrion

快捷方式（`[x*2]`）以單一字元取代多個字元

    $ echo "abcdef" | tr abc "[x*2]y"
    xxydef



# 移除字元

刪除 (`-d`) 目標字元 (`efg`)

    $ echo "teyfrigon" | tr -d efg
    tyrion


刪除 (`-d`) 數字字元 (`[:digit:]`)

    $ echo "111alpha222" | tr -d "[:digit:]"
    alpha


刪除 (`-d`) 單字 (`[:alpha:]`)

    $ echo "111alpha222" | tr -d "[:alpha:]"
    111222


刪除 (`-d`) 空格 (`[:blank:]`)

    $ echo "t y    r i o n" | tr -d "[:blank:]"
    tyrion


刪除（`-d`）除（`-C`）給定字元（`nioryt`）之外的所有內容：

    $ echo "t y   rxxigggo  n" | tr -Cd nioryt
    tyrion


## 重複項

刪除（`-s` 表示「擠壓」）連續的目標重複項（`efg`）

    $ echo "abcdeeefffggghhh" | tr -s efg
    abcdefghhh


