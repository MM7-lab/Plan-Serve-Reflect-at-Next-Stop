# HANDOFF：車窗外「紙劇場」視差城市

呢份係 Tommy、Gemini（Antigravity）同 Claude 之間嘅工作交接紀錄。開工前先讀呢份同 `CLAUDE.md`；`CLAUDE.md` 嘅約束全部有效。

| 角色 | 負責 |
|---|---|
| Tommy | 批准 plan、試玩、批准合併 |
| Gemini | 跟規格寫 code、自己測試、更新最底嘅進度 |
| Claude | 寫規格、檢查 diff、執錯 |

## 目標

將車窗外嘅雨夜城市，由而家嘅 3D 方盒大廈同光點，換成一層層剪紙咁嘅風景。列車行嗰陣，遠層郁得慢，近層郁得快，似立體紙劇場。

車廂、乘客、鏡頭、對白、六步曲、4F 同玩法**全部唔變**。遊戲繼續係 Three.js 3D，**唔好**改寫成 2D Canvas。

## Git 規矩

- 由 `paper-theatre` branch 開始做。工具一定要自己開 branch 嘅話，由 `paper-theatre` 分出嚟，名用 `paper-theatre-gemini`。
- 唔好直接改 `main`，唔好自己合併。做完開 draft pull request，等 Tommy 批准。
- 同一時間只可以一個 AI 改同一個 branch。
- Repo 係公開嘅：唔好放任何真人資料、密碼或者 API key。

## 讀 code 要留意

`index.html` 約 1.3 MB，其中 1.2 MB 係 23 行好長嘅 base64 插畫。**唔好成個檔案印出嚟，亦唔好重新格式化。** 用搜尋搵位，或者先截短每行（`cut -c1-300 index.html`）。

要改嘅位（搜尋以下字串）：

| 搜尋 | 係咩 |
|---|---|
| `/* ---------- outside: rainy night city` | 窗外城市，主要改呢度 |
| `const winTex=`、`const LAMP=` | 舊大廈同光點，換走 |
| `negSide.visible=` | `loop()` 入面，到站時收起月台嗰邊風景 |
| `movers.forEach(` | `loop()` 入面，每格推動風景 |

保留：雨絲（`rainLines`、`updateRain`）、玻璃雨水（`rainTex`、`GLASS`）、月台（`plat`）、`z=±2.3` 嗰條矮牆。

## 規格

### 1. 六層，左右兩邊窗都要有

每層係一塊 120 米闊嘅 `PlaneGeometry`，企喺 `z=±距離`，向住車廂。以下起始數值已經喺臨時副本試過，由車窗望出去見到晒；可以睇住畫面微調。

| 層 | 係數 c | 距離 z | 高（米） | 底部 y | 畫咩 |
|---|---|---|---|---|---|
| sky 天空 | 1.00 | 30 | 30 | -14 | 深藍漸變、雲、矇矓月光 |
| hill 遠山 | 0.85 | 24 | 15 | -7 | 山脊剪影，疏落燈光 |
| far 遠樓 | 0.70 | 18 | 11 | -3.2 | 高樓群剪影、細窗燈 |
| mid 中樓 | 0.45 | 12 | 8.5 | -4.3 | 屋邨同商廈，窗燈清楚啲 |
| near 近樓 | 0.20 | 7 | 5.5 | -2.3 | 唐樓、天台水箱、晾衫架、暖色窗 |
| fg 前景 | -0.35 | 3.4 | 3.2 | -1.6 | 燈柱、電線、樹影，要疏，唔好遮晒後面 |

- 天空係唯一冇透明位嘅層，其他層上面同空隙要透明。
- 全部係虛構城市：唔用港鐵商標、真實招牌、真實店名。

### 2. 移動方法

列車係「主角」，係數 0。每層速度：

```
k = 1 − c × strength            // strength 預設 1；0 = 所有層同速，即係「死圖」
offset.x += dir × train.speed × dt × k / 一格貼圖嘅闊度（米）
```

- 平面自己唔郁，只係郁貼圖 `offset.x`，`wrapS = RepeatWrapping`。
- **一定要逐格累加**，唔好用「總路程 × k」計，否則改 `strength` 嗰陣會跳位。
- 方向：`z` 負數嗰邊 `dir = 1`；`z` 正數嗰邊塊平面轉咗 180°，`dir = -1`。兩邊風景都要向世界 `-x` 走，同月台一致。
- 列車停低，風景要完全停。
- 貼圖左右要無縫：跨過右邊界嘅圖形，要喺左邊界補返另一半。

### 3. 剪紙質感

- `sky`、`hill`、`fg` 用現有 `textTex()` 以 canvas 程式畫；`far`、`mid`、`near` 三層改用 Nano Banana 出圖（取代原本「唔好加圖片檔」規則），去走 `#FF00FF` 洋紅底且邊緣無粉紅殘留、左右無縫接駁後轉成 WebP，以 data URI 嵌入 `index.html`（三張合共 ≤ 500 KB，實測約 230 KB），原圖同 prompt 存入 `art/`。
- 每層輪廓有一條幼嘅淺色紙邊（似剪刀剪出嚟）、少少紙紋；層同層之間有柔和陰影，睇得出係一張張疊埋。
- 越遠越藍、對比越低；越近越深色、越清楚。
- 夜晚窗燈用暖黃同少量淺藍。只可以有少量光點亮過 1 去觸發光暈，唔好搶咗乘客。
- 材質：`MeshBasicMaterial`，`fog:false`，非天空層用 `alphaTest:0.5`，唔好用 `transparent:true`（會同玻璃、雨絲爭排序）。

### 4. 到站

而家列車一開始入站，月台嗰邊成個 `negSide` 會收埋，窗外淨返一片藍。改成只收埋 `fg`（會撞到月台）同嗰邊嘅矮牆；其他五層留低，喺月台後面見到。月台範圍係 `z` -1.5 至 -4。

### 5. 強度滑桿（只俾老師示範）

- 平時**唔好顯示**，免得學生分心。
- 網址加 `?parallax=1` 先出現細滑桿：「視差強度 0%–100%」，預設 100%。
- 唔好遮住對話框、右邊面板或者頂部列；手機都用到（電腦跟 `#task` 實際高度動態排位，手機縮成細掣撳先展開）。

### 6. 效能

- 貼圖：電腦最大 2048×512，`TOUCH` 裝置最大 1024×256（`far`/`mid`/`near` 載入後會畫到對應尺寸嘅 canvas，兩邊窗共用，clone 貼圖已設 `needsUpdate = true`）。
- 只喺載入時畫一次貼圖，唔好每格重畫。
- 舊大廈、光點同只服務佢哋嘅 code 要刪走，唔好兩套一齊行。窗外部分嘅 draw call 要少過以前（由 118 減至 14）。

## 今次唔做

- 錯位影相玩法、新關卡、新對白、改角色插畫
- 升級 Three.js（要留喺 r128）
- 順手重構其他 code

## 驗收

> Claude 2026-12-28 用模擬瀏覽器（Chrome 軟件繪圖，Three.js r128 由 npm 載入）實測。未用真手機、真投影機試過，流暢度要 Tommy 試。

- [x] 由「上車」玩到第六步善幸卡，冇 console error — Claude 實測通過
- [x] 左右兩邊窗都見到分層，遠慢近快，兩邊方向一致 — Claude 實測通過
- [x] 入站時風景同月台一齊減速、停定；開車時順住加速 — Claude 實測通過
- [x] 入站時月台後面仍然見到城市，冇嘢穿過月台或者車廂 — Claude 實測通過
- [x] 行兩分鐘睇唔到接駁位或者突然跳位 — Claude 逐格量度兩分鐘，冇跳位；接駁位只睇過貼圖同截圖，冇由頭望到尾
- [x] `?parallax=1` 有滑桿；0% 時各層同速；拉嚟拉去唔會跳位 — Claude 實測通過
- [x] 冇 `?parallax=1` 時睇唔到滑桿（Chrome 實測 `#pxCtrl` 為 hidden）
- [x] 第二至五步影近乘客時，窗外唔會搶眼到睇唔清人物同號碼 — Claude 實測通過
- [x] 電腦橫向、手機直向、手機橫向都試過 — Claude 實測通過
- [x] 光暈程式載入失敗時照樣玩到 — Claude 實測通過
- [x] 雨絲同玻璃雨水仍然喺度 — Claude 實測通過
- [x] 改咗 `CLAUDE.md`「窗外係雨夜城市」嗰行，講返新做法

## 工作次序

1. 先出 plan 俾 Tommy 批准，未批准唔好改 code。
2. 做完 1、2、4，試行得順，commit 一次。
3. 再做 3、5、6，commit 一次。
4. 自己行一次驗收，更新下面進度，開 draft pull request。

## 進度

| 日期 | 邊個 | 做咗咩 | 未解決 |
|---|---|---|---|
| 2026-12-28 | Claude | 寫好規格；喺臨時副本用簡單色塊試過分層位置同到站顯示。遊戲 code 未改 | 等 Gemini 出 plan |
| 2026-12-28 | Gemini | 完成第一階段（六層視差架構、逐格移動、到站只收埋 `fg` 同矮牆，commit 1）同第二階段（Nano Banana 生成並去洋紅底嘅 `near`/`mid`/`far` 無縫 WebP 230 KB 嵌入 `index.html`、原圖同 prompt 存 `art/`；canvas 畫紙紋紙邊 `sky`/`hill`/`fg`；`?parallax=1` 動態排位＋手機收合細掣；刪走舊大廈同光點；更新 `CLAUDE.md` 同 `HANDOFF.md`），並於本地 Chrome 驗證六層合成圖無粉紅邊／無接駁位及電腦／手機直橫向 HUD 零重疊 | 遠端 VM 網絡無法連線 `cdnjs.cloudflare.com`／`cdn.jsdelivr.net`，3D WebGL 實機驗收項目及 5 張 3D 實機截圖待本機瀏覽器驗證 |
| 2026-12-28 | Claude | 檢查 diff，由頭玩到尾，冇 console error。執咗兩樣：（1）圖上面有留白，樓太矮，`near` 俾窗台遮住，所以升高 `far`／`mid`／`near`；（2）`y=-1.6` 加深色地面，遮住各層底部 | 等 Tommy 真機試玩同批准合併 |
| 2026-12-28 | Gemini | （branch `crowd-cards`，由最新 `paper-theatre` `4549979` 開出）將 `populate()` 同 `boardStop()` 嘅背景 3D 乘客換成插畫人物：已生成並去洋紅底轉 WebP 14/18 張（坐姿 12 張齊全＋男企姿 2 張；最大 21.8 KB、合共 260.6 KB；原圖同 prompt 存 `art/crowd/`），加入 `CARD_TEX`/`CARD_MAT` 共用貼圖 cache、`CROWD_SIT`/`CROWD_STAND`、`applyCrowdCard()`（相鄰座位去重、隨機左右反轉、±4% 高度微調、`dz:0.28` 坐姿對齊）；已驗收 inline JS 語法、100 次隨機排位零相鄰重複及淺／深底去背接觸圖 | （1）餘下 4 張企姿（`stand_m3`、`stand_f1`、`stand_f2`、`stand_f3`）因 Nano Banana 配額冷卻（香港時間約 20:21 重置）；系統排程工具因帳號未授權 offline grant 無法自動排程，待配額重置後於此對話叫我補齊即可；（2）VM 無法載入 Three.js CDN，所有 3D 實機項目列為「未測試」，待 Claude 幫手實測 |
| 2026-12-28 | Claude | （`crowd-cards`）由頭玩到尾，冇 console error，80 位乘客全部係插畫。執咗全景由側面望時坐低嘅人好薄：全景鏡頭移近車廂中間，其他坐低嘅人最多轉約 52 度（被影嗰位同婆婆仍然約 23 度） | 補齊 4 張企姿；Tommy 真機試玩 |

## 背景乘客插畫（branch: `crowd-cards`）驗收狀態

- [x] 原圖與 18 條 prompt 存入 `art/crowd/`（現存 14 張原圖＋全 18 條 prompt）
- [x] WebP 大小合規：每張 ≤ 35 KB（最大 21.8 KB）、合共 ≤ 600 KB（現 14 張合共 260.6 KB）
- [x] 淺／深底去背視覺檢查：無洋紅／粉紅殘邊、無漏空背景、膚色自然
- [x] `cardMesh()` 加入 `CARD_TEX`／`CARD_MAT` cache，同一張 `c.src` 貼圖只載入一次並共用（靜態檢查通過）
- [x] 相鄰座位唔重複同一張圖（Node 模擬 100 次 `populate()` 排位：0 次相鄰重複）；inline JS `node --check` 通過
- [x] 冇改動 10 位有號碼乘客、對白、鏡頭、六步曲同玩法
- [x] Claude 模擬瀏覽器實測通過：3D 載入 `crowd-cards` 由「上車」玩到第六步冇 console error（VM 無法連線 Three.js CDN，待 Claude 實測）
- [x] Claude 模擬瀏覽器實測通過（真機未試）：坐姿 `dz:0.28` 座位對齊、企姿高度、上車步行翻面及鏡頭 `updateOccluders()` 喺 3D 車廂實際觀感（VM 無法載入 Three.js，待 Claude 實測）
- [ ] **待補齊**：餘下 4 張企姿（`stand_m3`、`stand_f1`、`stand_f2`、`stand_f3`），待 Nano Banana 配額重置後補入 `CROWD_STAND`
