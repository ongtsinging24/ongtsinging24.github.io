# option/

期權子站，線上位址：<https://ongtsinging24.github.io/option/>

站台拓樸與發佈流程見上層 [`../README.md`](../README.md)（同一個巢狀 repo，非獨立 repo）。

## 檔案

| 檔案 | 說明 | 樣式 |
| --- | --- | --- |
| `index.html` | 分類頁，卡片列表入口 | 引用 `../assets/style.css` |
| `greeks_dealer_gamma_lesson.html` | 期權教學講義（原 `option_teach_Phase1-2.1.html`）：卷首縮寫與術語表 →權利金組成 → Black-Scholes 直覺 → Delta/Gamma/Vega → Dealer 對沖行為 → 2.2 GEX 的組裝 → 2.3 GEX 曲線與 ZG → 2.4 DN/DR/GR 機械效應 → 2.5 Vanna/Charm → Phase 3 CW/PW、KGS/LVP/HVP/HW、Pin 與 OE、Skew → Phase 4 決策表、150 股情境的四結構到期損益、自檢清單；玩具鏈數字皆 BS 實算；Chart.js CDN | 引用 `../assets/style.css` |
| `fn_risk_pivot_ref.html` | ROMA_SYS 參考卡：FN Risk Pivot vs 傳統 TA S/R | 內嵌 `<style>`，深色獨立主題，不吃站台共用樣式 |
| `put_insurance_lesson.html` | 期權入門：80 put 在股價 90 時算不算保險——自付額/保費比喻、價外 put 的內含 vs 時間價值、履約價取捨；含 Black-Scholes 互動計算器與到期損益圖（Chart.js CDN） | 內嵌 `<style>`，淺色獨立主題，不吃站台共用樣式 |
| `gamma_levels_cross_day_lesson.html` | 參考卡：跨日水位表怎麼讀——HW/KGS/PW/CW/DR/GR/IVR/SkewR 四組判讀順序（SkewR 含水位 vs 轉向、put→call skew 敘事對應）、機械效應與單場噪音、三個五日實例（範例一、SOXX、KLAC）走讀與自檢清單 | 內嵌 `<style>`，淺/深色自動切換，不吃站台共用樣式 |
| `flowpatrol_reading_lesson.html` | 講義：SpotGamma FlowPatrol 怎麼讀——買賣軸（greek 優先、BTO/STO 不可信）、開平倉軸（只有 ΔOI 能定、留倉率、逐 strike OI ladder 補 ΔOI）、聚合層（只看 p9）、AI 文字段的用法；AMZN 10-20 實例走讀、前瞻力實測、官方揭露管道與自檢清單 | 內嵌 `<style>`，淺/深色自動切換，不吃站台共用樣式 |
| `field_notes_price_alerts.html` | 實戰經驗：價格警示與期權水位——推播不是訊號（以 ET 收盤判定、跳空不觸發）、VIX 單日大跌拆解、警示汰換準則、跌破 PW＝超賣該買凸性（機制＋自行回測＋適用邊界）、觸發後檢查順序與自檢清單 | 內嵌 `<style>`（同 flowpatrol 版型），淺/深色自動切換，不吃站台共用樣式 |
| `theta_carry_cost_lesson.html` | 實戰經驗：Long Call 的持有成本——盤前損益估算（Δ 線性 vs BS 全重估、Γ 貢獻、基準價陷阱）、θ 逐部位細算、put-call parity 把 θ 拆成利息＋保險、三把年化量尺與融資買股比較；虛構示範組合（數字皆 BS 實算）＋互動計算器 | 內嵌 `<style>`（同 flowpatrol 版型），淺/深色自動切換，不吃站台共用樣式 |
| `pw_break_convexity_playbook.html` | 實戰經驗：跌破 PW 實操——「破 PW＝超賣，買凸性、不追空」白話操作手冊：不做四件事、要做三件事（續抱 call／BePS 保護／call 價差抄底）、收盤觸發表、S_8 指數 vs 個股操作差異（個股回放：方向無優勢、振幅大，11-07 訂正 −1.69% 舊口徑；官方個股 PW 事件敏感；保護用個股自己的期權）、適用邊界（OOS 轉弱）；TSM 2026-11-05 實例，示範部位虛構 | 內嵌 `<style>`（同 flowpatrol 版型），淺/深色自動切換，不吃站台共用樣式 |
| `vix_drop_vanna_fuel_lesson.html` | 實戰經驗：VIX 急跌是不是空單回補——VIX 下跌三種來源（fixed strike slide／put 平倉／賣 vol）、vanna 回補與造市商姿態前提（官方定義層 short puts vs 影片口述 long puts）、燃料判準用扣極端日 VRP 不用 VIX 水位、38 次 SPX 急跌事件回測「燃料用完＋未收復⇒動能弱」不成立；附 BS vanna 回補計算器與 24 組 CI 森林圖（內嵌 SVG，無外部 JS） | 內嵌 `<style>`（同 flowpatrol 版型），淺/深色自動切換，不吃站台共用樣式 |
| `vixexp_opex_vanna_charm_window.html` | 實戰經驗：第三燃料——VIX 到期＋OPEX 的 vanna／charm 窗口：部位擁擠 vs dealer 回補兩種燃料、vanna／charm 機制與 BS 拆段計算器、窗口時鐘（11-17～12-09）、put-weighted 前提四格、VIX 到期日 249 次配對週三檢定（零方向 edge）、OPEX 後反彈基準（長期無、put-weighted 樣本才有）、ZG 是終點不是起點的分段水位圖、2026-11-18 週可證偽劇本與自檢清單（內嵌 SVG，無外部 JS） | 內嵌 `<style>`（同 flowpatrol 版型），淺/深色自動切換，不吃站台共用樣式 |
| `put_fly_hedge_lesson.html` | 講義：Put Fly 當保護——結構（兩組 BePS 疊加）、到期損益（跌破下翼歸零、不是尾部保護）、短天期的理由與「fly 比 BePS 便宜」只在近價平成立的更正、到期前賺得少（BS 重估）、vega 換號、BWB 變形、主保護＋短天期 fly 分工與自檢清單、S_8 適用情境（SG 2026-11-23：高 skew 時以深價外 put fly 代替裸 put）、S_9 Ratio Calendar（近月重≠保護、遠月重才符合 SG「負 delta＋局部 long vega」，BS 三變形對照）；數字皆 BS 實算，互動計算器（內嵌 SVG，無外部 JS） | 內嵌 `<style>`（同 flowpatrol 版型），淺/深色自動切換，不吃站台共用樣式 |
| `put_posture_vanna_gamma_derivation.html` | 講義：客戶買／賣 put 之後，造市商會怎麼動——put Δ 的三個驅動（IV／時間／價格）與 vanna、charm 在價平附近翻號、兩種姿態（造市商 short／long put）的方向總表、官方「PW 支撐」句的缺口（Γ 永遠跌時賣）、SPX 7,300 的 40K 口量級試算（vanna ≈ Γ 的 1/18）與 2026-11-30 走讀；BS 計算器＋翻號圖（內嵌 SVG，無外部 JS） | 內嵌 `<style>`（同 flowpatrol 版型），淺/深色自動切換，不吃站台共用樣式 |
| `fn_dealer_short_put_expiry_doi_trace.html` | 實戰經驗：FN 2026-12-09 PM「dealer short 36K／35K put @ SPX 7,250／7,300」追查——到期定位（Dec18 月選 AM root；yfinance 鏈只回 SPXW 的漏抓陷阱）、ΔOI（7250P FP oi=＋逐日成交量夾出 12-07 新開 +2,183；7300P V/OI 0.13 ⏸）、字面機制、待補與自檢清單；OI 橫條圖（內嵌 SVG，無外部 JS） | 內嵌 `<style>`（同 flowpatrol 版型），淺/深色自動切換，不吃站台共用樣式 |

## 注意

- `put_insurance_lesson.html` 依賴外部 CDN：Chart.js（cdnjs）與 Google Fonts；離線開啟會退化成無圖表、系統字。
- 新增文章時要同步改三處：本目錄 `index.html`（卡片 + `count`）、站台首頁 `../index.html`（卡片 + `count`）、以及本表。
- 與上層 README 同樣的限制：**public repo**，不放持倉/策略/券商資料。
