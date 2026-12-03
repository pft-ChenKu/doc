# AI MV v3 第一輪 `POST /run` payload

建立頁按下送出後，前端送給 Gateway 的第一筆 `/run` body（demo / prod）。

之後的聊天輪不帶 `modelSetting`、`songSetting`、`exportSetting`，只帶 `guideMe`（模式切換時）與 `checkpointId`。

## 完整結構

```jsonc
{
  "threadId": "<sessionId>",
  "runId": "<runId>",
  "protocolVersion": "1.0",
  "state": {},
  "tools": [],
  "context": [],
  "messages": [
    {
      "id": "<userMessageId>",
      "role": "user",
      "content": [
        { "type": "text", "text": "<chatMessage>" },
        { "type": "image", "source": { "type": "url", "value": "{\"fileId\":\"<characterFileId>\"}" } },
        { "type": "text", "text": "Style Ref:" },
        { "type": "image", "source": { "type": "url", "value": "{\"fileId\":\"<styleFileId>\"}" } },
        { "type": "audio", "source": { "type": "url", "value": "{\"fileId\":\"<musicFileId>\"}" } }
       
      ]
    }
  ],
  "forwardedProps": {
    "ownerUserId": "<uid>",
    "app": "web",
    "os": "<os>",
    "isPocClient": true,

    "guideMe": 1,
    "isAipoc": true,

    "modelSetting": {
      "targetResolution": "480",
      "aspectRatio": "16:9",
      "serviceLevel": "level3",
      "mvInfo": "Auto"
    },
    "songSetting": {
      "songLength": "short",
      "musicStyle": ["<genre>", "<mood>", "<scene>", "<vocal>"]
    },
    "exportSetting": {
      "isExport": false,
      "songName": "<songName>",
      "title": "<title>",
      "authorName": "<singerName>",
      "enableTitle": true,
      "enableAuthorName": true,
      "enableSubtitle": true,
      "watermarkSrc": ""
    }
  }
}
```

## `threadId` 與 `runId`

兩者都由 client 帶上，Gateway 不另外產生。

| 欄位       | 來源                                                                         |
| ---------- | ---------------------------------------------------------------------------- |
| `threadId` | 建專案時 `/api/v3/poc_task/create_session_id` 回傳的 sessionId，即 projectId |
| `runId`    | client 每一輪新產生（`crypto.randomUUID()`），`/run` 必帶，缺了回 400        |

Gateway 直接用這個 `runId` 建立任務狀態並送往 PF，SSE 也以它為準。前端把它當 taskId 存進 checkpoint，斷線後用 `/connect` 帶同一個 `runId` 續接。PF 自己的 task id 只存在 Gateway，不回給 client。

例外：專案已有任務在跑時，`/run` 回 `409 project_busy`，body 裡的 `runId` 是**正在跑的那一輪**，client 應改用它續接。

## `messages[0].content`

| part    | 何時出現                     | 說明                       |
| ------- | ---------------------------- | -------------------------- |
| `text`  | 一定                         | 使用者在建立頁組出的訊息   |
| `image` | 有角色圖時，每張一個         | 角色圖                     |
| `image` | 有風格圖時，最多一個         | 風格參考圖，排在角色圖之後 |
| `audio` | 有上傳或選用音樂時，最多一個 | 音樂                       |

`source.value` 是 **JSON 字串**，內容是 `{"fileId": "..."}` 或 `{"url": "..."}` 二選一：上傳的檔案用 `fileId`，範例或連結素材用 `url`。不可同時帶兩者。


## `forwardedProps`

### 身分

只在 `/run`、`/cancel` 由前端統一寫入，會覆蓋呼叫端傳入的同名欄位，並刪除 `uid`。

| 欄位          | 值                                                                           |
| ------------- | ---------------------------------------------------------------------------- |
| `ownerUserId` | OIDC 帳號，空白與 `-` 換成 `_` 後轉大寫    |
| `app`         | 固定 `"web"`                                                                 |
| `os`          | 依 userAgent 判斷：`windows` / `mac` / `ios` / `android` / `linux` / `other` |
| `isPocClient` | 固定 `true`。Gateway 在 prod 一律當 `false`                                  |

### 一般設定

| 欄位      | 必有 | 值 / 說明                                                                                                                 |
| --------- | ---- | ------------------------------------------------------------------------------------------------------------------------- |
| `guideMe` | 是   | `1` = Guide me，`0` = Just do it                                                                                          |
| `isAipoc` | 是   | 填 `true`：新專案第一輪由 engine 在 AiPOC 建立專案記錄，名稱取 `exportSetting.title`，沒有則用 `songName`，再沒有則用日期 |

### `modelSetting`

| 欄位               | 值                                           | 預設     |
| ------------------ | -------------------------------------------- | -------- |
| `targetResolution` | `480` / `720` / `1080` / `1080_draft` / `4k` | `480`    |
| `aspectRatio`      | `16:9` / `9:16`                              | `16:9`   |
| `serviceLevel`     | `level3`(seedance 2.0)、 `level5` (seedance 2.5)      | `level3` |
| `mvInfo`           | `Sing` / `Narrative` / `Auto` / `Mood`       | `Auto`   |

### `songSetting`

至少一個子欄位有值才出現。

| 欄位         | 何時出現       | 值                                                   |
| ------------ | -------------- | ---------------------------------------------------- |
| `songLength` | **沒有**音樂時 | `short` / `full` / `original`，預設 `short`          |
| `musicStyle` | 有選風格標籤時 | 依序是 genre、mood（可多個）、scene、vocal，空值略過 |

### `exportSetting`

| 欄位               | 值                                          |
| ------------------ | ------------------------------------------- |
| `isExport`         | 建立時要求直接匯出才是 `true`，否則 `false` |
| `songName`         | 歌名，取自音樂資訊或檔名                    |
| `title`            | 音樂 meta 的 title                          |
| `authorName`       | 音樂 meta 的 singerName                     |
| `enableTitle`      | 是否顯示標題，預設 `true`                   |
| `enableAuthorName` | 是否顯示歌手名，預設 `true`                 |
| `enableSubtitle`   | 是否開字幕，取自 `render.captions.enabled`  |
| `watermarkSrc`     | 浮水印網址；空字串 `""` 表示不加浮水印      |
