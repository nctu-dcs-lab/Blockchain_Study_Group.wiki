# Bitcoin Network & Mining Difficulty

# Bitcoin Network
 * application layer: Bitcoin Blockchain
  
所有的節點都是平等的，加入前都需要找一個種子節點（TCP連線）
* network layer: P2P Overlay Network

### 比特幣網路原則
simple, robust but not effective
透過 flooding 傳播，假如一個節點在美國他的下一個節點可能在台灣

比特幣中美個節點要維護一個等待上鏈交易的集合
第一次聽到某個交易後把它加入到等待交易的集合，並且傳給你的鄰居節點
### Race Condition
假設今天兩筆操作 $$T_1$$ =A->B & $$T_2$$ = A->C，因為網路上傳遞的延遲性，有些人會收到 T_1 有些人會收到 T_2，如果今天收到新廣播的區塊 T_1 已經被加入到區塊鏈上了，T_1 會被刪除掉，

### Best Effort

---

# Mining Difficulty
## Mining Review

2016 

# Resources
* [Mining Difficulty - Simply Explained](https://www.youtube.com/watch?v=o1gOyhU6XEw)


