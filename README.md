# 尾牙猜歌遊戲

一個網頁檔就能玩的尾牙猜歌遊戲。各桌舉手搶答，分數由現場的人記，大螢幕只顯示這題幾分。

- **主持後台（`?role=host`）**：三顆大按鍵「提示」「聲音」「主按鈕」，位置固定。題目已排好順序（內建 19 首），也可以隨時換題。
- **大螢幕（`?role=screen`）**：觀眾看的畫面，跟著後台自動切換。
- **聲音全部由後台播**：歌曲、背景音樂、音效都會在對的時候自動出來。喇叭接在開後台的那台電腦。

---

## 開啟方式

### 1. 本機 HTTP 伺服器（推薦，確保雙分頁同步正常）

在專案資料夾開啟 PowerShell 執行：

```powershell
python -m http.server 8080
```

接著用 **Chrome 或 Microsoft Edge** 開啟：
- **主持後台**：`http://localhost:8080/index.html?role=host`（筆電操作，建議接音響）
- **觀眾大螢幕**：點後台右上角「開大螢幕」，拖到投影幕後按 `F11` 全螢幕。連上後，後台會顯示「大螢幕已連線」

### 2. 活動前先連網開一次

有 11 首的副歌要從網路抓。活動前在**要用的那台電腦、那個瀏覽器**先開一次後台，等「音檔載入中」消失，副歌就會存進瀏覽器，現場斷網也能播。清除瀏覽資料，或換網址開（`localhost` 和 `127.0.0.1` 算不同網址），就要重抓一次。封面圖不會存，斷網時只會少一張圖。

---

## 四種玩法、19 題

| 玩法 | 怎麼玩 | 1 分題 | 2 分題 |
|---|---|---|---|
| 猜下一句 | 聽歌看字幕，停住後接唱下一句 | 擱淺、若無你我欲去佗位 | 任性 |
| 換人唱 | 嗩吶阿伯、貓咪等角色來唱，猜歌名 | 告白氣球、跳樓機、披星戴月的想你 | 離開的一路上 |
| 搞笑念歌詞 | 球評、阿姨等角色念歌詞，猜歌名 | 愛你、舞孃 | 我還年輕 我還年輕 |
| Emoji 猜歌 | 看圖猜歌名 | 太陽與地球、想和你看五月的晚霞、手機錢包鑰匙菸、APT.、派對動物 | 像晴天像雨天、幾分之幾、能不能和我留在台北(陪我幾天)、日不落 |

題目寫在 `remix/歌單.json`。要刪題或改分數，改這個檔就好，存檔後把後台和大螢幕都重新整理。`index.html` 裡另外留了一份備用，讀不到歌單時才會用。`remix/v2/` 是遊戲用的音檔，搬到別台電腦時要整個資料夾一起帶。

## 現場怎麼操作（教新手看這段就好）

每一題都是同一個循環，一直按右下角的大按鈕（空白鍵）往前走：

1. **開始倒數**：換玩法時，大螢幕會先介紹規則，主持人講完再按。倒數完會自動出題。
2. **揭曉答案**：有人答對，或大家都放棄時按。
3. **下一題**：記好分數、大家唱完再按。玩法跟上一題一樣時，按了會直接倒數；按鈕上會先寫「先介紹玩法」或「直接倒數」。

沒人會就按**提示**，每按一次多給一個，順序自動排好。要讓人作答或講話，就按**暫停**；再按一次從原處繼續。整段播完後，同一顆鍵會變成**再來一次**。

| 按鈕 | 鍵盤 | 簡報筆 |
|---|---|---|
| 主按鈕（下一步） | `空白鍵`、`Enter` 或 `→` | 下一頁 |
| 提示 | `H` 或 `←` | 上一頁 |
| 聲音（暫停／繼續播放／再來一次） | `R` | — |
| 從頭播（播到一半想重來） | `T` | — |
| 上一題 | `↑` | — |
| 下一題（直接跳過這題） | `↓` | — |

- 每次換階段後，主按鈕約有 1 秒不收按鍵，避免連按把答案按出來。
- **上一題**：已揭曉的會回到答案畫面，要再聽副歌就按「再來一次」；跳過的會回到玩法介紹。
- **下一題**：還沒揭曉就按，等於跳過，不會公布答案，也不會自己開始播。跳過的題目最後會再出現。
- **換題**：選了只會先介紹玩法，不會直接播，也不會洩漏答案。
- **彩排後、正式開始前**：到「設定 → 從頭開始」清掉已播紀錄，不然彩排播過的題目會被跳過。

### 各玩法的提示順序

| 玩法 | 提示順序 |
|---|---|
| 猜下一句 | 翻開幾個字 → 四選一 |
| 換人唱 | 換另一個角色唱 → 四選一 |
| 搞笑念歌詞 | 歌手和字數 → 四選一 |
| Emoji 猜歌 | 第二組圖 → 四選一 |

「換人唱」和「搞笑念歌詞」的後台有一排角色按鈕，點了就換那個聲音重播，不算用掉提示。

---

## 本機音檔

1. **換成自己的歌曲檔**：到「設定 → 載入電腦裡的音檔」一次選多個檔案。只會換掉那 11 首從網路抓的副歌。檔名要有歌名（如 `愛你.mp3`），或用題號開頭（如 `s08_愛你.mp3`）；檔案要從副歌開始。重新整理後要再選一次。
2. **本機音效覆蓋**：將下載好的 BGM／音效 MP3 依下表命名，與歌曲一起選取即可覆蓋內建音效。

---

## 免費可商用 BGM 與綜藝音效下載清單

以下來源均支援**免費下載**且授權允許**企業內部活動／尾牙現場／商業場合使用**（嚴禁將原始音檔重新打包販售或單獨再配布）：

- **効果音ラボ（Sound Effect Lab）**：免登入直接下載 MP3，法人／商業用途免費、免署名。
- **DOVA-SYNDROME（OpenTracks）**：免費免登入下載，多數曲目可商用／活動使用（下載前請確認該曲頁面之授權欄位；詳見 [OpenTracks License](https://opentracks.com/en/help/license)）。
- **Pixabay Music / Sound Effects**：適用 [Pixabay Content License](https://pixabay.com/service/license-summary)，可免署名商用與線下活動播放。
- **Mixkit Sound Effects（僅限短音效）**：適用 Mixkit Sound Effects Free License，免登入可下載、免署名商用（註：Mixkit 音樂區授權限制不同，本表僅取用短音效）。

### 1. `bgm_lobby.mp3` — 待機開場（歡樂派對／Funky 尾牙暖場）
- **推薦來源**：
  - DOVA-SYNDROME / OpenTracks：[BGM 進階搜尋](https://opentracks.com/en/bgm/advanced_search) 組合標籤 `ファンキー`、`明るい`、`楽しい`、`パーティー`
  - Pixabay Music：[Pixabay Music Search](https://pixabay.com/music/search/) 搜 `funky party`、`upbeat groove`、`happy disco`
- **挑選標準**：90–180 秒、110–125 BPM 輕快 Funky 律動，遊戲內 BGM 音量建議 30%–45%。

### 2. `bgm_think_easy.mp3` — Emoji 1 分題的思考音樂（輕快 Kahoot／木琴彈跳風）
- **推薦來源**：
  - DOVA-SYNDROME / OpenTracks：[BGM 曲庫](https://opentracks.com/en/bgm/) 搜『クイズ！考え中〜わかるかな？』或標籤 `軽快`、`ポップ`、`ゲーム`
  - Pixabay Music：[Pixabay Music Search](https://pixabay.com/music/search/) 搜 `upbeat quiz`、`playful marimba`、`happy game`
- **挑選標準**：30–60 秒可循環、115–130 BPM 明亮彈跳木琴感，音量建議 35%–50%。

### 3. `bgm_think_med.mp3` — Emoji 2 分題的思考音樂（俏皮綜藝推理思考時間風）
- **推薦來源**：
  - DOVA-SYNDROME / OpenTracks：[BGM 進階搜尋](https://opentracks.com/en/bgm/advanced_search) 搜『考え中』『Quiz』『シンキングタイム』或標籤 `コメディー`、`お洒落`、`ジャズ`
  - Pixabay Music：[Pixabay Music Search](https://pixabay.com/music/search/) 搜 `quirky mystery`、`sneaky comedy`、`game show thinking`
- **挑選標準**：30–60 秒、100–120 BPM 俏皮綜藝動腦感，中頻留白方便主持人串場。

### 4. `sfx_countdown.mp3` — 3-2-1 倒數進場音
- **推薦來源**：効果音ラボ [演出・アニメ](https://soundeffect-lab.info/sound/anime/)（`カウントダウン`）／Pixabay [Countdown](https://pixabay.com/sound-effects/search/countdown/)／Mixkit [Countdown](https://mixkit.co/free-sound-effects/countdown/)
- **挑選標準**：短促單拍電子倒數音（若為單拍音，系統會於 3、2、1 各觸發一次）。

### 5. `sfx_scratch.mp3` — 猜下一句停住時（唱片急煞音）
- **推薦來源**：効果音ラボ [演出・アニメ](https://soundeffect-lab.info/sound/anime/)（`DJのスクラッチ1`）／Pixabay [Scratch](https://pixabay.com/sound-effects/search/scratch/)（`vinyl scratch`、`record stop`）／Mixkit [DJ Record Scratch](https://mixkit.co/free-sound-effects/dj-record-scratch/)
- **挑選標準**：0.4–1.0 秒單次俐落急煞音。

### 6. `sfx_pop.mp3` — Emoji 彈跳音
- **推薦來源**：効果音ラボ [ボタン・システム音](https://soundeffect-lab.info/sound/button/)／Pixabay [Pop](https://pixabay.com/sound-effects/search/pop/)（`bubble pop`）／Mixkit [Pop](https://mixkit.co/free-sound-effects/pop/)
- **挑選標準**：0.08–0.25 秒極短清脆氣泡／彈跳音（因會連續逐字觸發）。

### 7. `sfx_hint.mp3` — 按提示（清脆叮咚翻牌音）
- **推薦來源**：効果音ラボ [ボタン・システム音](https://soundeffect-lab.info/sound/button/)（`クイズ出題1`、`決定`）／Pixabay [Quiz](https://pixabay.com/sound-effects/search/quiz/)／Mixkit [Ding](https://mixkit.co/free-sound-effects/ding/)
- **挑選標準**：0.3–0.8 秒清脆叮聲，與揭曉音有所區隔。

### 8. `sfx_reveal.mp3` — 揭曉答案（0.8 秒賓果叮咚＋短歡呼）
- **推薦來源**：効果音ラボ [演出・アニメ](https://soundeffect-lab.info/sound/anime/)（`クイズ正解1`）＋ [声素材](https://soundeffect-lab.info/sound/voice/)／Pixabay [Quiz](https://pixabay.com/sound-effects/search/quiz/)（`correct answer`）／Mixkit [Win](https://mixkit.co/free-sound-effects/win/)
- **挑選標準**：0.8–1.5 秒內俐落收尾，避免壓過緊接著進來的副歌大合唱。
