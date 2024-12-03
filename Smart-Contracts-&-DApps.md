Smart Contracts & DApps
===

# Smart Contracts

- 智能合約是運行在區塊鏈上的一段程式碼，程式碼的邏輯定義了合約的内容
- Solidity 是智能合約最常用的語言
- 範例 ![](https://i.imgur.com/AHIPWVV.png)
    - ETH 中凡是要接受外部轉帳的函數，都需標為 **payable**

## 一個合約如何調用另一個合約中的函數？
### 直接調用 
![](https://i.imgur.com/Qcfyarl.png)


### 使用 call()函數
![](https://i.imgur.com/huW3dRJ.png)
- 上面的這個例子相當於 *A(addr).foo(“call foo by func call”)*

### delegatecall()
- 區別在於是否切換上下文
    - *call()* 切換到被調用的智能合約中

## fallback() 函數
![](https://i.imgur.com/2WdZPlp.png)
- 匿名函數，沒有參數也沒有回傳值。
- 在何種情況下會被調用：
    - 被調用的函數不存在

## 錯誤處理
- 智能合約中不存在自定義的 try-catch 結構
- 一旦遇到異常，除特殊情況外，本次執行操作全部回滾（退回到開始執行交易前的狀態）
- 可以抛出錯誤的語句：
    - *assert(bool condition)*：如果條件不滿足就抛出錯誤。
    - *revert()*：終止運行並回滾狀態變動。（早期為 *throw()*）




## 智能合約是否支持 multithreading？
- Solidity 不支持 multithreading
    - ETH 是一個交易驅動的狀態機，必須是 **完全確定性** 的，即給定一個智能合約，面對同一組輸入，產生的輸出或轉移的下一個狀態必須是完全確定的；multithreading 可能會造成執行結果不確定
- 也不支持其他可能造成執行結果不確定的操作：
    - 產生隨機數

## 智能合約可以獲得的區塊資訊
![](https://i.imgur.com/7XsvYX3.png)

## 智能合約可以獲得的調用資訊
![](https://i.imgur.com/JSgvXls.png)
- Wei 是以太幣（Ether, ETH）的最小單位
- 1 Ether  等於 10^18 Wei。

# DApps

- 去中心化應用程式，是建置在區塊鏈技術上的應用程式，可創建更透明、安全的系統。
- DApp範例: 
    - Steemit (去中心化 Medium)![Dapp-steemit-1200x523](https://hackmd.io/_uploads/BJYRgx37yl.jpg)
    - Augur (去中心化對賭平台)![Dapp-augur-1536x703](https://hackmd.io/_uploads/Hk4G-ehQ1l.jpg)

- Dapp 的潛在問題
    - Dapp 只能保證數據不被竄改但不能保證輸入數據的正確性
    - 一般而言 Dapp 的註冊方式是匿名的，若需要進行用戶身分認證或綁定，需要借助外部身分認證協議。
    - Dapp 最常見的方式是以私鑰認定使用者，因此私鑰一但遺失，便會失去 Dapp 帳戶的所有權

