# 馬成軍（Michael Ma）

**資深後端工程師 · 13 年研發經驗 · 高並發交易系統 / 分散式架構**

mikeah2011@gmail.com ｜ +86 REDACTED ｜ 上海
GitHub: [github.com/mikeah2011](https://github.com/mikeah2011) ｜ 領英: [linkedin.com/in/michael-ma-923223116](https://www.linkedin.com/in/michael-ma-923223116/) ｜ 技術部落格: [mikeah2011.github.io](https://mikeah2011.github.io)

---

## 個人簡介

13 年後端研發經驗，專注**高並發電商交易系統**與**分散式架構**，橫跨 OTA / 電商 / MarTech 三個業務場景。擅長在真實生產壓力下做架構決策：搶救過大規模線上故障，也獨立完成過從熔斷器設計到吞吐量 17 倍提升的效能優化。

**13 年** — 後端研發 · OTA / 電商 / MarTech  
**¥100 億** — Apple 中國經銷商平台 5 個月 GMV  
**17.5 倍** — H5 介面吞吐提升（200 → 3500 TPS）  
**25s → 2s** — 大型促銷故障搶救後關鍵 API p99  
**200%** — 悠途OTA聯盟業務年增長  
**70%↓** — 聯盟平台 API 延遲優化（120ms → 35ms）

- **交易系統縱深**：以首要貢獻者身分主導悠途OTA聯盟行銷平台（業務年增長 200%），並負責 B2C 主幹線核心交易鏈路，橫跨訂單、支付回調、票券架構
- **高並發與穩定性**：主導大規模故障搶救（關鍵 API p99 25s+ → <2s，5xx 穩定 <0.01%）；Apple 中國經銷商平台 H5 介面吞吐量提升 17.5 倍，壓測調校達 12K TPS
- **跨團隊技術影響力**：主筆 7 份 SA/SD 推動 B2C/Order/MKT/Member 四個服務團隊一次對齊；建立「BFF 層版本相容 + App 漸進升級」標準解法被團隊沿用；擔任聯盟平台 Code Owner 與 PR 把關人

---

## 核心技能

| 領域 | 技能 |
|------|------|
| 語言與框架 | PHP（8 年+）、TypeScript / Node.js、Go（基礎）、Python（可讀）；Laravel / Hyperf、Vue |
| 資料與中介軟體 | MySQL、PostgreSQL、Redis、Elasticsearch、Google BigQuery、RabbitMQ、Kafka |
| 雲原生與維運 | Docker、Kubernetes、AWS Lambda / GCP Cloud Run、GitHub Actions、Prometheus / Grafana / Kibana；CI 門禁、MR 評審與發佈治理 |
| 架構與業務 | 微服務與 BFF 分層、RabbitMQ 事件驅動、Redis 熔斷器與雙層 Kill Switch、多級快取與 Cache Key 治理；聯盟分潤結算、訂單交易鏈路、動態定價；跨境支付（PayPal / 錢海 Ocean、託管收銀台、原路退款） |
| AI 工程（延伸） | Claude API 生產化落地、多 AI Agent 編排與收斂 |

---

## 工作經歷

### 杭州世贊科技有限公司 — 技術專家 / 研發負責人（資訊部）
**2026.11 – 至今 ｜ 上海**

跨境文創客製與柔性製造企業（杭州總部、義烏工廠；Shopify DTC 獨立站與 B2B 分銷並行）。負責資訊部研發團隊的技術方向、交付節奏與工程治理。

**1) 平台代收與交易平台（2026.11 – 至今）**
- 主導平台代收（公域店）收款上線：PayPal Hosted + 錢海 Ocean（Google Pay / Apple Pay / 信用卡）雙通道與原路退款，API / Admin / Business / C 端四端同步改造；以單一開關控制灰度、回滾與沙箱切換，配套商戶終端登記、資料庫遷移與冒煙清單，支撐 USD 獨立站訂單

**2) 研發流程與穩定性**
- **企微 × 禪道**：主導工單/需求系統選型與自建整合，打通企微智慧表格需求入口、群機器人通知與自研 SSO（企微靜默 / 外部掃碼 / 密碼兜底三態），完成 899 項歷史工作項遷移並 100% 核對，網域切換平滑過渡
- **生產穩定性**：定位並止血一次生產 CPU 打滿事故——ORM 最低價聚合（whereHas + 雙層 MIN 子查詢）疊加 PHP-FPM 高並發形成正回饋；透過移除關聯過濾、收緊 worker 池與停用高頻定時任務恢復，並推動冗餘最低價與索引治理

**3) 工程治理與交付**
- 完成 19 個主專案、2 萬+ 次提交的研發資產盤點，輸出 CI 門禁、MR 評審底線與關鍵模組第二負責人計畫；推動治理項進入日常發佈流程，降低對單點人員的依賴

---

### 悠途OTA — 資深後端工程師
**2022.11 – 2026.08 ｜ 上海**

全球領先的旅遊體驗預訂平台（涵蓋 50+ 國家/地區）。近四年歷任聯盟行銷平台負責人、B2C 主幹線核心後端，2026 H2 主要負責售前 CVR 增轉的技術實現與監控看板建置（約 80% 精力），同步收尾並交接 B2C 核心鏈路（約 20% 精力）。

**1) 售前 CVR 增轉專案組（2026 H2）**
- 主導售前鏈路（商品頁 → 購物車 → 訂購頁）全端效能優化，以「CVR 1.2% → 1.8%（+50%）」為技術目標；建置 CVR 健康監控看板，量化每次優化的實際效果

**2) B2C 核心交易鏈路（2025.02 – 2026.08）**
- **USJ（大阪環球影城）訂單改期**：跨 B2C / Order / MKT / Member 四大服務改造，主筆 7 份 SA/SD；提出「權益繼承、條件重審」原則，將散亂的優惠券／點數重驗規則整理為可稽核決策表；重構金額試算器與訂單狀態機，確保公司 TOP 級票券供應商續約
- **大規模故障搶救**：定位微服務相依拖垮 PHP-FPM worker 池的根因，7 天內完成 P0+P1 強化（逾時優化、例外兜底、Redis 輕量熔斷器、雙層 Feature Flag / Kill Switch）——cart/validate API p99 由 25s+ 降至 <2s，根治 iOS 下單白屏，此後 5xx 錯誤率連續多週 <0.01%
- **票券／Tour 商品架構升級**：主導方案分組、組合商品、OpenDate 月曆下放等專案，獨立完成 SA/SD → Mock → API → 單元測試 → 文件全流程；建立「BFF 層版本相容 + App 漸進升級」標準解法，修復 15+ 跨端差異情境

**3) 聯盟行銷平台（2022.11 – 2025.03）**
- 以首要貢獻者身分主導 affiliate-service（提交占比過半）與 affiliate-api 兩大核心服務，擔任 Code Owner 與 PR 把關；串接 Google Things To Do 官方通路及 ShopBack、亞洲萬里通、Naver Shopping 等 10+ 異業通路，推動聯盟業務年增長 200%
- 設計**分潤結算系統**：分潤規則引擎、月度結算與重跑能力、BigQuery 資料歸因；以 RabbitMQ 事件驅動打通訂單／商品資料流
- 效能與可觀測性：多級快取與統一 Cache Key 管理、慢查詢治理、聯盟訂單監控與 Slack 圖文日報，API 延遲降低約 70%（120ms → 35ms）

---

### 商派雲起軟體（Shopex） — 技術專家
**2017.12 – 2022.10 ｜ 上海**

國內頭部電商與 B2B MarTech/SCRM 行銷自動化 SaaS 服務商。負責行銷自動化微服務矩陣的後端研發（Laravel/Yii2/YAF，10+ 服務），並主導高並發效能優化與系統穩定性保障。

- **Apple 中國經銷商平台**（該平台上線 5 個月 GMV 超 ¥100 億）：本人主責預售、交易、支付回調、配送出貨核心鏈路的架構設計與實作，並負責發版與伺服器維運；串接順豐、寶尊 OMS 等 15+ 支付／物流系統，服務 3500+ 零售門市、25 萬+ DAU
- 高效能優惠券系統獲公司**金番茄獎**；H5 介面吞吐量提升 17.5 倍（200 → 3500 TPS），壓測調校（NGINX 快取 + TSung）達 12K TPS
- 主責**行銷埋點追蹤服務**：全通路行為蒐集與內容行銷歸因，行銷自動化核心資料來源
- 主力參與前後端分離改造（v2）與舊架構維護（合計 300+ 次提交），並橫向涵蓋 EDM、簡訊閘道（以 go-zero 建構，日發送量 100 萬+）、問卷、名單開發、企業微信等 8+ 微服務的迭代與穩定性

---

### 遠豐科技集團 — 全端開發工程師
**2013.06 – 2017.12 ｜ 上海**

電商 SaaS 服務商。全端負責多商戶電商平台、IM 系統與快取層的開發與最佳化。

- 開發多商戶 SaaS 電商平台（支撐 1 萬+ 商家），支援 10 國語言（Google／有道翻譯 API 混合流程，翻譯成本降低 70%）
- 資料匯出從 OOM 失敗優化至 1000 萬列 / 10 分鐘
- 以網易雲信建構 IM 系統（日訊息量 200 萬+）；設計 Redis 快取層，資料庫負載降低 60%

---

## 開源與個人專案

- **Maestro**（TypeScript CLI，MIT 開源）：多 AI 審查機器人收斂層，編排 CodeRabbit / Copilot / Codex / Gemini，涵蓋分類 → 去重 → 修復 → 回帖 → 收斂監控全流程；已開源至 [github.com/mikeah2011/maestro](https://github.com/mikeah2011/maestro)，發佈 npm 套件 @mikeah2011/maestro，含 78 頁 Wiki 文件
- **aimeter**（Python，個人專案）：本地 AI 編程工具用量與成本計量——讀取 Claude Code / Codex CLI / Hermes 既有日誌，按呼叫去重、只存計數，按官方價目估算成本，解決多工具並存時的用量黑箱與預算失控問題
- **Product Engineer 技術作品頁**：以 Maestro 為例的公開技術說明，含多機器人收斂/去重的架構圖與流程圖，展示問題定位、方案取捨與 AI 開發實務（[mikeah2011.github.io/interview/product-engineer.html](https://mikeah2011.github.io/interview/product-engineer.html)）
- **SwaggerNotes**（PHP/Laravel 擴充套件，100% 獨立開發）：自動產生 Swagger 註解並輸出 OpenAPI 介面檔；已發布至 Packagist，累計下載 2.6k+
- **knuckleswtf/scribe**（2.3k ⭐ Laravel API 文件產生器）：2 個 PR 已合併進主線，列名於官方貢獻者
- **技術部落格**：1300+ 篇技術文章，涵蓋 PHP／架構／資料庫／AI 工程，至今仍在更新

---

## 榮譽獎項

- 悠途OTA年度優秀員工（2023、2024 連續兩屆）
- Shopex 金番茄獎（2020）
- 遠豐科技「技術之星」（2016）
