# ongtsinging24.github.io

GitHub Pages 站台原始碼。線上位址：<https://ongtsinging24.github.io/>

## 拓樸

本目錄是 `ongtradingsys` 底下的**巢狀獨立 repo**（非 submodule），父 repo 已用 `.gitignore` 忽略 `webpage/`。

| Remote | 位址 |
| --- | --- |
| `GHRemote` | https://github.com/ongtsinging24/ongtsinging24.github.io |

分支：`main`（Pages 從 `main` 根目錄建置）。

## 內容

| 目錄 | 說明 |
| --- | --- |
| `option/` | 期權分類頁，見 [`option/README.md`](option/README.md) |
| `command_set/` | 命令列分類頁，見 [`command_set/README.md`](command_set/README.md) |
| `trading/` | 交易分類頁（財報季日曆、量價背離證偽講義、全球交易時段台北時間對照、藍黃梯子怎麼看買賣、ROMA 概念導覽、2026 三次修正機構怎麼做），見 [`trading/README.md`](trading/README.md) |
| `802.11_802.3/` | 網路分類頁（A-MSDU 接收處理：802.11→802.3 收包路徑） |
| `Microwave_Theory/` | 射頻與通訊原理分類頁（調變、解調與 OFDM、主波諧波與互調、WiFi 封包為何算進 noise、發射端寬頻底噪與雜散、ADC 取樣混疊） |
| `semiconductor/` | 半導體設計分類頁（半導體設計概論：前段六步、後段七步、前後段對照；規格與架構：前段第 1 步深入，TPU v1 案例、Roofline 與良率互動圖；RTL 編寫：前段第 2 步深入，範例碼經 Yosys 合成與 Icarus 模擬，握手互動表；功能驗證：前段第 3 步深入，植入 10 個 bug 的抓蟲實驗，資料在頁內 `BUGS`、`LV`、`BINS`；邏輯合成：前段第 4 步深入，sky130 元件庫實際合成 192 次的取捨曲線，資料在頁內 `D`；DFT 插入：前段第 5 步深入，植入 4,276 個故障比較功能測試與掃描鏈，掃描鏈互動圖，資料在頁內 `CV`；合成後檢查：前段第 6 步深入，自寫的時序與等價檢查，改壞 999 份網表的抓錯實驗，實測資料在頁內 `HB`、`SK`；平面與電源規劃：後段第 1 步（全流程第 7 步）深入，記憶體擺法與電源網格壓降實測，頁內即時求解，擺放資料在頁內 `LAY`；佈局：後段第 2 步（全流程第 8 步）深入，全域擺放／對齊／微調與時序導向實測，頁內即時退火，資料在頁內 `D`、`CG`；時脈樹合成：後段第 3 步（全流程第 9 步）深入，自寫的建樹與平衡程式，放大規模、借時間、製程變異實驗，樹的資料在頁內 `P`；繞線：後段第 4 步（全流程第 10 步）深入，自寫的協商繞線，656 條線全部接通，先到先走與協商的對照、瀏覽器內即時繞線與可放大的實際繞線圖，資料在頁內常數；簽核：後段第 5 步（全流程第 11 步）深入，用實際線段萃取後重算時序、串擾、壓降與電遷移，換 2 顆元件修回，資料在頁內常數（來源 out11）；實體驗證：後段第 6 步（全流程第 12 步）深入，實跑 DRC 與 LVS，抓到接地斷線與天線效應兩個真錯誤，再植入 145 個錯誤比較兩種檢查，版圖找錯練習；投片：後段第 7 步（全流程第 13 步）深入，實際產生 GDSII 並逐位元組拆解、逐層檢視，光罩費試算、改版與重投、13 步回顧；自研 AI 晶片的三種模式：五層光譜、七家公司速查、報價快照，資料在頁內 `CO`、`PX` 陣列） |
| `semiconductor_supply_chain/` | 半導體供應鏈分類頁（台積電供應商地圖：五層 43 家一階＋1 家二階，資料在頁內 `CO`、`JP` 陣列） |
| `IT/` | IT 分類頁（Microsoft Defender for Endpoint：EDR 與防毒差別、收集範圍、被動模式、關機 7043；公司電腦管控盤點：BeyondTrust PM、TrustView；CrowdStrike Falcon：RTR、隔離、Device Control、WSL 外掛） |
| `outdoor/` | 戶外分類頁（急流泳渡與救援、日月潭泳渡分析、八仙山與虎山健行分析、日月潭馬拉松賽前備忘錄與賽後分析、登山腿力與心肺訓練、DJI Avata 360 新手操作與試飛軌跡、Neo 2 與 Avata 2 兩天課程筆記、DJI 空拍機購買篇、自組 FPV 穿越機入門、無人機訊號篇） |
| `health_care/` | 保健分類頁（Test X180 睪固酮增強劑成分拆解、B6 上限、補充成分證據排行） |
| `utility/` | 工具分類頁（Claude Code 使用筆記：statusline 設定與讀法、高用量成本成因與試算、session 協調機制；電機研究所選組：固態 vs 自動控制） |
| `family_travel/` | 家庭旅遊分類頁（2026/8 泰國清邁＋曼谷 11 天、2026/2 北海道自駕 9 天 8 夜、2025/8 富士山登頂與伊豆自駕 8 天 7 夜：每日行程、照片、路線示意圖）；還沒出發的規畫放 `travaling_plan/`，不公開 |
| `movies/` | 電影分類頁（《全面啟動》解析：夢境層級、柯柏對茉兒的植入、陀螺解讀） |

首頁 `index.html` 採「分類優先」版面：頂部是搜尋框和六個大分類（交易與期權／工程與工具／半導體／健康與戶外／家庭旅遊／生活雜談）的分類磚，下面每個分類一塊色帶標頭，文章只列一行（`ul.rows > li`：標題＋類型標籤，描述放在 `title` 與搜尋用的 `data-s`）。分類頁自己的 `index.html` 仍用完整卡片。

新增/移除文章時要同步改：
- 分類頁 `index.html`：卡片＋`count`
- 首頁：該分類的 `li` 列、分類標頭 `count`、分類磚與快速跳轉列的數字、大分類的「N 篇」、搜尋框 placeholder 的總篇數
- 新分類：在 `assets/style.css` 加色票與 `.g-<分類>`，並決定歸到哪個大分類

## 新增文章：視覺風格（Visual Style）要與既有頁一致

新加入的 html 不可自帶另一套配色/版型（例：深色底＋金色的獨立樣式），一律對齊既有文章頁。樣板：`health_care/test-x180-testosterone-booster-analysis.html`、`movies/inception_analysis.html`。

| 項目 | 規格 |
| --- | --- |
| 配色 | 淺色紙感底（`--bg/--ink/--muted/--rule`），`--accent` 用該分類主色（見 `assets/style.css` 的 `.g-*`）；新分類先在 `style.css` 加色票＋`.g-<分類>` |
| 深色模式 | `@media (prefers-color-scheme:dark)` 以 `:root:not([data-theme="light"])` 守門，另加 `:root[data-theme="dark"]` 同組值 |
| 字型 | Noto Sans TC（內文）＋ JetBrains Mono（編號/縮寫/標記） |
| 版面 | `.wrap` 兩欄 grid：麵包屑 `nav.crumb` 橫跨 → 左 `nav.toc` sticky 目錄 → 右 `main`（max 78ch）；≤860px 收成單欄 |
| 麵包屑 | `<a href="../">筆記與教學</a> / <a href="./">分類</a> / 文章短名` |
| 標題 | `h1` ＋ `.lede` 導言；`h2` 前置 `<span class="n">N</span>`，0 號節為縮寫說明（`dl.abbr`） |
| 元件 | 提示框用 `.note-box` / `.warn` / `.ok` / `.bad-box`（左邊框＋淡底）；表格包 `.scroll` |
| 驗收 | 淺色、深色、手機寬（390px）各看一次，無橫向捲動 |

外部素材（如別處生成的 html）落地後先改樣式再上卡片，不要原樣上架。

## 發佈

```bash
git -C ~/ongtradingsys/webpage add -A
git -C ~/ongtradingsys/webpage commit -m "..."
git -C ~/ongtradingsys/webpage push GHRemote main
```

推上去後 Pages 約 1 分鐘內重建。**不納入 `gh_sync.sh` 自動流程，手動 push。**

## 注意

- 根目錄有 `.nojekyll` → Pages 不跑 Jekyll，純靜態原樣送出。要改用 Jekyll 就把它刪掉。
- ⚠️ **此 repo 與站台皆為 public**。任何持倉、策略、券商資料都不要放進來。
