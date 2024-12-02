# Technical Challenges & Public Policy & Permissioned Systems

## Technical Challenges

### 區塊鏈技術面臨的挑戰
* **效能與可擴展性**：區塊鏈技術在處理大量交易時，速度較慢且效率較低。
* **隱私性**：區塊鏈上的交易資料是公開透明的，引發了關於個人隱私和監管機構監控的疑慮。
* **安全性**：雖然區塊鏈技術本身被認為是安全的，但仍然存在漏洞和攻擊的風險，特別是在側鏈和第二層解決方案等領域。

> 量子計算威脅迫近，公鑰加密系統將被攻破，急需全面升級！
> 基於橢圓曲線數位簽章算法 (ECDSA) 的區塊鏈系統
> https://hao.cnyes.com/post/85932?utm_source=cnyes&utm_medium=home&utm_campaign=postid

> zk-STARK 技術助以太坊實現量子防護，專家：量子危機恐誇大
> https://abmedia.io/zk-stark-ethereum-quantum-protection

### Vitalik Buterin 的「不可能三角」
* Vitalik Buterin認為，區塊鏈系統無法同時實現可擴展性、去中心化和安全性，只能選擇其中兩個。
* **解決方案**：
1. **側鏈、分片、第二層、支付通道**：這些方法旨在通過將部分交易處理轉移到主鏈之外，從而提高區塊鏈的效能和可擴展性。
2. **零知識證明**：這是一種密碼學技術，可以在不洩露交易細節的情況下驗證交易，從而增強隱私性。


## Public Policy

### 加密金融的公共政策挑戰
* **非法活動**：加密貨幣可能被用於洗錢、逃稅和恐怖主義融資等非法活動。
* **金融穩定**：加密貨幣市場的波動性和投機性可能會對金融體系的穩定構成風險。

### 公共政策框架
* 各國政府正在努力制定管理加密金融的公共政策框架。

> 中國 2021 年下達禁令全面封殺加密貨幣交易、挖礦活動，內蒙古、新疆、雲南、四川等「挖礦聖地」陸續出台排斥挖礦的政策，導致中國礦工大規模遷移。
> https://blockcast.it/2024/09/30/chinas-ex-finance-minister-urges-crypto-study-amid-us-policy-changes/

* 一些國家傾向於隔離加密金融，而另一些國家則傾向於監管或整合它。

> 洗錢防制法第六條將於 11 月 30 日實施：
> 未完成洗錢防制法登記的交易所及個人幣商，不得提供虛擬資產服務，若未依法登記並提供服務，將會有 2 年以下之刑事責任以及500萬以下併科罰金。
> https://www.blocktempo.com/taiwans-new-aml-law-effective-nov-30-exchanges-and-crypto-traders-must-register/

### 監管工具
* **稅務合規**：政府正在制定規則，要求對加密貨幣交易徵稅。

> 財政部將在3個月內提出相關交易所得課稅辦法
> https://www.rti.org.tw/news/view/id/2228251

* **證券法**：證券法規用於保護投資者，並可能適用於某些加密貨幣產品，例如首次代幣發行（ICO）。

> *Gary Gensler 堅持認為，除了比特幣和以太幣外，SOL、ADA、MATIC 等大多數數位資產都屬於證券
> https://www.blocktempo.com/gary-gensler-reiterates-that-many-cryptocurrencies-are-securities/

> *法院裁定交易所售XRP「未違反證券法」:
> SEC 指控瑞波自 2013 年以來，就開始透過未註冊「證券」（瑞波幣 XRP）募資，金額高達 13 億美元。
> https://www.blocktempo.com/court-fines-ripple-125-million/

### 公共政策制定過程
* 公共政策的制定是一個複雜的過程，涉及訊息傳遞、政治黨派立場。
* 政策制定者的個人觀點和價值觀也會影響政策的制定方向。

> 重返白宮的川普，曾表示上任第一天就會開除美國證券交易委員會（SEC）現任主席 Gary Gensler。SEC主席Gary Gensler宣布明年1/20離職
> https://www.blocktempo.com/sec-chairman-gary-gensler-announces-his-resignation-on-january-20-next-year/

## Permissioned Systems

### 許可式區塊鏈與無許可區塊鏈的比較
* **許可式區塊鏈**（也稱為**私有區塊鏈**）是由特定群體或組織控制的區塊鏈系統，例如 IBM Hyperledger 和 Corda。
* **無許可區塊鏈**，例如比特幣，是向所有人開放的區塊鏈系統。

### 許可式區塊鏈的技術特點
* **成員資格受限於授權節點**：只有獲得授權的參與者才能加入網路和驗證交易。

### 許可式區塊鏈的商業優勢
* **更好的可擴展性**：由於參與者數量受限，許可式區塊鏈可以處理比無許可區塊鏈更多的交易。
* **更好的隱私性**：交易資料僅限於授權節點，從而提供更高的隱私級別。
* **更高的安全性**：由於參與者是已知的和可信的，因此許可式區塊鏈的安全性通常更高。