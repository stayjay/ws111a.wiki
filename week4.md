[網路基礎 — TCP/ IP ](https://medium.com/@miahsuwork/%E7%AC%AC%E5%85%AD%E9%80%B1-%E7%B6%B2%E8%B7%AF%E5%9F%BA%E7%A4%8E-tcp-ip-f89cc09f1f36)談了資料傳遞的過程當中會經過層層的協定（中間 Internet），這邊我們將來談談兩側的部分

![失敗](https://miro.medium.com/max/1400/0*s2u2kEx-8rAhxGaW)

Client & Server

在傳遞資訊的兩端我們稱之為「客戶端（Client）」、「伺服器端（Server）」

客戶端（Client）

以網頁來說就是你的瀏覽器（Browser），會發出「請求 Request」傳遞到 Server 端。

伺服器端（Server）

收到 Request 後，會開始處理資料，然會回傳「回應 Response」到 Client 端。

應用層：HTTP 及 DNS

HTTP 及 DNS 都是屬於 TCP/IP 的應用層，以下詳細說明這兩個東西：

HTTP
全名 HyperText Transfer Protocol，中文為超文本傳輸協定
是全球資訊網的通訊基礎，當我們在上網或網頁前端跟後端做溝通時就要遵照 HTTP 「協定」
預設 port ：80
以傳紙條的來說就是你要哪種服務？訂便當、訂飲料、借籃球…，所以如果你要透過網路服務，就要遵照 HTTP 「協定」。

HTTPS
全名 HyperText Transfer Protocol Secure，中文為超文本傳輸安全協定
由於 HTTP 一直都有安全性的問題，因此 HTTPS 就是基於 HTTP 並利用 SSL/TLS 將資訊加密封包的另一種更安全的協定。
預設 port ：443

瀏覽器只是一個應用程式
其實瀏覽器幫我們做的就是發送一堆 Request、接收一堆 Response，根據 html 裡面的內容再進行資源下載，而更詳細 request 發送順序可參考以下：

DNS 將 url 解析成 IP 位置，
瀏覽器(Client)將 IP 包成一個 Request 發送出去。
Request 透過 Internet 的層層協定 發送到 Server 端。
Server 端解析 Request
在 data center 撈取有關 JavaScript 的資料
包成一個 Response 回傳。
Client 端開始解析 Response、解析 .html 檔案。
根據 .html 的檔案內容，一旦發現有 CSS、JS 或 image 等檔案，再發送個檔案的 Request 。
Client 端發送完包含在 html 所有資源的 Request。
開始下載資源（CSS、JS 或 image）。
渲染網頁。

HTTP是一種用於獲取諸如 HTML 文檔之類的資源的[協議。](https://developer.mozilla.org/en-US/docs/Glossary/Protocol)它是 Web 上任何數據交換的基礎，它是一個客戶端-服務器協議，這意味著請求由接收者發起，通常是 Web 瀏覽器。從提取的不同子文檔（例如，文本、佈局描述、圖像、視頻、腳本等）中重建完整的文檔。

![失敗](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview/fetching_a_page.png)

客戶端和服務器通過交換單獨的消息（而不是數據流）進行通信。客戶端（通常是 Web 瀏覽器）發送的消息稱為請求，服務器發送的作為應答的消息稱為響應。

![失敗](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview/http-layers.png)

HTTP 設計於 1990 年代初期，是一種隨時間發展的可擴展協議。[它是通過TCP](https://developer.mozilla.org/en-US/docs/Glossary/TCP)或通過[TLS](https://developer.mozilla.org/en-US/docs/Glossary/TLS)加密的 TCP 連接發送的應用層協議，儘管理論上可以使用任何可靠的傳輸協議。由於其可擴展性，它不僅用於獲取超文本文檔，還用於獲取圖像和視頻或將內容髮佈到服務器，例如 HTML 表單結果。HTTP 還可用於獲取部分文檔以按需更新網頁。



[基於 HTTP 的系統的組件](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview#components_of_http-based_systems)
HTTP 是一種客戶端-服務器協議：請求由一個實體發送，即用戶代理（或代表它的代理）。大多數情況下，用戶代理是一個 Web 瀏覽器，但它可以是任何東西，例如，一個爬取 Web 以填充和維護搜索引擎索引的機器人。

每個單獨的請求都被發送到服務器，服務器處理它並提供一個稱為response的答案。在客戶端和服務器之間有許多實體，統稱為[代理](https://developer.mozilla.org/en-US/docs/Glossary/Proxy_server)，例如，它們執行不同的操作並充當網關或[緩存](https://developer.mozilla.org/en-US/docs/Glossary/Cache)。

![失敗](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview/client-server-chain.png)

實際上，在瀏覽器和處理請求的服務器之間有更多的計算機：有路由器、調製解調器等等。由於 Web 的分層設計，這些都隱藏在網絡和傳輸層中。HTTP 位於應用層之上。儘管對於診斷網絡問題很重要，但底層大多與 HTTP 的描述無關。

Web 系統演變進化史

Web 1.0： 以搜尋的概念發展，任何使用者可透過Web搜尋到所需資料，如同單向建構。

Web 2.0： 主軸以Social Web為主，藉由Web使用者與使用者之間可相互溝通、分享資訊，如同雙向建構。

Web 3.0： 強調互動之概念，強化搜尋的關聯性，以及Web參照其它使用者喜好，讓使用上更貼近生活。

Web 4.0： 著重於自動化，行動設備普及化，當連接網路時，Web即刻通知使用者，附近有關的食、衣、住、行育、樂，如同系統提醒使用者。



參考資料
[https://miahsuwork.medium.com/%E7%AC%AC%E5%85%AD%E9%80%B1-%E7%B6%B2%E8%B7%AF%E5%9F%BA%E7%A4%8E-http-request-response-7d7e0cb88ed8](https://miahsuwork.medium.com/%E7%AC%AC%E5%85%AD%E9%80%B1-%E7%B6%B2%E8%B7%AF%E5%9F%BA%E7%A4%8E-http-request-response-7d7e0cb88ed8)

[https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)

[https://ithelp.ithome.com.tw/articles/10186079](https://ithelp.ithome.com.tw/articles/10186079)