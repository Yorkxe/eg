# 查詢 DNS

從 DNS 伺服器取得 example.com 中對 A 記錄

    dig example.com

只顯示 example.com 中 answer 區段所有 IPv4 位址

    dig example.com +noall +answer


只顯示 example.com 的 IPv4 位址

    dig example.com +short


只顯示 example.com 的 Name Server 記錄

    dig example.com NS


顯示 example.com 的 128 位元 IPv6 位址（AAAA 記錄）

    dig example.com AAAA +short


顯示 example.com 的所有 DNS 記錄

    dig example.com ANY


對 192.168.1.42 執行反向 DNS 查詢

    dig -x 192.168.1.42


使用 sns.dns.icann.org 取代預設值作為 DNS 伺服器

    dig @sns.dns.icann.org www.example.com



# 基本用法

從 DNS 伺服器查詢特定域名的所有記錄：

    dig <domain> ANY


從 DNS 伺服器查詢特定類型的記錄：

    dig <domain> <record-type>


查詢特定 DNS 伺服器的網域資訊：

    dig @<DNS-address> <domain>


回傳最簡潔的查詢結果：

    dig <domain> <record-type> +short



# 使用 Google 的公共 DNS 伺服器

Google 維護著公共 DNS 伺服器，形成了世界上最大的公共 DNS 服務。
與其他伺服器一樣，可以使用 `@` 語法存取它們。它們的IPv4 位址分別為 `8.8.8.8` 和 `8.8.4.4`。
它們的兩個 IPv6 位址分別為 `2001:4860:4860::8888` 和 `2001:4860:4860::8844`。
如果設備無法接受 `::` 語法，請將其替換為 `:0:0:0:0:`。這些命令可以進一步擴展為四個零。
以下三個指令等效，但並非所有設備都能識別所有形式的特定 DNS 伺服器

    $ dig @2001:4860:4860::8888 example.com
    $ dig @2001:4860:4860:0:0:0:0:8888 example.com
    $ dig @2001:4860:4860:0000:0000:0000:0000:8888 example.com