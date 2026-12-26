# trading/

交易工具子站，線上位址：<https://ongtsinging24.github.io/trading/>

站台拓樸與發佈流程見上層 [`../README.md`](../README.md)（同一個巢狀 repo，非獨立 repo）。

## 檔案

| 檔案 | 說明 | 樣式 |
| --- | --- | --- |
| `index.html` | 分類頁，卡片列表入口 | 引用 `../assets/style.css` |
| `earnings_calendar/earnings_calendar_q4_2026.html` | 財報與重大事件日曆（2026 年 11 月 – 2027 年 1 月）：美股科技 / 半導體財報日程＋FOMC / 宏觀數據 / OpEx・VIX 到期 / 休市 / 公司事件（台北時間、分重要性）；未來 14 天提醒、每週家數分布、BMO / AMC、已確認 vs 估計；可切換財報／事件並依重點關注 / ETF 重權重篩選。事件資料在頁內 `EV` 陣列 | 內嵌 `<style>`，獨立主題（含深色模式） |
| `divergence_falsified_lesson.html` | 量價背離證偽講義：五篇事件研究總整（頂／底、日／週、動能／量能方向皆零或負；波動結論為分母假象；機制、定義自由度、自檢清單），含互動圖表 | 內嵌 `<style>`，沿用 option 講義 token（含深色模式） |
| `tsmc_supplier_map.html` | 台積電供應商地圖：材料／前段設備／測試／先進封裝／廠務五層共 43 家一階＋1 家二階（華展電機，代理 ORC 的載板曝光設備）（中英名、代號、總部、簡介），地區・環節（含二階）・關鍵字篩選（含只看日商），附 SVG 供應鏈圖與日商 2026-11-30 報價快照（頁內 `CO`、`JP` 陣列） | 內嵌 `<style>`，沿用 option 講義 token（含深色模式） |
| `market_hours_tpe.html` | 全球交易時段台北時間對照：MNQ、美股選擇權（含 SPX GTH/curb、0DTE 例外）、美股正股（盤前/盤後/夜盤）、日台韓、歐盤；冬令／夏令／美夏歐冬錯位三態，24h 互動時間軸＋即時開盤狀態，2026–2028 切換日 | 內嵌 `<style>`，沿用 option 講義 token（含深色模式） |
| `ai_custom_chip_models.html` | 自研 AI 晶片的三種模式：全自研／自做架構＋設計服務／共同開發；AI 加速器五層光譜 SVG、七家公司（Google、Amazon、Microsoft、Meta、OpenAI、SpaceX、Apple 對照）速查卡（協助者・用途篩選、確定程度標籤）、自主程度軸、2026-12-22 收盤報價快照（頁內 `CO`、`PX` 陣列） | 內嵌 `<style>`，沿用 option 講義 token（含深色模式） |
| `semiconductor_design_intro.html` | 半導體設計概論：前段六步（規格到網表）、後段七步（網表到投片）流程 SVG 與步驟表、前後段對照、三種自研模式各外包哪一段；由 `ai_custom_chip_models.html` 的前後段一節抽出 | 內嵌 `<style>`，沿用 option 講義 token（含深色模式） |
| `blue_yellow_ladder_lesson.html` | 藍黃梯子講義：藍梯／黃梯兩條 EMA 通道的排列判讀、買點、賣點與止損；QQQ 2026-06-22～12-23 互動圖（頁內 `D` 陣列）、半年逐筆復盤、2000 年至今規則檢驗、與 200 日均線等類似策略比較、可信度限制 | 內嵌 `<style>`，沿用 option 講義 token（含深色模式） |

## 注意

- 新增文章時要同步改三處：本目錄 `index.html`（卡片 + `count`）、站台首頁 `../index.html`（卡片 + `count`）、以及本表。
- 與上層 README 同樣的限制：**public repo**，不放持倉/策略/券商資料。標色用「重點關注」，不要寫「持倉」。
