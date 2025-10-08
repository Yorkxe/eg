# 複製檔案

複製 original.txt 並以 copy.text 命名複製的檔案

    cp original.txt copy.txt


複製目標目錄並以 directory_copy 命名

    cp -R directory directory_copy

若會覆蓋既有檔案則提示

    cp -i foo.txt directoryWithFoo/



# 基本用法

複製檔案：

    cp <original_file> <copied_file>

用遞迴（`-R`）參數複製目錄：

    cp -R <original_directory> <copied_directory>



# 資料夾

若被複製的目錄參數以 `/` 結尾，行為會不同。加 `/` 代表只複製內容，不加則複製整個目錄。例如 `cp -R foo/ bar` 會把 `foo` 內容複製到 `bar`，`cp -R foo bar` 則會把 `foo` 目錄本身複製到 `bar`。


