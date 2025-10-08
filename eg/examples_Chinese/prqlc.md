# PRQL 編譯器

互動式執行編譯器

    prqlc compile


編譯 .prql 檔案並輸出到標準輸出

    prqlc compile file.prql


編譯 .prql 檔案為 .sql 檔

    prqlc compile source.prql target.sql


編譯查詢語句

    echo "from employees | filter has_dog | select salary" | prqlc compile


監控目錄並於檔案變更時自動編譯

    prqlc watch path/to/directory


