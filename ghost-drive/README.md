# 別回頭，往前開（第一階段 MVP）

瀏覽器恐怖開車小遊戲。前方只看得到約兩秒的霧，副駕小安看地圖報彎，你負責打方向盤和煞車，開約 80～90 秒到天亮。

**彎道失誤**：彎道外側沒有護欄，先壓到草地（還能拉回來），再出去就卡進草叢、熄火、被追到。直路擦撞護欄不會立刻結束，但鬼會拉近，三次車毀。

整個遊戲只有一個 `index.html`，Three.js 走 CDN（需要連網），沒有外部圖片。引擎、風聲、心跳是即時合成，鬼的叫聲等是真實錄音（見最後）。車內、路面、樹、鬼臉的材質都是開啟時用程式即時算出來的，後視鏡是真的往後拍的畫面。手機跑不動時會自動降低解析度。

## 在本機測試

- **電腦**：直接雙擊 `index.html`。
- **手機**（跟電腦同一個 Wi-Fi）：在這個資料夾執行 `python3 -m http.server 8000`，手機開 `http://電腦的區網IP:8000`。

## 操作

| | 轉向 | 煞車 | 其他 |
|---|---|---|---|
| 手機 | 按住畫面左半／右半，放開回正 | 按住下方中央 | 右上角靜音 |
| 電腦 | ← → 或 A／D | 空白鍵 | M 靜音、R 或 Enter 重開 |

## 畫面效果開關

按右上角「畫面」（電腦按 F）會定格並打開面板。開關會記住。鍵盤 1～6 在開車時也能直接切。

| 鍵 | 效果 | 做法 |
|---|---|---|
| 1 | 車燈光柱 | 沿視線累加兩顆車燈照到的霧，霧越濃越亮，樹影會切進光柱 |
| 2 | 雨絲水花 | 雨、雪和路面水花粒子，車速越快越密（擋風玻璃的水滴不受影響） |
| 3 | 路面起伏 | 噪聲產生的高低起伏和不平的路肩，只影響畫面，不影響手感 |
| 4 | 柔邊陰影 | 車燈把樹、草、護欄的影子拉長 |
| 5 | 高速拖影 | 越快、越近的景物拖得越長 |
| 6 | 冷藍調色 | 暗部冷藍、車燈暖黃 |
| 0 | 天氣 | 指定天氣，方便比較 |

跑不動時自動降級的順序：粒子和陰影 → 解析度 → 關陰影。

## 調整手感

`index.html` 裡的 `CFG` 是所有難度參數，`LINES` 是小安的台詞池，都有中文註解。
覺得太快就調低 `speed`；太難就調高 `grip`、`settle`、`grass`、`gap`；太簡單就調高 `ghostChase`、`wrongCall`。

## 被抓到的演出

隨機四種，不會連續兩次一樣，被追上和撞草叢都會用到。時間和角度在 `JUMPS`，`j` 是第幾秒炸臉。

- `window`：轉頭看車窗，臉就貼在那，等一拍才炸
- `look`：左看右看都沒有，轉回正面從擋風玻璃出來
- `back`：回頭看後座沒有，轉回正面才跳出來
- `beat`：原地頓一拍直接炸

## 路線和天氣

- 每局隨機組出七種彎：緩彎、急彎、S 彎、同方向連兩彎、越彎越急、連三彎、髮夾彎（要踩煞車）。後面的彎型要開一段才會出現。
- 天氣沿路切換：下雨、雷雨、下雪、濃霧、放晴。雨雪路面會稍微滑。不想要天氣就把 `CFG.weather` 改成 0。
- 路要更扭或更直，改 `CFG.snake`；彎要更密，改 `CFG.gap`。

## 音效出處

都來自 OpenGameArt，授權是 CC0（公有領域，可自由使用、修改、商用，不需標示）。剪短、混音後內嵌在 `index.html`。

| 用途 | 作品 | 作者 |
|---|---|---|
| 撲臉尖叫（混音） | [Horror scream1](https://opengameart.org/content/horror-scream1) | Vinrax |
| 撲臉尖叫（混音） | [High pitch scream sounds(2)](https://opengameart.org/content/high-pitch-scream-sounds2) | pauliuw |
| 撲臉尖叫（混音） | [Female high-pitched scream SFX](https://opengameart.org/content/female-high-pitched-scream-sfx) | WuxiaScrub |
| 撲臉尖叫（混音） | [Jumpscare sound](https://opengameart.org/content/jumpscare-sound) | Orcblood Finegold |
| 吼叫、撲臉尖叫（混音） | [Big scary troll sounds](https://opengameart.org/content/big-scary-troll-sounds) | Darsycho |
| 低吼 | [Monster snarls](https://opengameart.org/content/monster-snarls) | Darsycho |
| 呻吟 | [Ghost Monster Voice Moaning & Growling](https://opengameart.org/content/ghost-monster-voice-moaning-growling) | qubodup |
| 呼吸 | [Ghost breath](https://opengameart.org/content/ghost-breath) | qubodup |
| 巨腳踩下重擊 | [Horror Hit Soundpack 1](https://opengameart.org/content/horror-hit-soundpack-1) | psychhead_ |
| 關節聲 | [Fleshy Bone Break/Snap SFX](https://opengameart.org/content/fleshy-bone-breaksnap-sfx)、[Deep Bone Crack/Break SFX](https://opengameart.org/content/deep-bone-crackbreak-sfx) | Zane Little Music |
| 玻璃碎裂 | [Glass Break](https://opengameart.org/content/glass-break) | Till Behrend |
