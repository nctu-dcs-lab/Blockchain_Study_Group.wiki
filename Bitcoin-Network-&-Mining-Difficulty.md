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
## Mining 複習

* 為什麼要有挖礦獎勵？

* Proof of work

* Block 產生時間

* 問題？ 如果有人利用這10分鐘去購買超大量的資源來去取的最長鏈的主導權？

* Difficulty

目標：增加算力？增加人力？需要讓挖礦時間維持在約10分鐘產出一個Block

每 2016 個 block 會調整一次挖礦難度

為何是 2016 個 block 60（分鐘/小時） * 0.1（個/分鐘） * 24(小時/天) * 14(天) = 2016(個)

如果兩週間產生的block數量大於 2016 個 -> 平均產生block實踐少於10分鐘 -> 調高挖礦難度
反之，如果兩週間產生的block數量下於 2016 個 -> 平均產生block時間大於10分鐘 -> 降低挖礦難度

* 問題？ 傾向中心化
當礦工增加或算力增加，挖礦難度相段提升，代表要消耗更多
提高難度代表

# Resources
* [Mining Difficulty - Simply Explained](https://www.youtube.com/watch?v=o1gOyhU6XEw)


