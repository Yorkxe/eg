# 傳送網路請求

對 URL 發送 GET 請求

    curl http://www.example.com


以 JSON 負載 (payload) 發送 PUT 請求

    curl -X PUT http://www.example.com -d '{"key": "value"}'


將 data.txt 以 POST 傳送到 URL

    curl -X POST http://www.example.com --data-binary @data.txt


將帶有 Key:Value 的標頭 (header) 以 GET 請求發送到 URL
issue a GET request with a header Key paired to Value

    curl -X PUT http://www.example.com -H "Key:Value"



# Basic Usage

以指定方法對 URL 發送 HTTP 請求，預設為 GET 請求。`-X` 參數可指定其他方法如 PUT、POST：

    curl -X <method> <url>



# Cookies

`curl` 可使用 cookies。`--cookie` 參數可在命令列設定 name=value 型式的cookies。下例會發送 GET 請求、顯示詳細輸出（`-v`），並傳送 TOKEN=data 型式的 cookie：

    curl -v --cookie "TOKEN=data" http://www.example.com



# 查詢集合與範圍

`curl` 可同時對多個 URL 依序發送請求。下例會對 example.com 的 www 與 admin 子網域發送請求：

    curl http://{www,admin}.example.com


也可用方括號指定數字範圍，下例會對 example.com 的 1.txt~4.txt 發送請求：

    curl http://www.example.com/[1:4].txt


您還可以指定步進值。下例會查詢字母表中的字母（`a-z`），並間隔一個字母（`:2`）：

    curl http://www.example.com?letter=[a-z:2]


