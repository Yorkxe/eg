# adb

在設備開啟一個 shell

    adb shell


在遠端設備複製本地的檔案

    adb push local.txt /sdcard/remote.txt


從遠端設備複製檔案

    adb pull /sdcard/remote.txt local.txt


在設備安裝 apk

    adb install app.apk


列出所有連接的設備

    adb devices


在 shell 執行 ls /sdcard 並返回

    adb shell ls /sdcard/


打印所有的 adb 幫助
   
    adb help



# 基本使用方式

打印出最常使用的 adb 指令

    adb <command>


將本地的檔案複製到遠端設備

    adb push <local> <remote>



從遠端設備複製檔案到本地

    adb pull <remote> <local>


在 shell 執行指令

    adb shell <command>



# 安裝/解除安裝 apk 檔案

安裝一個尚未存在於裝置上的 apk：

    adb install app.apk


如果裝置上已經有舊版本，使用 `-r` 參數進行升級。這會保留現有資料，就像從應用商店升級一樣進行升級：

    adb install -r app.apk



解除安裝與 `org.package.app` 相關的應用程式：

    adb uninstall org.package.app



# 日誌（Logging）

可以使用 `adb logcat` 來導出和搜尋裝置的日誌。

導出所有裝置日誌並持續監控，直到按下 `<CTRL>-c`：

    adb logcat


導出所有裝置日誌並斷開連線（`-d`）：

    adb logcat -d


日誌訊息會帶有標籤。此指令只會導出標籤為 ConnectivityService 的日誌（`-s ConnectivityService`）：

    adb logcat -s ConnectivityService

日誌訊息有優先等級。指定優先等級會返回該等級及以上的所有訊息。從低到高依序為 詳細 (Verbose)（`V`）、除錯 (Debug)（`D`）、資訊 (Info)（`I`）、警告 (Warn)（`W`）、錯誤 (Error)（`E`）、重大 (Fatal)（`F`）。等級必須搭配標籤使用，`*` 代表所有標籤。以下指令會顯示所有標籤（`*`）等級為 Error 及以上的訊息（`:E`）：

    adb logcat '*:E'


以下指令會顯示標籤為 ConnectivityService，等級為除錯 (Debug) 及以上的所有訊息：

    adb logcat 'ConnectivityService:D'


清除裝置上的日誌（`-c`）：

    adb logcat -c

傳入無法被解讀為有效指令的參數（如 `:W`），可顯示 `adb logcat` 的說明：

    adb logcat `:W`



# `shell` 的強大功能

`adb shell` 指令可以在 Android 裝置上執行的多種程式，提供系統、已安裝套件等深入資訊。



# 活動管理器（Activity Manager）

`am` 代表 Activity Manager，可搭配 `adb shell` 執行各種與 Activity 相關的操作。

以下指令會啟動 `org.package.app` 套件中的 `ExampleActivity`。Activity 名稱必須是相對名稱，因此完整名稱為 `org.package.app.ExampleActivity`：

    adb shell am start org.package.app/.ExampleActivity

強制停止與 `org.package.app` 相關的所有內容：

    adb shell am force-stop org.package.app

可以使用 `broadcast` 參數向應用程式廣播訊息物件。以下指令會向所有應用程式發送 `android.os.action.DISCHARGING` 訊息：

    adb shell am broadcast -a android.os.action.DISCHARGING

不帶參數執行可顯示完整的 `am` 說明：

    adb shell am



# 取得系統資訊

`service` 和 `dumpsys` 指令可搭配 `adb shell` 使用，列印裝置狀態資訊。

列印所有執行中服務的大量系統資訊：

    adb shell dumpsys

列印目前 CPU 狀態：

    adb shell dumpsys cpuinfo

列出裝置上所有執行中的服務（`list`）：

    adb shell service list

檢查裝置上是否存在 wifi 服務（`check wifi`）：

    adb shell service check wifi

可使用 `dumpsys` 導出特定服務的資訊，以取得特定系統資訊。

僅列出 wifi 服務的資訊（`dumpsys wifi`）：

    adb shell dumpsys wifi

顯示 `meminfo` 服務回傳的記憶體資訊：

    adb shell dumpsys meminfo

顯示特定套件的記憶體資訊：

    adb shell dumpsys meminfo org.package.app

使用 `package` 服務可取得特定應用程式的資訊。此指令會顯示應用程式相關的 MIME 類型、已匯出的內容解析器、授權、權限等：

    adb shell dumpsys package org.package.app



## 進階導出選項

`dumpsys` 的某些參數可加上 `-h` 以顯示該指令的額外說明。常用的有：`activity`、`window`、`meminfo`、`package`、`batteryinfo`。

以下指令會顯示 `activity` 參數的所有說明：

    adb shell dumpsys activity -h



# 套件管理器

`pm` 代表 Package Manager，可用來顯示裝置上已安裝套件的資訊。

列出所有已安裝套件：

    adb shell pm list packages

查看已安裝套件及其相關檔案：

    adb shell pm list packages -f

列出裝置上所有已知權限：

    adb shell pm list permissions -d -g

應用程式對特定的套件名稱請求的權限進行授予（`grant`）或撤銷（`revoke`）。此指令會撤銷 `org.package.app` 的錄音權限：

    adb shell pm revoke org.package.app android.permission.RECORD_AUDIO

查看特定套件的詳細資訊：

    adb shell pm dump org.package.app


不帶參數執行可顯示完整的 `pm` 說明：

    adb shell pm



## 從裝置拉取 apk

`pm` 可與 `path` 指令搭配取得套件的 apk 檔案路徑。搭配 `adb pull` 可將 apk 從裝置拉取下來。以下指令會查詢 `com.google.android.calendar` 的 apk 路徑並拉取到目前目錄：

    $ adb shell pm path com.google.android.calendar
    /data/app/com.google.android.calendar-1/base.apk
    $ adb pull /data/app/com.google.android.calendar-1/base.apk



# 檢查受保護的儲存空間

預設情況下，大多數應用程式會將資料儲存在受保護的儲存空間，未取得 root 權限無法輕易存取這些資料，這讓除錯變得困難。不過可以用 `adb backup` 指令來解決。

以下指令會針對 `org.package.app` 套件建立受保護儲存空間的備份，並以 `backup.ab` 儲存。備份檔案格式開頭是可讀文字（檔案類型與版本），接著是壓縮的 tar 檔。假設版本號為 1 byte，壓縮內容從第 24 byte 開始。

我們用 `dd` 只取出壓縮部分，再用 python 解壓縮並存成 tar 檔。最後用 `tar` 指令解壓縮，還原成手機上的應用程式目錄。注意執行 `adb backup` 後需在裝置上手動確認，`\` 為 shell 換行符號：

        $ adb backup -f ./backup.ab org.package.app
        $ dd if=./backup.ab bs=1 skip=24 \
            | python -c "import zlib,sys;sys.stdout.write(\
            zlib.decompress(sys.stdin.read()))" >backup.tar
        $ tar vfx backup.tar