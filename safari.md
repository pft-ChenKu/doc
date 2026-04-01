# Safari 預覽測試結論

## 摘要

Safari 預覽卡頓並不是由單一問題造成的。

目前的主要結論如下：

- 當影片畫面走 Revideo 的 canvas 渲染路徑時，Safari 的穩定性明顯比較差。
- 改成原生 `<video>` 在底層播放，Revideo 只負責字幕與疊圖時，流暢度明顯更好。
- 有些 Omnihuman 來源片段雖然規格看起來接近，但實際在 Safari 的表現明顯更差。
- 遠端播放比本機播放更容易放大這個問題。
- `resolution` 與 `fps` 看起來不是主要根因。
- 真正比較像主因的是來源串流結構：GOP / keyframe 分布 / B-frames / 是否對 Safari 友善。

## 我們測了什麼

### 1. Revideo canvas 影片 vs 原生 video overlay

觀察：

- Safari 的音訊可以持續播放，但影像幀會停住，或是以突發方式更新。
- 當底層改用原生 `<video>`，Revideo 只保留字幕 overlay 時，播放流暢度大幅改善。

結論：

- Safari 對 `video -> canvas` 的預覽路徑，明顯比 Chrome 更不穩定。

### 2. A/B 原生 video slot 切換

我們把 Safari 預覽改成：

- 底層使用原生 video
- 用兩個 video slot 先掛載 / 預載下一段
- 以 opacity / class 的方式做 active / standby 切換
- Revideo canvas 只保留字幕用途

觀察：

- clip-to-clip 的切換明顯變得可用
- 黑畫面減少
- Safari 預覽已經改善到可以繼續往下測試

## 來源片段觀察

較有問題的 Omnihuman 片段包括：

- `clip-01`
- `clip-03`
- `clip-05`
- `clip-09`
- `clip-12`
- `clip-13`

它們常見特徵：

- `H.264 High`
- `1920x1088`
- `25fps`
- 很多 `B` frames
- keyframe 分布相對稀疏

以原始 `clip-01` 為例：

- `profile=High`
- `width=1920`
- `height=1088`
- `avg_frame_rate=25/1`
- `has_b_frames=2`
- frame summary: `I=1, P=31, B=93`

## Factor Test 結果

我們做了多組 factor-test 轉檔，並與 Safari 播放結果交叉比對。

### 重要結果

原始來源版本會卡。

重新編碼後的測試版本順很多，包括：

- `factor-profile-baseline`
- `factor-bitrate-gop`

這很強烈地表示：

- `resolution` 不是主要問題
- `fps` 不是主要問題
- 真正主要的問題是串流結構

## 最可能的根因

目前最合理的解釋是：

- Safari 對原始 Omnihuman 串流在 preview handoff 階段特別敏感
- 尤其當它又搭配遠端 MP4 載入時更明顯
- 尤其當 clip 必須在播放中途接手時更容易出問題

最可能的技術因素包括：

- GOP 結構太長或太稀疏
- B-frames 太多
- 這類串流在 Safari 上的 seek / handoff 行為不友善
- bitrate 會把原本就脆弱的情況再放大

`bitrate` 確實有影響，但看起來不是唯一根因。

## 為什麼 Clip 1 看起來比較好

`clip-01` 依然屬於有問題的那一類，只是它常常看起來沒那麼嚴重，原因可能是：

- 它是第一段，沒有 clip handoff 進入它的壓力
- 它的 bitrate 比幾個最嚴重的片段低一些
- 它避開了最脆弱的時刻，也就是播放中途接手切換

所以：

- `clip-01` 不代表是健康來源
- 它只是剛好避開後面 clip 會遇到的切換壓力

## 本機 vs 遠端

從本機靜態服務播放時，比遠端播放更順。

這表示遠端傳輸也是問題的一部分：

- network latency
- range request 行為
- Safari 對遠端 MP4 buffering 的處理方式

但本機與遠端不是全部答案，因為原始來源串流即使在本機也仍然比重新編碼後差。

## 實際方向

### 建議的 Safari 預覽架構

- 影片播放使用原生 `<video>`
- Revideo canvas 只處理字幕 / overlays
- clip handoff 採用 A/B video slots
- audio 當 master clock
- video 跟著 audio 走

### 建議的媒體策略

針對有問題的 clip family，Safari preview 應優先使用 preview 導向的 proxy 媒體。

如果可以，正式輸出流程維持不變，只對 preview clips 做 normalization。

### 最有價值的最小正規化

目前最有力的候選方案是：

- 盡量保留原始尺寸與 fps
- 重新建立更容易 seek 的 GOP / keyframe 結構

這是目前測試裡改動最小、但效果最好的方向。

### 目前實際可行的解法

目前我們之前討論、而且實測起來最實用的作法，就是把 Safari preview 用的來源先轉成 `gop-only` 版本。

原因是：

- 它直接對準目前最可疑的根因，也就是 GOP / keyframe 結構
- 相比全面重編碼，這種做法成本低很多
- 轉檔速度看起來也很快，適合放進 preview normalization 流程
- 在目前測試裡，這是最容易落地的解法之一

換句話說，如果現在要先把 Safari preview 穩住，最務實的方向就是：

- 正式素材流程先不要動
- preview 階段先產一份 Safari 較友善的 `gop-only` 代理檔

## 目前工作假設

如果希望在不大改 editor 架構的前提下，讓 Safari 播放維持平順：

- 不要直接依賴原始 Omnihuman MP4 當 preview 來源
- 對有問題的 clip family 使用 Safari 較友善的 preview stream
- 目前最實用的第一步，就是先轉成 `gop-only` 版本來做 preview

