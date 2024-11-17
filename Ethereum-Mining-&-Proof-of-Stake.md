# Ethereum Mining & Proof of Stake

## Etherum Mining

### Blockchain is secured by mining
對於Proof of Work的機制，透過礦工進行運算來達成區塊鏈的共識和安全性，確保交易的合法性並防範惡意攻擊，越多人參與，Blockchain越安全。

### 比特幣挖礦難題 (Bitcoin Puzzle)
1. **中本聰的最初設計理念**：中本聰在設計比特幣時希望能達到one cpu, one vote，理想狀況下，每個人都可以參與挖礦，並且平等獲得挖礦的機會。
2. **現實情況**：隨著比特幣的發展，專用的 ASIC 礦機（專為挖礦設計的硬體）逐漸成為挖礦的主流設備，因為它們能以更高效能、更低功耗完成運算。這導致普通用戶很難以 CPU 或 GPU 與 ASIC 礦機競爭。
3. **解決辦法**：為了達到 ASIC Resistance，開始設計memory hard mining puzzle。這類算法需要大量的記憶體來執行運算，使得專用硬體的優勢不再明顯，從而提高普通礦工的競爭力。

### Litecoin
1. **Scrypt 演算法**：Litecoin 採用了 Scrypt 演算法，試圖對抗 ASIC 礦機，從而促進挖礦的公平性。
2. **具體作法**：Scrypt 使用一個需要大量記憶體的陣列作為運算的核心部分。在計算hash時，Scrypt 演算法多次引用該陣列，並進行前後相依的運算。這些運算高度依賴記憶體的存取，如果礦工不保存該陣列，就必須重新計算中間值，從而顯著增加計算成本。
![litecoin puzzle](https://hackmd.io/_uploads/rJY9PHPf1e.jpg)

4. **缺陷**：雖然該設計對礦工來說是 memory hard，但對於節點驗證者來說也同樣耗費大量記憶體，難以有效驗證。理想情況下，挖礦難題應該遵循「difficult to solve, but easy to verify.」的特性。
5. **結果**：為了減少節點驗證的負擔，陣列大小被設置為 128k，限制了記憶體需求。然而，這並不足以完全抵禦 ASIC 礦機的影響，導致最終未能實現完全的 ASIC 抵抗性。

### Ethereum

#### 基本概念

1. **Ethash 演算法**：Ethereum 設計了 Ethash 演算法，比起 Scrypt 更進一步實現了 ASIC 抵抗性，旨在提高普通礦工的參與度並降低專用硬體的優勢。
2. **具體作法**：Ethash 使用兩個大型陣列：
   - **Cache**：大小約為 16 MB，作為計算的中間儲存空間。
   - **Dataset (DAG)**：大小約為 1 GB，用於完整的挖礦運算，且每 30,000 個區塊（約 5 天）會更新一次。每次更新時，DAG 的大小會增長約 1/128，逐步增加挖礦難度。
   
   **挖礦過程的步驟**：
   1. 生成 Cache，作為輔助的中間數據結構。
   2. 使用 Cache 生成大型的 Dataset (DAG)，這個過程需大量記憶體並依賴持續的數據存取。
   3. 礦工使用 DAG 進行多輪的哈希運算，並嘗試找到有效的解答。

    **圖解**：
    ![ETH puzzle](https://hackmd.io/_uploads/SkfNYrvMye.jpg)


3. **結果**：這種設計使得挖礦對記憶體需求非常高，大大增加了專用硬體（如 ASIC）的生產難度和成本，從而提高 ASIC 抵抗性。然而，隨著 DAG 的持續增長，也對礦工的硬體要求越來越高。

#### 詳細程式碼

1. 產生cache
```python=
def mkcache(cache_size, seed):
    o = [hash(seed)]
    for i in range(1, cache_size):
        o.append(hash(o[-1]))
    return o
```

2. 產生DAG
```python=
def calc_dataset_item(cache, i):
    cache_size = cache.size
    mix = hash(cache[i % cache_size] ^ i)
    for j in range(256):
        cache_index = get_int_from_item(mix)
        mix = make_item(mix, cache[cache_index % cache_size])
    return hash(mix)

def calc_dataset(full_size, cache):
    return [calc_dataset_item(cache, i) for i in range(full_size)]
```

3. 求解&驗證
```python=
def hashimoto_full(header, nonce, full_size, dataset):
    mix = hash(header, nonce)
    for i in range(64):
        dataset_index = get_int_from_item(mix) % full_size 
        mix = make_item(mix, dataset[dataset_index])
        mix = make_item(mix, dataset[dataset_index + 1])
    return hash(mix)

def hashimoto_light(header, nonce, full_size, cache):
    mix = hash(header, nonce)
    for i in range(64):
        dataset_index = get_int_from_item(mix) % full_size 
        mix = make_item(mix, calc_dataset_item(cache, dataset_index))
        mix = make_item(mix, calc_dataset_item(cache, dataset_index + 1))
    return hash(mix)
```

4. 挖礦
```python=
def mine(full_size, dataset, header, target):
    nonce = random.randint(0, 2**64)
    while hashimoto_full(header, nonce, full_size, dataset) > target:
        nonce = (nonce + 1) % 2**64
    return nonce
```

#### 討論：ASIC resistance 真的比較安全嗎
1. **ASIC 獨佔的情況**：如果挖礦完全依賴 ASIC 礦機，攻擊者需要投入大量資金購買專用硬體來發動攻擊。這種情況下，攻擊成本極高，而且攻擊完成後，這些 ASIC 礦機無法用於其他用途，導致投資風險增大。由於高昂的硬體和維護成本，攻擊的經濟誘因降低。
2. **通用計算機參與的情況**：如果挖礦主要由通用計算機（如 CPU 和 GPU）完成，攻擊者可以更靈活地使用現有的硬體資源，甚至可能利用現有的雲計算服務來發動攻擊。這使得攻擊門檻相對較低，硬體資源可在攻擊後轉用於其他計算任務，降低了攻擊的長期成本和風險。由於更多人擁有通用硬體，攻擊的可行性可能增加。

## Proof of Stake

### Proof of Work 的缺點
Proof of Work (POW) 共識機制存在以下問題：
- **高能耗**：POW 挖礦消耗大量電力，對環境非常不友善。例如，比特幣挖礦耗費約佔全球用電量的 0.31%，而 Ethereum 在轉型至 Proof of Stake (POS) 前，其挖礦耗電量約佔全球用電的 0.009%。
- **環境影響**：隨著挖礦需求增加，導致更多化石燃料被使用，加劇全球氣候變化問題。

### Proof of Stake 的基本思想

Proof of Stake (POS) 引入了一種新的共識機制，旨在降低能耗並提高網路效率：
- **POW 的問題**：在 Proof of Work 中，挖礦依靠算力競爭，這需要大量資金投入於高效能硬體和能源，最終導致財力雄厚的人更容易獲勝，並加劇環境壓力。
- **POS 的設計理念**：POS 認為，既然挖礦最終還是取決於資本多寡，便可直接用持幣量來決定出塊機會，省去繁重的算力運算。持幣量越多的用戶，擁有更大的機率被選中打包區塊並獲得獎勵，從而大幅減少能源消耗並提升網絡的運作效率。
- **優點**：
  1. **節能**：不需要大量電力進行算力競爭，有助於減少溫室氣體排放，實現更環保的區塊鏈運作。
  2. **出塊閉環**：出塊過程形成一個完整的閉環系統，降低外部因素對網絡安全的影響，提高系統的可持續性和穩定性，要發動攻擊前必須先購買相應的幣種。
- **問題**：
  1. Nothing at stake：在 POS 中，參與者可能會在多條分叉鏈上同時進行下注，因為這樣做幾乎沒有成本或風險。這可能導致區塊鏈分叉增加，降低網路的一致性和安全性。

### 早期的 Ethereum：Casper the Friendly Finality Gadget (Casper FFG)

**概念**：Casper the Friendly Finality Gadget (Casper FFG) 是 Ethereum 早期提出的一種混合共識機制，作為從 Proof of Work (POW) 過渡到 Proof of Stake (POS) 的中間階段。Casper FFG 保留了礦工的角色，並引入驗證者以提高網絡的最終性和安全性。

**機制詳解**：
1. **礦工角色**：礦工依舊負責出塊，與傳統 POW 機制相同。新區塊由礦工生成，並推進區塊鏈的長度和有效性。
2. **驗證者的引入**：在 Casper FFG 中，驗證者是一個新的參與角色。驗證者需要將自己的以太幣（ETH）作為保證金進行抵押，以便參與共識過程並確保他們的行為符合網絡規則。
3. **投票機制**：
   - 當生成 50 個區塊後，系統會啟動兩輪投票，以確認區塊的最終性。
   - 每一輪投票要求至少 2/3 的驗證者投票支持該區塊，以便確保區塊不可逆轉並被正式記錄在區塊鏈上。
   - 驗證者會向系統提交兩個投票點：**起始點 (source checkpoint)** 和 **目標點 (target checkpoint)**，並為這個範圍的區塊進行投票。

4. **獎勵機制**：參與並支持正確分叉的驗證者將獲得一定數量的 ETH 作為獎勵，激勵他們積極參與網絡的最終性確保工作。這種設計旨在保持系統的高效運行並鼓勵誠實行為。
5. **懲罰機制**：
   - **雙邊下注 (Double Voting)**：驗證者若在多條分叉鏈上同時下注，將被認定為惡意行為。這樣的行為會導致抵押的 ETH 被沒收，作為對不誠實行為的懲罰。
   - **不投票**：如果驗證者選擇不參與投票或行為過於消極，則也會受到懲罰，具體表現為扣除部分抵押的 ETH。這樣設計可以促使驗證者積極參與共識，確保網絡的安全性和最終性。

**總結**：Casper FFG 的設計旨在逐步引入 POS 機制，讓網絡在過渡期間保持穩定性，同時通過獎勵和懲罰機制來維護網絡的安全和一致性，並準備完全過渡到基於 POS 的以太坊 2.0。

### 目前的 Ethereum：完全的 Proof of Stake (POS)

以太坊在 2022 年進行了「The Merge」升級，成功將其共識機制從 Proof of Work (POW) 完全過渡為 Proof of Stake (POS)，實現了更加環保和高效的區塊鏈運作。這一變化標誌著以太坊從能量消耗極高的 POW 模式，轉向了基於資本投入（持幣量）的 POS 機制。

#### 完全 POS 機制的運作方式：

1. **去除算力競爭，改用資本競爭**：
   - 在 POW 中，礦工通過計算能力來競爭打包區塊。而在 POS 中，競爭焦點轉向誰持有更多的 ETH。
   - 每個參與者必須質押一定數量的以太幣（ETH）來成為「驗證者」，驗證者的工作是提議區塊和驗證區塊的有效性。
   - 擁有更多 ETH 的驗證者更有可能被選中來驗證區塊並獲得區塊獎勳。

2. **驗證者的角色**：
   - **質押**：為了參與區塊鏈的共識過程，驗證者需要質押最少 32 ETH。
   - **區塊提議與驗證**：驗證者需要提議新區塊並對其他驗證者的區塊進行投票。當新區塊達到一定數量的支持後，該區塊便被確定並添加到區塊鏈中。
   - **獎勳與懲罰**：驗證者會根據他們是否正確地參與區塊驗證、是否誠實地行事來獲得獎勳或遭受懲罰。正確行為會得到 ETH 獎勳，而不誠實行為則可能會導致部分質押的 ETH 被沒收。

3. **區塊的產生過程**：
   - **提議者選舉**：每個區塊的提議者由隨機選擇的方式選出，這是基於該驗證者質押的 ETH 數量（即越多的質押量，越高的機會被選中）。
   - **驗證者的投票**：其他驗證者對提議的區塊進行投票。若有超過 2/3 的驗證者支持該區塊，該區塊便被確定並添加到鏈上。
   - **最終性（Finality）**：以太坊 POS 中使用了 **Casper FFG** 來保證區塊最終性。一旦區塊達到最終性，就無法被改動或替換，進一步加強了網絡的安全性和穩定性。

4. **檢查與懲罰機制**：
   - **不誠實行為的懲罰**：如果驗證者進行雙邊下注（即同時對不同的區塊進行投票）、不投票、或提供不正確的信息，將會面臨懲罰。這些懲罰包括質押的 ETH 被沒收或降低質押的數量，這稱為「惡意行為懲罰」。
   - **長時間不參與的處罰**：若驗證者長期未能參與區塊驗證過程，則其質押的 ETH 會被部分扣除，以此來激勵驗證者保持積極參與。

5. **ETH 2.0 和「The Merge」**：
   - **過渡**：在進行「The Merge」之前，以太坊仍然依賴於 POW 和 POS 混合模式進行共識，但「The Merge」讓以太坊完全過渡到 POS，實現了能源效率的顯著提升。
   - **ETH 2.0**：ETH 2.0 是以太坊的一個升級版本，目的是提高網絡擴展性、提高交易吞吐量、降低能耗並強化安全性。它由多個階段組成，其中「The Merge」是最重要的一步。
   - **共享安全性**：ETH 2.0 使用分片技術來提高區塊鏈的吞吐量，並通過每個分片的 POS 機制來提供共享的安全性。這意味著不同的區塊鏈將能共享安全保障，並促進更多的協同和擴展。

6. **優點**：
   - **節能**：POS 機制顯著減少了能源消耗，相比 POW，POS 運行不需要大量的計算資源來競爭出塊，對環境更加友好。
   - **提高效率與可擴展性**：POS 有助於提高網絡交易吞吐量，並支持 Ethereum 2.0 的分片技術，進一步提升可擴展性。
   - **增強的安全性**：POS 機制使得攻擊者需要持有大量 ETH，並且對網絡進行攻擊的成本非常高，這樣增強了整體安全性。
   - **去中心化**：POS 降低了硬體要求，使更多的個人能參與其中，從而增加了網絡的去中心化程度。

7. **挑戰與問題**：
   - **集中化風險**：雖然 POS 有助於去除算力集中化的問題，但仍有可能出現由大戶或大型機構主導的情況，這會對去中心化造成威脅。
   - **Nothing at Stake 問題**：儘管 POS 減少了能耗，仍有可能存在「Nothing at Stake」的問題，即驗證者可以在多條鏈上下注而不受懲罰。這種情況可能會導致區塊鏈分叉。
   - **長期的可持續性**：隨著以太坊 2.0 的進一步推進，如何平衡網路的擴展性、安全性和去中心化將是未來的挑戰。

**總結**：
Ethereum 完全的 Proof of Stake 機制代表了一個環保、可持續的區塊鏈設計，解決了 POW 的能源消耗問題，並提供了一種更高效的方式來保證區塊鏈的安全性、最終性和可擴展性。隨著以太坊 2.0 的完善和分片技術的實施，這一機制將進一步推動區塊鏈技術的創新和發展。

參考：https://youtu.be/x83EVUZ_EWo?si=_AG1J4i0DEnL0otX

---
參考影片1：https://youtu.be/fNc9LIWs6X8?si=AumMGdQ68nm0XgPn

參考影片2：https://youtu.be/ytHBMTmtBsc?si=Tx5EXbs3SuHxlJgZ
