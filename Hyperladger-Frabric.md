# Hyperladger Frabric 

## Hyperledger Fabric 介紹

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

* **高度模組化與配置化**

    根據企業各種不同的應用需求來訂訂製，其中相關的模組包括排序服務（Ordering Service）、 共識機制（Consensus Mechanism）、身份管理（Membership Service Provider, MSP）、通道（Channel）、多種資料庫管理（DBMS）等等。
* **開發靈活性**
   
    使用普通的程式語言（Java, GO, Node.js）

* **可插拔的共識協議(Pluggable consensus protocol)**
   
    允許使用不同的共識協議，例如Raft共識，以便更高效地處理交易，適應不同的企業環境。這就像根據道路情況選擇最合適的交通工具，有些時候用腳踏車，有些時候開汽車。

## Chaincode vs Smart Contract
在普通的區塊鏈平台（如以太坊）中，智能合約是一段自動執行的程式碼，當某些條件被滿足時，合約便會觸發執行。而在Hyperledger Fabric中，智能合約被稱為鏈碼（Chaincode），它具有一些特殊的設計來適應企業的應用需求。

### Smart Contract: Order-Execute

![image](https://github.com/user-attachments/assets/eed198c7-1474-4e7f-8939-1e8c82d4bc43)

驗證與執行交易，然後把它廣播到整體網路中，然後每個節點也執行同樣這個區塊內的交易(重複運算一次進行確認)，因此傳統的Smart Contract必須滿足幾種特性。

1. **Determinism Function (Pure function)**
       智慧合約必須是決定性的(determinism): 否則，可能永遠無法達成交易共識。 為了解決非決定性問題，許多平台要求智慧合約以區塊鏈的特定開發語言（如 Solidity）編寫，以便去除非決定性作業。 

2. **序列化的執行（Sequential Execution）**
    由於每個節點都有賴於交易的「依序執行」來更新自身狀態，可擴展性也受到侷限，也難以使用平行處理等方式改善。

3. **執行機密性（Confidentiality of Execution）**
    由於交易必須被「所有」節點執行，中本區塊鏈所保存的所有狀態都必須是公開的，如此每個節點才能讀／寫這些狀態，這也就不利於交易機密性，因為任何節點都能知道任一智能合約的邏輯與其內部狀態。

### Chaincode: Execute-Order-Validate

![image](https://github.com/user-attachments/assets/fcc3e6d5-9734-4a52-8625-bd84f3e347de)

Fabric的智慧合約則採用了execute-order-validate的方式。它通過將交易流程分為三個步驟來解決訂order-execute模型所產生的彈性、靈活性、可擴展性、效能和機密性的問題：


* 執行一筆交易並且確認正確性，之後為這筆交易背書
* 通過（可插拔的）共識協議進行order transactions，以及在將交易寫入到帳本之前，根據特定應用程序的背書(application-specific endorsement policy)來驗證交易

在 Fabric 中，特定應用程序的背書是會指定哪些對等節點(peer node)或其中需多少個節點需要保證特定chaincode的正確執行。 因此，每個交易只需要由整體網路中的一部分節點為其交易進行背書。 這樣的方式會讓整體網路的交易效能和規模變大。 第一階段(execute)還消除了任何不確定性，因為可以在Order之前過濾掉不一致的結果。

# Fabric 主要概念
![fabric概觀](https://github.com/user-attachments/assets/487c0c4c-0dce-4db8-82fe-ddfbcb50570f)

![fabric簡易流程](https://github.com/user-attachments/assets/60e975ca-53f0-4a5d-9db6-a9d8fa96cbd4)

Fabric 由客戶端（Client）、對等節點（Peer）與排序服務（Ordering Service）這三種主要角色構成，它們會組成一個「通道」（Channel）並共同維護一份帳本，只有該通道的組成節點可以讀取該帳本的資料。

值得一提的是，Fabric 節點之間可以根據不同的協作場景同時建構不同通道，且每個通道都是一個獨立的區塊鏈網路，具有各自的帳本（Multi-Channel 多通道）。


### Client 
最頂層的 application， user 和 Fabric 互動的介面，並透過Fabric 提供的 SDK 進行開發

### Peer 對等節點
Peer 是構成Fabric最主要的角色，它負責交易的執行與驗證，宜區塊鏈資料與本地的帳本狀態的維護，是具有狀態的。

![image](https://github.com/user-attachments/assets/53140726-20cf-43c0-b157-ec6b3b324413)

! 由於採取 execute-order-validate ，不同節點有不同的任務，其中負責執行的節點叫做Endorse Node，負責驗證的叫做 Committing Node

每項工作都會有對應的module 負責
* **Endorser （背書模組）**
    實現交易的「執行」，其內部實做了 Docker 容器（Container），能支援用不同通用語言開發的智能合約（Chaincode），合約與背書政策須事先由客戶端部署。

* **Committer (提交模組)**
    現交易的「驗證」與節點狀態的更新，並含有一些底層的設定檔與系統智能合約（System Chaincode）。

### 排序服務（Ordering Service）
專門負責交易的「排序」與區塊的生產，為通道提供交易順序的共識。且排序服務是無狀態的。


## Fabric 運作流程

![image](https://github.com/user-attachments/assets/c677394f-c9b4-434a-850f-46e9beec026e)

### 1. Execute

1. 客戶端發出交易提案（Transaction Proposal）
    交易提案內容包括 ChaincodeID 、呼叫參數等等。智能合約（Chaincode）在部署時需附上相應的背書政策（Endorsing Policy），其內會載明這份合約需由哪些節點背書，以及背書形成共識的條件，例如：5 個背書節點當中至少 3 個具有相同執行結果。

2. 書節點開始「執行」交易並模擬（Simulate）結果
    智能合約已事先安裝／部署於節點，會在 Docker 容器中執行。節點的狀態以帶有版本的（Versioned）鍵值對（Key-value Pair）表示。每一次執行前所需讀取的狀態鍵值對稱為 「讀集合」（Readset）；執行後的產生變化的新狀態鍵值對稱為 「寫集合」（Writeset），同樣地，它們也都具有版號。

3. 製成 「背書」（Endorsement）
   背書節點將交易執行的結果製成 「背書」（Endorsement）並回傳給客戶端，其內容包含讀集合、寫集合、一些後設資料如 TransactionID 、 EndorserID 、背書節點簽章等等。

4. 客戶端收集來自不同背書節點的「背書」
    客戶端收集來自不同背書節點的「背書」，直到滿足背書政策指定的共識，也就是說：需有一定數量的背書節點具有相同執行結果 — — 也就是相同的讀集合與寫集合。

### 2. Order

1. 交易產生
    若滿足背書政策，客戶端則接著將執行結果製成交易（Transaction）後送給排序節點；否則便捨棄這次交易。交易內包含資料酬載（Payload）、後設資料、以及來自各背書節點的背書

2. 排序交易
    排序節點會對在一段時間內收到的所有交易進行「排序」並生產區塊以形成共識。

3. 發佈交易
    排序節點將帶有所有交易的區塊發送給所有的提交節點。在這裡，作為中心協調者的排序服務具有比流言散佈協定（Gossip Protocol）來得更有效率的訊息傳播模式，通訊複雜度從 O(n²) 降階成 O(n)，儘管排序服務的頻寬也將會是瓶頸，但排序服務可以再進一步採取其他措施減輕通訊負擔（Overhead），例如使用更大的叢集。

### 3. Validate
提交節點進行簡單的驗證

1. Endorsement Policy Evaluation
    背書政策的評估（Endorsment Policy Evaluation），檢查交易附上的背書是否確實滿足背書政策

2. Read/Write Conflict Check
    檢查 Read / Write Set 的版本是否一致

如果以上都沒問題，就可以根據寫集合對帳本進行更新。

## Fabric 架構帶來的解耦性 (decoupled)

![image](https://github.com/user-attachments/assets/66b90646-6063-448c-9a69-9301372577c1)

execute-order-validate 最初的目標是要解決區塊鏈的效能問題，但這架構也帶來了額外的特性，這裡特別提及的是共識的解耦性。

Fabric 具有兩個層次的共識：基於背書政策的應用層共識，以及基於排序服務的協定層共識，這意味著應用層與協定層的共識是解耦的（Decoupled）。

* **應用層的共識**
   對開發者來說，他們可以為每個運作於 Fabric 的智能合約都指定不同的背書政策，例如：需要高度信任的應用就把共識門檻調高；反之，就把共識門檻調低，在設計上具有更多彈性。除此之外，應用層共識也使 Fabric 得以實現非確定性的交易（Non-deterministic Transaction），因為這個共識僅需於少數的背書節點之間形成即可，不需下沉到協定層。

* **協定層的共識**
    對系統維運者來說，他們可以依照實際需求去抽換排序服務的共識協定。例如，在跨組織協作中，可以選擇具有拜占庭容錯（Byzantine Fault Tolerance, BFT）的共識算法，例如 PBFT；在同組織的協作中，則可以選擇僅具故障容錯（Crash Fault Tolerance, CFT）的共識算法，例如 Raft 。

## 總結
Fabric 嘗試用不同的思路來改進中本區塊鏈，透過全新的共識模型，除了更加高效，還具備了更好的可擴展性、模組化的共識、可用通用程式語言開發智能合約、以及便於整合的身份管理體系。

當然這一切的基礎是建構在可信賴的「許可制」之下，並且仰賴企業之間鏈下的信任關係，所以一旦用於非企業協作場景，它的信任假設就會受到動搖，Fabric 安全性將不比中本區塊鏈。

## 補充 - 多通道（Multi-Channel）

每個通道（Channel）是一條獨立的區塊鏈，擁有自己的賬本和交易記錄。通道內的成員節點共享同一套賬本，並且只能訪問該通道內的數據。
通道的核心概念

![image](https://github.com/user-attachments/assets/19975eb5-019b-4141-983f-a336ee248e08)

圖中（P1、P2）、（P1、P2、PN）、（P2、P3）組成了三個相互獨立的鏈，Peer 節點只需維護自己加入的鏈的賬本信息，不會感知到其他鏈的存在。這種模式與現實業務場景有諸多相似之處，不同業務有不同的參與方，不參與該業務，也不應該看到業務相關的任何信息。

一個通道相當於一個獨立的網絡分支，每個通道擁有：
* 自己的成員（組織和節點）。
* 自己的智慧合約（Chaincode）。
* 自己的賬本（Ledger）。

### Multi-Channel 的功能
1. 數據隔離
    通過通道，Fabric 可以支持多組織網絡中不同業務之間的數據隔離。每個通道的交易只對該通道內的成員可見。

2. 提升安全性與隱私
    不同組織只需參與與自身相關的通道，無需訪問與其無關的業務數據。

3. 支持多業務場景
    不同通道可以運行不同的智慧合約，滿足多樣化的業務需求。

## 補充 - Ledger 結構
![image](https://github.com/user-attachments/assets/b9aa3044-c822-4507-8bf2-17db992d5e4a)

賬本是一系列有序的、不可篡改的狀態轉移記錄日誌。狀態轉移是鏈碼（Chaincode）執行交易（Transaction）的結果，每個交易都是通過增刪改操作提交一系列鍵值對到賬本。一系列有序的交易被打包成塊，這樣就將賬本串聯成了區塊鏈。同時，一個狀態數據庫維護賬本當前的狀態，因此也被叫做世界狀態。

就邏輯上來說，狀態數據庫僅僅是有序交易日誌的快照，因此在任何時候都可以根據交易日誌重新生成。狀態數據庫會在 Peer 節點啟動的時候自動恢復或重構，未完備前，該節點不會接受新的交易。

### 數據庫選項
* LevelDB（默認）：
 嵌入式鍵值數據庫，適合存儲任意二進制數據。 高效且輕量，但僅支持基本的鍵值查詢。

* CouchDB：
 第三方 JSON 文件數據庫，除支持基本的鍵值存儲外，還支持JSON 富文本查詢。
適合鏈碼中使用 JSON 作為鍵值存儲格式的應用場景，能夠執行複雜的結構化查詢。

### 歷史狀態數據庫
   查詢某個 key 的歷史修改記錄 (並不存儲key 具體的值)


## 參考文章

[A Blockchain Platform for the Enterprise](https://hyperledger-fabric.readthedocs.io/en/release-2.5/) 

[Hyperledger Fabric 獨特架構背後的「設計哲學」](https://blockcast.it/2020/07/09/bsos-deep-dive-on-hyperledger-fabric/)

[區塊鏈 Blockchain – Hyperledger Fabric](https://arc.net/l/quote/mszvreox)

[Hyperledger Fabric: A Distributed Operating System for Permissioned Blockchains](https://arxiv.org/pdf/1801.10228)

