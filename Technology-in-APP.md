### 運用技術
- 開發環境: Android Studio
Android app 的開發,最多人使用的這兩個環境: Android Studio 和 Eclipse。 而對新手來說, Android studio 相較於Eclipse,比較好上手且擁有較快的啟動速度、UI 較漂亮、整合了Gradle 建構工具...等等優點,而最重要的就是它是 Google 推出的,專門為 Android 量身定做,相容性更 高。
- 資料庫的選擇: MySQL
選擇使用 MySQL主要有三個原因,第一操作簡單,第二它提供眾多資料格式可以做彈性的介面,而最後一個原因,也是最主要的原因,是因為它免費且簡易查詢的效率較高。
- 如何連接資料庫: PHP
Android 連接 MySQL 資料庫的常見方式之一是使用PHP程式碼,在PHP中設定資料庫的Host、user、pass...等等, 加上“mysqli_connect()”便可以連接到MySQL,而再用其他不同功能之程式碼進行資料的存取。

### 資料傳輸流程

![](https://i.imgur.com/wSmHcbr.png)

- Upload:
由 Android 手機端發請求,經由 PHP 程式碼,傳遞資料到 MySQL 資料庫。
- Download:
從 MySQL 資料庫抓資料,經由 PHP 程式碼,回傳到 Android 手機端。