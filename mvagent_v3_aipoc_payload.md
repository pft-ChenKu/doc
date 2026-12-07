# AiPOC 建立 AI MV 專案 API

用使用者的 POC accessToken 建立一個 AI MV 專案，並開始第一輪生成。專案建立後會出現在該使用者的 AI MV v3 專案列表，之後的進度與對話都在網站上進行。

## 端點

```
POST https://runner.makeupar.com/ai-mv-v3/api/v3/poc_task/external/create_project
```

| Header | 值 |
|---|---|
| `Content-Type` | `application/json` |
| `Authorization` | `Bearer <POC accessToken>`。上傳角色圖、風格圖、音樂時用的同一個 token。content 只有 `url` 素材時可省略 |

## Schema

`固定` 表示必須照填的值；`?` 表示可省略。

```ts
{
  threadId: string                // <ownerUserId>_<32 位小寫 hex>
  runId?: string                  // UUID
  protocolVersion: "1.0"          // 固定
  state: {}                       // 固定
  tools: []                       // 固定
  context: []                     // 固定
  messages: [                     // 只有一則
    {
      id: string                  // UUID
      role: "user"                // 固定
      content: Array<
        | { type: "text"; text: string }
        | { type: "image" | "audio"; source: { type: "url"; value: string } }
                                  // source.type 固定 "url"
                                  // value 是 JSON 字串：'{"fileId":"..."}' 或 '{"url":"https://..."}'
      >
    }
  ]
  forwardedProps: {
    ownerUserId: string           // 使用者帳號：英數字、. _ -
    app: "web"                    // 固定
    os: "windows" | "mac" | "ios" | "android" | "linux" | "other"
    isPocClient: true             // 固定
    guideMe: 0 | 1
    modelSetting: {
      targetResolution: "480" | "720" | "1080" | "1080_draft" | "4k"
      aspectRatio: "16:9" | "9:16"
      serviceLevel: "level3" | "level5"   // level3 = Seedance 2.0，level5 = Seedance 2.5
      mvInfo: "Auto" | "Sing" | "Narrative"
    }
    songSetting?: {
      songLength?: "short" | "full" | "original"   // 沒有音樂時才帶
      musicStyle?: string[]                         // [genre, mood..., scene, vocal]
    }
    exportSetting: {
      isExport: boolean
      songName: string
      title: string
      authorName: string
      enableTitle: boolean
      enableAuthorName: boolean
      enableSubtitle: boolean
      watermarkSrc: string        // "" 表示不加浮水印
    }
  }
}
```

## 範例

兩個角色、一張風格圖、一首音樂：

```json
{
  "threadId": "DEMO_USER_3f9c2b7e8a1d4c6f9e0b5a2d7c4e1f08",
  "runId": "6c1f2b9e-4d7a-4e3b-9a2c-8f5e1d0b7a34",
  "protocolVersion": "1.0",
  "state": {},
  "tools": [],
  "context": [],
  "messages": [
    {
      "id": "a8d2f4c1-7b3e-4f9a-8c6d-2e1b0a9f7c53",
      "role": "user",
      "content": [
        { "type": "text", "text": "兩個好朋友在夜市一起唱歌，最後放煙火" },
        { "type": "text", "text": "[character_1]" },
        { "type": "image", "source": { "type": "url", "value": "{\"fileId\":\"<角色 1 的 fileId>\"}" } },
        { "type": "text", "text": "[character_2]" },
        { "type": "image", "source": { "type": "url", "value": "{\"fileId\":\"<角色 2 的 fileId>\"}" } },
        { "type": "text", "text": "[visual_style_1]" },
        { "type": "image", "source": { "type": "url", "value": "{\"fileId\":\"<風格圖的 fileId>\"}" } },
        { "type": "text", "text": "[music_1]" },
        { "type": "audio", "source": { "type": "url", "value": "{\"fileId\":\"<音樂的 fileId>\"}" } }
      ]
    }
  ],
  "forwardedProps": {
    "ownerUserId": "DEMO_USER",
    "app": "web",
    "os": "mac",
    "isPocClient": true,
    "guideMe": 1,
    "modelSetting": {
      "targetResolution": "480",
      "aspectRatio": "16:9",
      "serviceLevel": "level3",
      "mvInfo": "Sing"
    },
    "songSetting": {
      "musicStyle": ["xxx", "xxx", "xxx", "xxx"]
    },
    "exportSetting": {
      "isExport": false,
      "songName": "夜市之歌",
      "title": "夜市之歌",
      "authorName": "DEMO_USER",
      "enableTitle": true,
      "enableAuthorName": true,
      "enableSubtitle": true,
      "watermarkSrc": ""
    }
  }
}
```

## Body

| 欄位 | 必填 | 說明 |
|---|---|---|
| `threadId` | 是 | 新專案的 id，格式 `<ownerUserId>_<32 位小寫 hex>`，例如 Python `f"{owner}_{uuid.uuid4().hex}"`。每個新專案產生一個新的 |
| `runId` | 否 | 這一輪的 id，建議用 UUID。省略時由 server 產生，並在回應中回傳 |
| `protocolVersion` | 是 | 固定 `"1.0"` |
| `state`、`tools`、`context` | 是 | 固定 `{}`、`[]`、`[]` |
| `messages` | 是 | 只放一則訊息，`role` 固定 `"user"`，`id` 建議用 UUID |
| `forwardedProps` | 是 | 見下方 |

### `messages[0].content`

依序放兩段：

1. **使用者描述**：一個或多個 `text` block，放使用者對影片的描述。
2. **素材**：每個素材是一組兩個 block：先放一個只含標記的 `text` block，緊接著放該素材的 `image` 或 `audio` block。

| 素材 | 標記 | 媒體 block | 數量 |
|---|---|---|---|
| 角色圖 | `[character_1]`、`[character_2]`… | `image` | 0 個以上 |
| 風格參考圖 | `[visual_style_1]` | `image` | 最多 1 個 |
| 音樂 | `[music_1]` | `audio` | 最多 1 個 |

- 標記的編號每一類各自從 1 起算。
- 標記 block 的 `text` 只放標記本身，不加其他文字或空白。
- 依角色、風格、音樂的順序排列。

媒體 block 的 `source.type` 固定 `"url"`，`source.value` 是 **JSON 字串**，內容為下列其中一種，不可同時帶兩者：

| 內容 | 用途 |
|---|---|
| `{"fileId": "<fileId>"}` | 用同一個 POC accessToken 上傳的檔案 |
| `{"url": "https://..."}` | 可公開存取的 http(s) 檔案網址 |

圖片 block 指向的檔案必須是圖片，音樂 block 必須是音訊。

**進階：在描述中引用圖片。** 描述可以穿插 `image` block，放在文字提到它的位置，例如「主角」+ 角色圖 +「在夜市唱歌」。同一張圖可以同時出現在描述中和素材段。描述以 `image` block 結尾時，在素材段之前加一個 `{"type": "text", "text": ""}`。

### `forwardedProps`

#### 身分

| 欄位 | 必填 | 值 |
|---|---|---|
| `ownerUserId` | 是 | 使用者帳號，只能有英數字、`.`、`_`、`-`。專案會列在這個帳號下，同一位使用者請固定用同一個值 |
| `app` | 是 | 固定 `"web"` |
| `os` | 是 | `windows` / `mac` / `ios` / `android` / `linux` / `other` |
| `isPocClient` | 是 | 固定 `true` |

#### 一般設定

| 欄位 | 值 |
|---|---|
| `guideMe` | `1` = Guide me（逐步確認），`0` = Just do it（直接生成） |

#### `modelSetting`

| 欄位 | 值 | 預設 |
|---|---|---|
| `targetResolution` | `480` / `720` / `1080` / `1080_draft` / `4k` | `480` |
| `aspectRatio` | `16:9` / `9:16` | `16:9` |
| `serviceLevel` | `level3`（Seedance 2.0）/ `level5`（Seedance 2.5） | `level3` |
| `mvInfo` | `Auto`（自動選擇）/ `Sing`（演唱）/ `Narrative`（劇情） | `Auto` |

#### `songSetting`

| 欄位 | 何時帶 | 值 |
|---|---|---|
| `songLength` | 沒有音樂時 | `short` / `full` / `original`，預設 `short` |
| `musicStyle` | 有指定音樂風格時 | 依序是 genre、mood（可多個）、scene、vocal，空值略過 |

#### `exportSetting`

| 欄位 | 值 |
|---|---|
| `isExport` | 建立時就要直接匯出影片填 `true`，否則 `false` |
| `songName` | 歌名 |
| `title` | 影片標題，也作為專案名稱 |
| `authorName` | 歌手名 |
| `enableTitle` | 是否在影片顯示標題，預設 `true` |
| `enableAuthorName` | 是否顯示歌手名，預設 `true` |
| `enableSubtitle` | 是否加字幕，預設 `true` |
| `watermarkSrc` | 浮水印圖片網址，`""` 表示不加 |

沒有 `title` 時，專案名稱取描述的前 20 個字；描述也是空的，則為「未命名專案」。

## 回應

### 成功：`200`

```json
{
  "ok": true,
  "threadId": "DEMO_USER_3f9c2b7e8a1d4c6f9e0b5a2d7c4e1f08",
  "runId": "6c1f2b9e-4d7a-4e3b-9a2c-8f5e1d0b7a34",
  "projectUrl": "https://runner.makeupar.com/ai-mv-v3/projects/story/DEMO_USER_3f9c2b7e8a1d4c6f9e0b5a2d7c4e1f08"
}
```

專案已建立，第一輪生成已排入佇列。`projectUrl` 是專案頁連結，使用者登入後可在該頁查看進度與結果。

### 失敗

```json
{ "ok": false, "code": "invalid_body", "error": "threadId must be <ownerUserId>_<32 lowercase hex>" }
```

| 狀態碼 | `code` | 原因 | 專案 | 處理方式 |
|---|---|---|---|---|
| `400` | `invalid_body` | 欄位不合法，或 fileId 無法以這個 token 讀取 | 未建立 | 依 `error` 修正後重送 |
| `401` | `unauthorized` | content 有 `fileId` 但沒帶 `Authorization` | 未建立 | 帶上 token 重送 |
| `409` | `session_id_conflict` | `threadId` 已被使用 | 已存在，未重新生成 | 新專案請產生新的 `threadId` |
| `502` | `demo_auth_failed`、`upload_failed` | 服務端暫時錯誤 | 未建立 | 稍後以同一份 body 重送 |
| `502` | `run_failed` | 專案已建立，但第一輪生成沒有開始 | 已建立 | 回應帶有 `threadId`、`runId`、`projectUrl`，使用者可開啟 `projectUrl` 重新送出 |

## curl

```bash
curl -X POST "https://runner.makeupar.com/ai-mv-v3/api/v3/poc_task/external/create_project" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $POC_ACCESS_TOKEN" \
  -d @body.json
```
