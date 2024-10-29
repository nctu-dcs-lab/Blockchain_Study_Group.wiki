# Bitcoin Network & Mining Difficulty

# Bitcoin Network

### Bitcoin Network Portocol
 * application layer: Bitcoin Blockchain
  
所有的節點都是平等的，加入前都需要找一個種子節點 seed node，來去告訴你網路中的其他節點。節點間是透過TCP連線（方便穿過防火牆）
* network layer: P2P Overlay Network

### 比特幣網路原則
simple, robust but not effective
透過 flooding 傳播，且節點跟地域拓樸無關，假設一個節點在美國他的下一個節點可能在台灣或俄羅斯，

比特幣中每個節點要維護一個等待上鏈交易的集合
第一次聽到某個交易後把它加入到等待交易的集合，並且傳給你的鄰居節點

### Race Condition
假設今天兩筆操作 $$T_1$$ =A->B & $$T_2$$ = A->C，因為網路上傳遞的延遲性，有些人會收到 T_1 有些人會收到 T_2，如果今天收到新廣播的區塊 T_1 已經被加入到區塊鏈上了，T_2 會被刪除掉，

### Best Effort

當一個節點發佈可能會產生一些問題
* 網路延遲導致收到的順序不一樣
* 不誠實問題，發佈惡意區塊或接收惡意區塊
這是去中心化和不穩定性，這使得每個交易的處理結果無法保證，而只能依賴於參與者的"最佳努力"來達成目標。
---

# Mining Difficulty 挖礦難度

## Mining

挖礦指的是Miner透過暴力嘗試 Nonce 數值來使Block Header在Hash過後來讓小於等於某個target（如下面所標註），即可拿到挖礦獎勵（Bitcoin）.

Hash(block header + nonce) <= Target Hash

其中挖礦獎勵每一段時間會進行調整，最終會讓Bitcoin 數量維持一個固定的數值保障他的稀缺性。


### Difficulty 挖礦難度

挖礦難度跟 Target Hash 是成反比的，當 difficulty_1_target 為難度ㄧ的 target hash 

difficulty = difficulty_1_target / target

其實蠻好理解的你的 Target Hash 越大，搜尋範圍越大，越容易命中 Nonce 數值，因此Target Hash=1會是最難的挖礦難度

### Block 產生時間 

* 區塊鏈訂為每10分鐘產生一個區塊，那為什麼不每五分鐘、每一分鐘甚至每秒鐘去產生區塊。

因現實中網路的延遲性，容易造成區塊分叉（e.g A/B分別在同時發佈了一個區塊），在現行機制下會透過 Proof of work （最長鏈共識）來決定目前的唯一鏈是誰，於是現行機制下就會有51%攻擊的說法（在礦工皆為誠實礦工的前提下必須掌握全網51%的算力才能主導鏈的走向），但假設今天每秒中產生一個區塊，因爲出塊速度過快，導致出現過多分差，意即算力被分散了，導致鏈很容易被不同分岔帶著走，因此51%攻擊可能就會下降到 20% 10%，因此出塊時間並不是越快越好。

### Difficulty 調整

當今天因爲算力增加（硬體加速or礦工增加），還能讓 block 維持在約10分鐘產出一個Block
目標：增加算力？增加人力？需要讓挖礦時間維持在約10分鐘產出一個Block

target = target * (actual_time / expected_time)

因爲每兩個星期調整一次（共識規定）因此預期產生 2016 個區塊也就是
60（分鐘/小時） * 0.1（個/分鐘） * 24(小時/天) * 14(天) = 2016(個)

* 如果兩週間產生的block數量大於 2016 個 -> 平均產生block實踐少於10分鐘 -> 調高挖礦難度
* 反之，如果兩週間產生的block數量下於 2016 個 -> 平均產生block時間大於10分鐘 -> 降低挖礦難度

### 問題討論？ 傾向中心化
當礦工增加或算力增加，挖礦難度相段提升，代表要消耗更多
提高難度代表拉高挖礦門檻（增加挖礦成本）那到時候是不是挖礦資源都掌握在能負擔挖礦成本的礦工手上。

# Resources
* [Mining Difficulty - Simply Explained](https://www.youtube.com/watch?v=o1gOyhU6XEw)


