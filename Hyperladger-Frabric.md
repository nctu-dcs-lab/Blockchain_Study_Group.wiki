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

## Chaincode vs Smart Contract
在普通的區塊鏈平台（如以太坊）中，智能合約是一段自動執行的程式碼，當某些條件被滿足時，合約便會觸發執行。而在Hyperledger Fabric中，智能合約被稱為鏈碼（Chaincode），它具有一些特殊的設計來適應企業的應用需求。

### Smart Contract: Order-Execute

驗證與執行交易，然後把它廣播到整體網路中，然後每個節點也執行同樣這個區塊內的交易(重複運算一次進行確認)，因此傳統的Smart Contract 必須滿足幾種特性
![image](https://github.com/user-attachments/assets/eed198c7-1474-4e7f-8939-1e8c82d4bc43)

1. **Determinism Function (Pure function)**
       智慧合約必須是決定性的(determinism): 否則，可能永遠無法達成交易共識。 為了解決非決定性問題，許多平台要求智慧合約以區塊鏈的特定開發語言（如 Solidity）編寫，以便去除非決定性作業。 

2. **序列化的執行（Sequential Execution）**
    由於每個節點都有賴於交易的「依序執行」來更新自身狀態，可擴展性也受到侷限，也難以使用平行處理等方式改善。

3. **執行機密性（Confidentiality of Execution）**
    由於交易必須被「所有」節點執行，中本區塊鏈所保存的所有狀態都必須是公開的，如此每個節點才能讀／寫這些狀態，這也就不利於交易機密性，因為任何節點都能知道任一智能合約的邏輯與其內部狀態。

### Chaincode: Execute-Order-Validate
Fabric的智慧合約則採用了execute-order-validate的方式。它通過將交易流程分為三個步驟來解決訂order-execute模型所產生的彈性、靈活性、可擴展性、效能和機密性的問題：

![image](https://github.com/user-attachments/assets/fcc3e6d5-9734-4a52-8625-bd84f3e347de)

* 執行一筆交易並且確認正確性，之後為這筆交易背書
* 通過（可插拔的）共識協議進行order transactions，以及在將交易寫入到帳本之前，根據特定應用程序的背書(application-specific endorsement policy)來驗證交易

在 Fabric 中，特定應用程序的背書是會指定哪些對等節點(peer node)或其中需多少個節點需要保證特定chaincode的正確執行。 因此，每個交易只需要由整體網路中的一部分節點為其交易進行背書。 這樣的方式會讓整體網路的交易效能和規模變大。 第一階段(execute)還消除了任何不確定性，因為可以在Order之前過濾掉不一致的結果。




 
