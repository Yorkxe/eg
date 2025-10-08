# 顯示日期時間

顯示目前日期與時間

    date


以 UTC 格式顯示目前日期與時間

    date -u


以自訂格式顯示目前日期與時間

    date +'%Y-%m-%d %H:%M:%S'


顯示指定時區的目前日期（用 `tzselect` 查詢時區名稱）

    TZ='Europe/Paris' date


將自 1970-01-01 00:00:00 UTC+0 起的秒數轉換為日期

    date -d @2147483647



# 基本用法

以特定格式顯示目前日期與時間：

    date +'<format>'


省略 format 參數會以預設格式顯示當前日期時間。詳細格式說明見下方「常用日期格式」。



# 設定系統時間

`date` 指令也可用來設定系統時鐘。語法依作業系統而異，僅超級使用者可設定日期，範例皆以 `sudo` 開頭。格式為 `mmddHHMMccyy.ss`，可以使用 `122414452014` 表示2014/12/24 下午2:45。
The format of the string is `mmddHHMMccyy.ss` To refer to the date December 24th, 2014 at 2:45 in the afternoon you would use the string `122414452014`.



## Linux

將系統時鐘設為 2014/12/24 下午2:45：

    sudo date --set='122414452014'



## OSX

將系統時鐘設為當天下午5:15：

    sudo date 1715



# 版本說明

Linux 版的 `date` 支援的功能較 OSX 版多。安裝 `coreutils`（使用 `brew install coreutils` 安裝）後，OSX 上也可以使用相似功能，並使用 `gdate`。



# 日期與時間的轉換

`date` 可用來變更日期與時間的格式。將人類可讀的日期（`--date='Mar 27, 2016 2:45PM'`）轉換為機器可讀的 mm-dd-yy HH:MM 格式（`+'%y-%m-%d %H:%M'`）：

    date --date='<date string>' +'<format>'



# 常用日期格式

傳遞給 `date` 的格式字串中有效的參數在此彙整。



## 日期

`%Y`: 年 (例如：2015)
`%m`: 月 (01..12)
`%d`: 日期 (01..31)
`%F`: 完整日期；等同於 %Y-%m-%d


## 時間

`%H`: 小時 (00..23)
`%M`: 分鐘 (00..59)
`%S`: 秒 (00..60)
`%T`: 時間，等同於 %H:%M:%S
`%I`: 小時 (01..12)
`%p`: 當地語言的 AM 或 PM 等價詞；若不明則為空白
`%r`: 當地語言的 12 小時制時間 (例如：11:11:04 PM)


## 時戳 Timestamp

`%s`: 自 1970-01-01 00:00:00 UTC+0 起的秒數



# 進階範例

以內建標準顯示當前日期與時間:

Show the current date and time using built-in standards:
    date --iso-8601
    date --rfc-2822
    date --rfc-3339=seconds
    date --utc


顯示美國西岸下星期五晚上9點的當地時間：

    date --date='TZ="America/Los_Angeles" 09:00 PM next Friday'


將日期字串轉換為時戳：

    date --date='Tue, 23 Jun 2015 11:21:42 +0200' +%s


顯示未來三個月零一天的日期：

    date --date='3 months 1 day'


顯示今年聖誕節是星期幾：

    date --date='25 Dec' +%A


將系統時鐘向前調整兩分鐘：

    date --set='+2 minutes'


更完整的文件與範例可參考 http://www.gnu.org/software/coreutils/date 或使用指令 `info coreutils 'date invocation'`。