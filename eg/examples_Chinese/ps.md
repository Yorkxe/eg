# 程序查詢

顯示所有執行中的程序

    ps aux


顯示目前使用者的程序

    ps u


顯示程序樹狀結構

    ps f


以完整格式顯示程序

    ps -ef



# 基本用法

顯示所有執行中的程序：

    ps aux


使用更詳細的格式（`-f`）列印所有使用者的進程（`-e`）：

    ps -ef


如果將 `ps` 利用管道傳遞給 `less`，它會更加有用：

    ps -ef | less


列印屬於特定使用者 (`-u`) 的所有程序

    ps -u <username>



# 顯示細節資訊

列印所有程序的詳細輸出 (`-e`)，包括記憶體和 CPU 使用率 (`-v`)，以及 `-f` 提供的擴展資訊：

    ps -evf



# 使用程序名稱尋找

此命令使用 `ps` 顯示 Google Chrome 正在運行的所有程序 (`-e`) (`grep "Google Chrome"`)：

    ps -e | grep "Google Chrome"


