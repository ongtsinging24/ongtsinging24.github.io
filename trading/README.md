# trading/

交易工具子站，線上位址：<https://ongtsinging24.github.io/trading/>

站台拓樸與發佈流程見上層 [`../README.md`](../README.md)（同一個巢狀 repo，非獨立 repo）。

## 檔案

| 檔案 | 說明 | 樣式 |
| --- | --- | --- |
| `index.html` | 分類頁，卡片列表入口 | 引用 `../assets/style.css` |
| `earnings_calendar/earnings_calendar_q4_2026.html` | 財報與重大事件日曆（2026 年 11 月 – 2027 年 1 月）：美股科技 / 半導體財報日程＋FOMC / 宏觀數據 / OpEx・VIX 到期 / 休市 / 公司事件（台北時間、分重要性）；未來 14 天提醒、每週家數分布、BMO / AMC、已確認 vs 估計；可切換財報／事件並依重點關注 / ETF 重權重篩選。事件資料在頁內 `EV` 陣列 | 內嵌 `<style>`，獨立主題（含深色模式） |
| `divergence_falsified_lesson.html` | 量價背離證偽講義：五篇事件研究總整（頂／底、日／週、動能／量能方向皆零或負；波動結論為分母假象；機制、定義自由度、自檢清單），含互動圖表 | 內嵌 `<style>`，沿用 option 講義 token（含深色模式） |
| `market_hours_tpe.html` | 全球交易時段台北時間對照：MNQ、美股選擇權（含 SPX GTH/curb、0DTE 例外）、美股正股（盤前/盤後/夜盤）、日台韓、歐盤；冬令／夏令／美夏歐冬錯位三態，24h 互動時間軸＋即時開盤狀態，2026–2028 切換日 | 內嵌 `<style>`，沿用 option 講義 token（含深色模式） |
| `blue_yellow_ladder_lesson.html` | 藍黃梯子講義：藍梯／黃梯兩條 EMA 通道的排列判讀、買點、賣點與止損；QQQ 2026-06-22～12-23 互動圖（頁內 `D` 陣列）、半年逐筆復盤、2000 年至今規則檢驗、與 200 日均線等類似策略比較、可信度限制 | 內嵌 `<style>`，沿用 option 講義 token（含深色模式） |
| `roma_concept_guide.html` | ROMA 概念導覽：造市商與 gamma（可拖動示意圖）、五個面向、機構流向、估值區間、合議裁決、實測無效的訊號；附常用指令與 alias | 內嵌 `<style>`（含深色模式） |
| `inst_ops_2026_corrections.html` | 2026 三次修正，機構怎麼做：逐日時間軸（頁內 `D` 陣列）、六個行為、11-20 個案、期貨持倉、三次合看；逐履約價 OI 在頁內 `OI` | 內嵌 `<style>`，沿用 option 講義 token（含深色模式） |

## 注意

- 新增文章時要同步改三處：本目錄 `index.html`（卡片 + `count`）、站台首頁 `../index.html`（卡片 + `count`）、以及本表。
- 與上層 README 同樣的限制：**public repo**，不放持倉/策略/券商資料。標色用「重點關注」，不要寫「持倉」。
