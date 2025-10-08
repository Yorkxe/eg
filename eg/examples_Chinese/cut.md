# 取出欄位

以 ':' 分割行並顯示第二欄

    cut -d ':' -f2 input.txt


以 Tab 分割並顯示第2到第8欄

    cut -f 2-8 input.txt


顯示每行的第2個字元

    cut -c 2 characters.txt


顯示每行的第1到第10個字元

    cut -c 1-10 characters.txt



# 基本用法

以分隔符分割並列印特定欄位：

    cut -d '<delimiter>' -f <fields> <file>



# 指定分隔符與欄位

欄位以數字指定，從1開始。欄位可用逗號 (`,`) 分隔，並提供範圍以（-）分隔。

以下檔案用於範例：

    $ cat cut.txt
    a b:foo:c d
    bar:baz 2:last


以空白分割 (`-d ' '`)，顯示第2欄起所有欄位 (`-f 2-`)：

    $ cut -d ' ' -f 2- cut.txt
    b:foo:c d
    2:last


以冒號分割 (`-d ':'`)，顯示第1與第3欄 (`-f 1,3`)：

    $ cut -d ':' -f 1,3 cut.txt
    a b:c d
    bar:last


以 `a` 分割 (`-d 'a'`)，顯示第1到第3欄 (`-f 1-3`)：

    $ cut -d 'a' -f 1-3 cut.txt
    a b:foo:c d


