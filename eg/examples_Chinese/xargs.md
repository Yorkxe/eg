# 批次處理參數工具

從輸入建立並執行指令列

    echo foo bar | xargs mkdir


搭配 find 批次刪除檔案

    find . -name "*.tmp" | xargs rm


指定輸入分隔符

    xargs -d '\n' command



# 基本用法

從輸入建立並執行指令列：

    xargs <command>


