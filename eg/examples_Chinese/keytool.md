# 金鑰管理工具

產生新的 keystore 與金鑰對

    keytool -genkeypair -alias mykey -keyalg RSA -keystore keystore.jks


列出 keystore 內容

    keytool -list -keystore keystore.jks


匯入憑證到 keystore

    keytool -import -alias mycert -file cert.cer -keystore keystore.jks


從 keystore 匯出憑證

    keytool -export -alias mycert -file cert.cer -keystore keystore.jks



# 基本用法

產生新的 keystore 與金鑰對：

    keytool -genkeypair -alias <alias> -keyalg <alg> -keystore <keystore>


