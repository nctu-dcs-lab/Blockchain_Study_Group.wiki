# Hyperladger Frabric 

* [A Blockchain Platform for the Enterprise](https://hyperledger-fabric.readthedocs.io/en/release-2.5/) 

### Hyperledger Fabric 介紹

[![影片介紹](https://img.youtube.com/vi/js3Zjxbo8TM/0.jpg)](https://www.youtube.com/watch?v=js3Zjxbo8TM&t=87s)

基本上，一般公有區塊鏈存在以下特性

分佈式帳本
* 帳本中的資料式不可變的
* 匿名性
* 交易資料完全透明
* 群體共識
* 智慧合約
...

但企業等級的區塊鏈卻要去除匿名性、交易資料完全透明、群體共識。至於為什麼要去除這些特性，其實很好理解。

首先是為了群體共識等因素導致公鏈的交易速度太慢了(比特幣每秒7筆，乙太幣每秒約30筆)，這樣的速度想當然是無法滿足企業的需求，另外企業必須知道自己在跟`誰?`交易且交易的網路是被許可的，最後金融交易必須處理KYC(Know-Your-Customer)，反洗錢(AML-Anti-Money Laundering)等監管需求而因為這些問題所以產生了私有且是許可式區塊鏈的平台。也就是這次的主題Hyperledger Fabric。

Hyperledger Fabric 是一個開源（Linux基金會）的企業等級許可式分佈帳本平台，專門設計給企業使用的，以模組化架構為基礎，提供高度機密性、彈性、靈活性和可擴充性。 

以下是幾個核心概念

* 高度模組化與配置化
    根據企業各種不同的應用需求來訂訂製，其中相關的模組包括排序服務（Ordering Service）、 共識機制（Consensus Mechanism）、身份管理（Membership Service Provider, MSP）、通道（Channel）、多種資料庫管理（DBMS）等等。
* 開發靈活性
   使用普通的程式語言（Java, GO, Python, Node.js）
* 可插拔的共識協議(Pluggable consensus protocol)
   允許使用不同的共識協議，例如Raft共識，以便更高效地處理交易，適應不同的企業環境。這就像根據道路情況選擇最合適的交通工具，有些時候用腳踏車，有些時候開汽車。

### Chaincode vs Smart Contract
在普通的區塊鏈平台（如以太坊）中，智能合約是一段自動執行的程式碼，當某些條件被滿足時，合約便會觸發執行。而在Hyperledger Fabric中，智能合約被稱為鏈碼（Chaincode），它具有一些特殊的設計來適應企業的應用需求。




 
