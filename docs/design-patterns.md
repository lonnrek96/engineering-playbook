# 設計模式與取捨｜16 個工程領域

[返回手冊](../README.zh-TW.md) · [29 項驗收](engineering-checklist.md) · [過度設計](#overengineering) · [12 個補充觀念](#risks) · [六種任務](#tasks) · [團隊導入](#adoption)

同樣要避免重複下單，什麼情況用資料庫唯一約束就夠了？什麼情況還需要跨服務對帳？先找出失敗會發生在哪一層，再衡量多加一層設計能解決什麼問題。

採用驗收表時，[P2-09 避免過度設計](engineering-checklist.md#p2-09) 必須判定。這裡的設計模式和技術依情境選用。可以從[庫存總覽與共享快取案例](../examples/overengineering.md)練習取捨。

<a name="index"></a>

## 領域索引

[01 軟體設計原則](#domain-01) · [02 GoF 設計模式全表](#domain-02) · [03 系統架構](#domain-03) · [04 前端工程](#domain-04)

[05 UI 與 UX 工程](#domain-05) · [06 Web 網頁工程](#domain-06) · [07 後端工程](#domain-07) · [08 API 工程](#domain-08)

[09 資料庫工程](#domain-09) · [10 資訊安全與隱私](#domain-10) · [11 分散式系統與可靠性](#domain-11) · [12 測試工程](#domain-12)

[13 DevOps 與部署](#domain-13) · [14 可觀測性與維運](#domain-14) · [15 AI 工程](#domain-15) · [16 技術治理](#domain-16)

<a name="overengineering"></a>

## 過度設計怎麼判斷

**[P2-09](engineering-checklist.md#p2-09) 審查示例**　單店訂單若用同一資料庫的交易、條件扣庫與唯一約束就能守住庫存與防重條件，先保留這個方案。若日後確認需要跨服務寫入，再評估補償與對帳成本。若現在已串接外部付款，就必須處理付款結果未知的情況，不能延後。

**過度設計（Overengineering）** 指為尚未證實的需求引入抽象、依賴、設定、服務或維運工作，額外負擔超過可說明的收益。判斷單位是整個生命週期。十行程式若增加一個必須有人維運的服務，也可能很昂貴。多寫交易保護及還原測試，反而可能減少日後救援工作。

| 觀察到的情況 | 先做什麼 | 何時值得加一層 |
|---|---|---|
| POS 只有一家店，擔心未來高流量 | 模組化單體、資料庫交易與條件扣庫存，實測兩筆訂單爭最後一件 | 量到鎖等待、吞吐或部署互相拖累，且調查證明拆分能改善 |
| 目前只有一家金流 | 把供應商欄位與狀態翻譯放在單一邊界，保留查單、防重與對帳 | 第二家契約確定，或同一切換邏輯已散落多處，再引入 Strategy 與工廠 |
| AI 服務偶爾逾時 | 設期限、預算與結果未知狀態，能查詢就先查詢 | 量到可用性不足，替代模型通過品質、資料政策與成本審核後再做切換 |
| 表單只有單頁使用 | 元件管理草稿，伺服器保存正式資料 | 多頁共享、離線編輯或多人修改出現明確需求，再補狀態管理與衝突解決 |
| 列表偶爾慢 | 量查詢計畫、傳輸量、渲染時間，先修查詢或分頁 | 證實重複讀取是瓶頸，且能說清楚失效與過期容忍度，再設共享快取 |
| 下單後寄通知 | 若通知可補寄，先記錄結果與失敗原因 | 不能遺失通知時，從第一版就可靠記錄待送工作，例如用同交易的 Outbox，並驗送達與重送。依量決定是否另設訊息服務 |
| 兩個畫面長得像 | 共用已穩定的欄位與格式，讓不同業務各自演進 | 多次變更都必須同步、規則確由同一方決定，再抽共用元件 |
| 工程規則越寫越多 | 核心入口只放判定方法與連結，案例按任務查閱 | 有重複漏驗紀錄，且能穩定判斷正反例，才加入自動攔截 |

**評估順序**

1. 寫出今天確定的需求、失敗代價、限制與觀察證據。把「以後可能」另列。
2. 提出能守住條件的最小方案，列出必須留下的測試、資料約束與恢復路徑。
3. 比較多一層設計的首次投入、每月維護、供應商依賴、故障處理、切回成本與排擠的功能。沒有報價就註明未知。
4. 區分可逆與難逆決策。資料識別、租戶歸屬、幣別與歷史快照應及早決定。可以日後替換的工具保留一個清楚邊界即可。
5. 寫明「現在做、只預留、以後做」及再次評估的可觀察條件。若移除抽象後沒有需求、測試或風險控制受損，就考慮移除。
6. 把新增的故障模式列入驗收。加快取就驗失效，加佇列就驗重送、積壓與恢復，加服務就驗通訊失敗與相容性。

> [!WARNING]
> **避免設計不足**　KISS、YAGNI 不能拿來省略已知的授權、租戶隔離、輸入驗證、金額精度、交易、防重、資料還原或必要回歸測試。DRY 優先合併相同的業務知識。兩段程式長得像，仍可能因不同理由而改變。沒有固定的檔案數、行數或重複次數能代替判斷。

<a name="domains"></a>

## 16 個工程領域

以下是設計評估目錄。查閱時可以先找手上的功能，例如搜尋「庫存」「快取」「表單」「重送」。把對應的問題和案例轉成專案的驗收條件。

<a name="domain-01"></a>

### 01 軟體設計原則

| 原則 | 審查時問什麼 |
|---|---|
| SOLID · SRP 單一職責 | 計價與寄信能否因不同理由各自修改？ |
| OCP 開放封閉 | 新增已知類型的折扣時，能否沿用已驗證的結算流程？ |
| LSP 里氏替換 | 替換實作後，原本承諾的輸入、結果及失敗語意仍成立嗎？ |
| ISP 介面隔離 | 唯讀查詢者為何需要退款介面？ |
| DIP 依賴反轉 | 計價規則是否直接依賴供應商 SDK 的資料型別？ |
| DRY、SSOT | 同一知識由誰定義？衍生值如何同步？ |
| KISS、YAGNI | 現在移除這層後，哪個已確認的需求會失敗？ |
| SoC、高內聚、低耦合 | 同一業務變更集中在哪裡？會牽動幾個無關模組？ |
| Composition over Inheritance 組合優先 | 是否只為共用幾個方法就引入難以修改的繼承鏈？ |
| Law of Demeter 最少知識、Encapsulation 封裝 | 外部能否跳過領域操作直接改寫深層狀態？ |
| Immutability 不可變性、Explicit Dependencies 明確依賴 | 誰會改掉共享資料？時鐘、亂數和外部服務能否替換？ |
| Fail Fast 快速失敗、Defensive Programming 防禦式設計 | 必要設定無效時能否在副作用開始前報錯？ |
| Principle of Least Astonishment 最小驚訝 | 操作名稱、回傳結果與使用者預期相符嗎？ |
| Design by Contract 契約式設計 | 前置條件、成功保證、失敗後狀態與不變條件能否獨立驗證？ |

<a name="domain-02"></a>

### 02 GoF 設計模式全表

先說明哪個部分經常改變，再找對應模式。若一個函式就能表達需求，保留函式即可。

| 類別 | 模式 | 適用情境與代價 |
|---|---|---|
| 建立 | Singleton 單例 | 行程內共用唯一實例。共享可變狀態會妨礙隔離測試，跨行程也不保證唯一。 |
| 建立 | Factory Method 工廠方法 | 由實作決定建立哪一種物件。單一固定型別可直接建立。 |
| 建立 | Abstract Factory 抽象工廠 | 切換必須互相配套的一組物件，如同一供應商的查單與退款。 |
| 建立 | Builder 建造者 | 分步建立複雜任務，完成前檢查組合是否合法。 |
| 建立 | Prototype 原型 | 用既有物件複製出新物件。模式本身不保證深拷貝。需要隔離的可變子物件須明確複製，修改副本後核對原樣板未變。 |
| 結構 | Adapter 轉接器 | 把金流或 AI 供應商契約翻譯為內部語意，保留無法映射的差異。 |
| 結構 | Bridge 橋接 | 兩個維度可獨立演進，例如報表類型與渲染引擎。 |
| 結構 | Composite 組合 | 對群組與單項套用相同操作，例如分類樹。檢查循環與深度。 |
| 結構 | Decorator 裝飾者 | 疊加追蹤、限額等行為，驗證包裝順序。 |
| 結構 | Facade 外觀 | 給複雜子系統清楚入口，避免所有業務都集中在同一類別。 |
| 結構 | Flyweight 享元 | 大量物件共用不可變部分，先量記憶體再採用。 |
| 結構 | Proxy 代理 | 管理存取、延遲載入或遠端代理，明確傳達延遲與失敗。 |
| 行為 | Strategy 策略 | 依會員或幣別切換計算規則，固定輸入輸出契約。 |
| 行為 | Observer 觀察者 | 狀態改變通知訂閱者。需保障送達時另設持久化機制。 |
| 行為 | Command 命令 | 封裝可排程、記錄的操作。能否撤銷由業務語意決定。 |
| 行為 | State 狀態 | 不同狀態有不同合法操作，簡單流程可先用轉移表。 |
| 行為 | Chain of Responsibility 責任鏈 | 依序處理請求，說清楚何時拒絕、停止或交給下一步。 |
| 行為 | Mediator 中介者 | 協調互相影響的多個元件，限制中介者責任。 |
| 行為 | Memento 備忘錄 | 儲存編輯器狀態供復原，界定容量及敏感資料期限。 |
| 行為 | Template Method 模板方法 | 固定匯入步驟，只允許改寫特定階段，少量差異可用函式組合。 |
| 行為 | Iterator 迭代器 | 隱藏遍歷細節，說明分頁期間資料變更的行為。 |
| 行為 | Visitor 訪問者 | 資料結構穩定但操作常增加，新增節點類型會較昂貴。 |
| 行為 | Interpreter 解譯器 | 規則語法確有需要時限制可用操作，簡單條件先用資料表。 |

<a name="domain-03"></a>

### 03 系統架構

- **Layered Architecture、Modular Monolith**　先按訂單、會員、付款分模組，分開介面、業務、資料存取。單次部署便於回復，仍須管控跨模組直寫。
- **Clean Architecture、Hexagonal Architecture、Ports and Adapters**　核心定義需要的行為，外部資料庫、金流和通知透過轉接器實作。以 Dependency Injection 注入替身。這些概念互有重疊，不需要各做一套資料夾。
- **Domain-Driven Design、Anti-Corruption Layer**　先統一詞彙與責任邊界。例如金流的「完成」不等於廚房的「出餐」。外部狀態在邊界翻譯。
- **Repository、Unit of Work**　需要集中查詢或協調多筆寫入時採用。現有資料層已提供交易能力時，避免逐函式重包。
- **Microservices、Event-Driven Architecture**　獨立擴縮、故障隔離或團隊獨立發版有實證需求時再採用。先寫清楚事件遺失、重送、版本及監控責任。
- **CQRS、Event Sourcing**　讀寫負載差異明顯時分離模型。需要用事件重建狀態時才考慮事件溯源。兩者可以分開採用，須估重播與歷史事件升級成本。
- **API Gateway、BFF**　共用入口集中路由與流量政策。不同終端需要顯著不同的資料聚合時考慮專屬後端，業務授權仍由服務守住。
- **Pipeline**　影片處理可拆成解碼、剪輯、輸出、核驗，每步定義輸入、產物、可重跑條件與錯誤出口。

**審查題**　替換供應商、重跑工作或移除一個非核心依賴時，哪些程式、資料和部署單位必須同步修改？

<a name="domain-04"></a>

### 04 前端工程

| 面向 | 設計與驗法 |
|---|---|
| Component Composition、State Ownership | 定義元件輸入、事件與狀態擁有者。切換項目時草稿不能串到下一筆。 |
| Unidirectional Data Flow、Derived State | 單向更新，合計從明細推導。改數量、刪列、折扣切換後應一致。 |
| Server State Separation、Cache Invalidation | 分開遠端資料、編輯草稿與介面狀態。切換帳號、租戶及寫入後重新核對快取。 |
| Race Condition、Request Cancellation | 快速查 A 再查 B，故意讓 A 晚回。只顯示 B。取消畫面請求後仍須查明已提交交易結果。 |
| Optimistic Update | 模擬伺服器拒絕與後續編輯並存，回復失敗的變更，保留更新的輸入。 |
| Error Boundary、Memory Leak Prevention | 局部錯誤提供恢復入口，反覆進出頁面不累積監聽器、計時器、訂閱或請求。 |
| Debounce、Throttle | 搜尋等待輸入停頓，高頻捲動限制執行頻率。最後一次有效操作不得遺失。 |
| Form Validation、Persistence、Unsaved Changes | 保留可安全保存的欄位，標示錯誤、離開提醒、恢復草稿與成功後清除。敏感欄位另訂限制。 |
| Hydration Consistency | 伺服器與瀏覽器首屏核對日期、語系、資料及登入狀態，避免閃現錯誤資訊。 |
| Lazy Loading、Code Splitting、Virtualization | 量初始下載、互動及長列表成本，延遲非必要資源，驗證鍵盤焦點與搜尋仍可用。 |

**15 種介面狀態**　逐一判斷哪些會出現、使用者能做什麼、資料是否保留、如何回到可用狀態。

| 階段 | 狀態與條件 |
|---|---|
| 進入 | Initial 初始、Loading 載入中、Empty 成功但無資料。載入失敗不能顯示為零筆。 |
| 操作 | Disabled 不可操作並有原因、Submitting 送出中防重、Success 經確認成功。 |
| 非完整結果 | Error 錯誤、Partial Success 部分成功列成功與失敗明細、Stale 舊資料顯示時間。 |
| 連線 | Offline 離線、Timeout 逾時。已送出的操作標示待確認，避免誤導重送。 |
| 身分 | Unauthorized 缺少有效的身分驗證憑證、Forbidden 伺服器理解請求但拒絕執行。登入狀態另查可信的工作階段資料，不能只憑 HTTP 403 推定已登入。 |
| 回復 | Retry 可安全重試、Recovery 恢復後對照伺服器與草稿。 |

<a name="domain-05"></a>

### 05 UI 與 UX 工程

- 建立 Design Tokens 管理字體、間距、色彩、圓角與元件狀態。相同操作的文字、位置、鍵盤行為與結果保持一致。
- 實測手機、平板、桌面、窄視窗、縮放與長文字。檢查軟鍵盤是否擋住主要按鈕、表格橫向捲動及彈窗關閉後的焦點。
- 以鍵盤走完主要流程，核對可見焦點、閱讀順序、語意標籤、對比、螢幕閱讀器提示及不靠顏色傳達的錯誤。
- 送出後給進度與明確結果。可逆操作可提供撤銷。高影響操作先展示對象、數量、後果及確認。失敗保留安全輸入並定位欄位。
- 測 Autofill、貼上、輸入法組字、返回、重新整理、深層連結、分頁切換、動態減量與動畫中斷。確認使用者能不用滑鼠完成核心任務。

<a name="domain-06"></a>

### 06 Web 網頁工程

| 面向 | 需要留下的證據 |
|---|---|
| 相容性 | 依實際受眾列瀏覽器、版本與裝置，分列 Chrome、Safari、Firefox 的實測與模擬。 |
| 效能 | 分開量 LCP 主要內容顯示、INP 互動回應、CLS 版面位移，記裝置、網路、快取狀態及量測方式。若採用 [Core Web Vitals 建議值](https://web.dev/articles/vitals)，行動與桌面分開看實際使用者第 75 百分位，三項分別為 LCP ≤ 2.5 秒、INP ≤ 200 毫秒、CLS ≤ 0.1。實驗室單次量測另列。 |
| 圖片與字型 | 核對合適尺寸、格式、壓縮、預留空間、字型替代。首屏關鍵圖片避免不必要延後。 |
| SEO 與公開邊界 | 公開頁核對標題、描述、Canonical、Sitemap、索引設定、結構化資料與 HTTP 狀態。私人頁面另做真正的存取控制。 |
| 國際化 | 核對多語與回退、貨幣、時區、跨日、日期格式、長字串及換行。 |
| 連線與快取 | 測慢網、斷網、重新連線、舊頁面開著時發版、資源更新及登入狀態切換。 |

<a name="domain-07"></a>

### 07 後端工程

- **業務不變條件與交易邊界**　先寫出必須成立的條件，例如以同幣別計，累計已退金額不得超過原交易依規格可退的總額。本次申請不得超過剩餘可退額，計算時扣除已退及已占用的待退額，避免重複占用。用可信資料重算，透過狀態轉移與資料庫約束守住。測重送、不同請求並行與中途錯誤。
- **例外安全與錯誤分類**　區分輸入錯誤、無權限、版本衝突、暫時故障、永久失敗及結果未知。錯誤回應不洩漏內部資料，異常後釋放鎖、連線及檔案。
- **容量與故障**　依賴設逾時，重試受總期限限制。評估 Rate Limiting、Backpressure、Circuit Breaker、Bulkhead。模擬單一慢服務，核對核心工作仍可完成。
- **背景任務與 Graceful Shutdown**　停止領取新工作，完成或移交在途工作，處理租約過期、取消、失敗佇列、補償與對帳。驗證晚到的舊工作無法覆蓋新狀態。

<a name="domain-08"></a>

### 08 API 工程

- **API Contract、Schema Validation、HTTP Semantics**　明訂方法、狀態碼、欄位型別、必填、缺值與 null 的差異、時間和金額單位。統一錯誤代碼、可重試性與 Request ID。
- **Pagination、Stable Sorting、Filtering**　限制頁面大小和篩選範圍，排序加入唯一決勝欄位。插入或刪除資料後測翻頁，說明是否提供一致快照。
- **Idempotency Key、Conditional Requests**　同操作重送沿用識別。約定鍵所屬的租戶、操作與有效期，同一範圍內同鍵異內容須回報衝突。若以租戶分鍵，測兩家商戶用同鍵各自成功，不能互取結果。更新既有資料另用版本條件避免舊值覆蓋。
- **防重期限（[P0-01](engineering-checklist.md#p0-01)）**　分開列本地、供應商及佇列的期限。假設鍵只保留 24 小時，佇列第 25 小時仍可能重送，測到期前、當下、清除後及最晚重播。即使鍵已失效，也要用原訂單和操作識別查證舊請求。每單限收一次時，換鍵重送已付款訂單也不能再扣款。不能確認就待核，獨立新單仍可成立。24 小時僅為例子，實際依各端契約。
- **Webhook Verification、Ordering**　依供應商契約核對來源與事件，持久化已接受狀態。測合法重播、順序顛倒、處理中斷與缺事件補查。
- **Versioning、Backward Compatibility、Deprecation、Contract Testing**　列消費者、支援期間及淘汰條件。舊客戶端對新版服務、新客戶端對過渡期服務都要核對。

<a name="domain-09"></a>

### 09 資料庫工程

| 主題 | 設計與驗法 |
|---|---|
| ACID | 原子性、一致性、隔離性、持久性分別核對。提交後重啟仍能讀回，交易內的業務條件也須明確定義。 |
| Normalization、Data Ownership | 正規化降低更新異常，明訂哪些模組有權改寫。反正規化要交代同步、修復與權威來源。 |
| Referential Integrity | Foreign Key、Unique、Check、Not Null 各測一個應拒絕案例。含租戶的唯一性與關聯須符合實際範圍。 |
| 型別與歷史 | 用合適的精確數值或最小貨幣單位，保存幣別、時區及歷史商品、稅率、折扣快照。改今天的價格不影響舊單。 |
| 隔離與並行 | 依業務選 Transaction Isolation。用兩個交易交錯檢查髒讀、不可重複讀、幻讀、遺失更新及寫入偏差。以實際資料庫行為判斷。 |
| 鎖與衝突 | Optimistic Locking 驗版本，Pessimistic Locking 按需取得列鎖。統一鎖定順序，測死鎖後整筆安全重試或清楚失敗。 |
| 索引與查詢 | 代表性資料量檢查 Query Plan、複合索引順序、N+1 查詢、游標分頁、批次處理與寫入成本。 |
| Connection Pooling | 量連線池等待、尖峰併發與釋放，確認連線重用不殘留前一租戶的工作階段狀態。 |
| Schema Migration | 從上個支援版本升級。採 Expand-and-Contract 時先加相容結構，保護過渡期的所有寫入，再分批回填與核對增量。切換後等舊讀寫端退出、確認已不需用舊結構回退，才移除。 |
| 歸檔與保留 | 定義 Data Retention、歸檔、刪除、備份留存及 Tenant Isolation。核對舊資料仍可依法定或產品要求取回。 |
| Backup、Restore、PITR | 在隔離環境實際還原，核對指定時間點、筆數、關聯、關鍵金額與登入後可用性，記錄時間及資料缺口。 |

**線上回填（[P1-08](engineering-checklist.md#p1-08)、[P1-09](engineering-checklist.md#p1-09)）**　先定權威欄位及同步方向。可用相容寫入層、資料庫觸發器或變更追補。若仍有舊程式只寫舊欄位，光靠新版雙寫會漏掉更新。能停寫的系統也可驗證停寫與恢復，無須硬做雙寫。

1. 讓回填先讀到 10，再由舊版寫入 11，最後才執行那筆回填。確認過期批次不能蓋掉 11。中斷再續跑，結果仍一致。
2. 另對已回填為 10 的一列，用舊版改成 11。切換前驗證增量追平，切換讀取時仍有同步保護或已封住舊寫入。新版讀回應為 11。保留兩側讀值與版本。
3. 若支援回退，再讓新版寫 12，回退後從舊版讀回 12。不能安全回退時，改驗下方的[復原路徑](#domain-13)。

**併發例**　兩筆不同訂單各買一件，庫存僅一件。使用同步起點觸發兩筆獨立請求。期望只成立一筆，另一筆取得明確缺貨結果，庫存為零。此例的失敗單不得出貨，結案時淨收款為零。分列扣款和退款次數，先扣後退須符合約定，若已扣款就追到撤銷或退款完成，待補償時不可宣告結案。若只重送同一個訂單識別，測到的是防重，仍未證明這個案例成立。

<a name="domain-10"></a>

### 10 資訊安全與隱私

以 [OWASP ASVS](https://asvs.owasp.org/) 作檢核索引，依資料敏感度、使用者權限與系統邊界選控制項。記錄核對版本、責任人及證據，不將閱讀清單當成認證。

| 範圍 | 設計及防禦性驗收 |
|---|---|
| Authentication、Session Management | 身分驗證、失效、登出、撤權與必要的再次確認。用自有測試身分核對生命週期。 |
| Authorization、RBAC、ABAC | 列出角色、資源、動作及情境。前端顯示與後端授權分別核對，[預設拒絕未授權操作](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)。 |
| Least Privilege、Tenant Isolation | 服務、使用者與背景工作分權，查詢、匯出、檔案、快取與日誌都要維持租戶邊界。 |
| Credential、Secrets Management | 秘密由指定儲存管理，規劃輪替與撤銷。前端包、錯誤、範例、測試證據不含秘密。 |
| Encryption at Rest／in Transit | 依資料分類核對儲存、備份、傳輸及金鑰存取政策，採用成熟元件與平台機制。 |
| 輸入與輸出 | 可信邊界做 Schema 驗證，資料庫使用參數化操作，按輸出情境編碼。核對無效輸入不造成寫入。 |
| 瀏覽器安全 | 按實際來源與身分機制配置 Secure Headers、CSP、CORS、CSRF 保護。跨來源政策不能取代應用授權。 |
| 檔案上傳 | 限制類型、大小及處理資源，隔離儲存、存取與預覽，核對失敗清理及下載權限。 |
| Rate Limiting、Secure Defaults、Fail Closed | 限制資源使用，必要設定缺失時停止受保護操作，提供可追查的錯誤。 |
| 依賴與供應鏈 | 記錄套件來源、鎖定版本、更新責任、建置產物來源與回退方案。 |
| Audit Logging、Privacy by Design | 只收必要資料，明訂用途、保留期、讀取及刪除流程。操作可追溯，紀錄去敏並限制存取。 |

<a name="domain-11"></a>

### 11 分散式系統與可靠性

| 問題 | 模式與取捨 | 驗收情境 |
|---|---|---|
| 寫庫成功後通知遺失 | Transactional Outbox 將待送事件與訂單同交易寫入，派送器可能重送，消費端另做防重 | 模擬提交後派送前、派送後標記前中斷。重新派送同一事件，核對未遺漏且業務效果僅一次 |
| 收到重複事件 | Inbox 依消費者及來源範圍內的事件識別防重，完成標記與本地業務寫入同交易提交或有等效保證 | 依實際步驟測提交前後中斷及重送。分兩次寫入時另測兩者之間，有 ACK 時另測已提交但 ACK 尚未送出。核對業務結果與防重依據 |
| 跨服務無法一起提交 | Saga 拆成可追蹤步驟，Compensating Transaction 按業務補償 | 補償也失敗時有明確待處理狀態及人工核對入口 |
| 暫時故障 | Exponential Backoff、Jitter、重試上限及總期限 | 持續失敗會停止，多層重試不相乘失控 |
| 下游持續緩慢 | Circuit Breaker 暫停呼叫，Bulkhead 隔離工作資源 | 依賴恢復後有限探測並恢復服務 |
| 佇列無法消化 | Backpressure、Load Shedding、Dead Letter Queue | 限制積壓與降載，保留關鍵工作，失敗項能安全重放 |
| 工作者失聯 | Lease、Heartbeat、Checkpoint，寫回時核驗當前擁有權 | 租約過期接手後，舊工作者晚到不得覆寫新結果 |
| 狀態暫時不同 | Eventual Consistency 配合版本、補查及對帳 | 驗證收斂期限、超限告警及補救負責人 |
| 快取同時過期 | Cache Aside 配合合併同鍵讀取或錯開到期，降低 Cache Stampede | 模擬熱門鍵失效，量資料庫負載及舊值存續時間 |
| 選配能力失效 | Graceful Degradation 顯示受限資訊 | 保留安全核心流程，不假報成功，恢復時不重做已完成工作 |

**為何還要驗消費端（[P0-01](engineering-checklist.md#p0-01)、[P0-02](engineering-checklist.md#p0-02)）**　若業務紀錄本身的事件識別唯一約束足以防重，無須另設完成標記。假設同一事件要加一點積分。若拆成兩筆交易，先加點再中斷，重送可能變兩點。若先標完成再中斷，重送可能被略過，最後是零點。正確做法須讓同一事件最終只加一點，再送另一個有效事件應累計兩點。已提交但 ACK 遺失時重送，同一事件也只能生效一次。外部扣款無法靠本地交易一起回復，需另依供應商契約防重、查證或對帳。

**付款結果未知時的順序**　保留原操作識別 → 顯示待確認 → 查單或等可信通知 → 對帳並核對金額、幣別、商家及訂單 → 在合法狀態內完成一次轉移。供應商無法查明且不能安全重送時，留下人工處理紀錄。資料庫回滾無法撤回已完成的外部扣款。另測全程收不到通知時，單靠補查在期限內完成對帳，以及逾期仍未知時告警並轉人工。見[六個付款案例](engineering-checklist.md#payments)。

<a name="domain-12"></a>

### 12 測試工程

| 測試 | 要回答的問題 |
|---|---|
| Unit、Property-based | 單一規則與多組輸入都維持不變條件嗎？例如折扣分攤加總是否準確。 |
| Integration、Contract | 真實資料層與模組能協作嗎？提供端與消費端對欄位及錯誤的理解相同嗎？ |
| E2E、Smoke | 能否從實際入口完成核心旅程並讀回結果？發版後哪些基本操作必須立即可用？ |
| Boundary、Negative | 零、空、上下限、錯誤型別與失敗路徑會留下什麼資料？ |
| Regression、Mutation | 舊缺陷是否被案例攔住？故意改錯一條計算規則，測試是否會失敗？ |
| Concurrency、Fault Injection | 用可重現的交錯時序及隔離故障驗證正確性與恢復。 |
| Load、Stress、Soak | 分別看預期流量、超出容量與長時間運作，記吞吐、延遲、錯誤、資源及恢復。 |
| Migration、Recovery | 舊資料能否升級？備份還原後能否實際營運？ |
| Visual Regression、Accessibility、Cross-browser | 對照關鍵畫面，另測鍵盤、輔助技術與支援瀏覽器的真實操作。 |

先定義成功條件，再選成本最低且能證明它的測試。用本機替身驗證外部故障路徑，真實供應商行為另列。取消、跳過、過期、結果不明都要留下缺口。

<a name="domain-13"></a>

### 13 DevOps 與部署

1. **環境與設定**　區分 Development、Staging、Production，核對目標與資料歸屬。設定有型別、必要值與安全預設，Infrastructure as Code 保留變更差異。
2. **CI/CD 與建置**　固定依賴及工具版本，跑靜態檢查、測試與建置，記錄產物版本、來源、設定差異及回復點。
3. **Release Management**　Rolling 需容許新舊版本共存。共存時驗交錯讀寫，有線上回填時另驗[回填與切換](#domain-09)。Blue-Green 需估兩套環境成本，Canary 需具備分流、觀測與停止條件。依風險選用。
4. **Feature Flags**　記預設值、擁有者、關閉路徑與移除期限，測開關兩側及舊資料。
5. **復原策略（[P1-09](engineering-checklist.md#p1-09)）**　一起評估應用、資料結構、背景工作與快取。在隔離環境演練部署中斷，記錄停止條件、決策人與能安全採用的路徑。即使程式能回退，涉及不可逆資料變更時仍須事前驗證資料還原或向前修復與必要的增量補回。
6. **部署授權**　依團隊政策區分測試、預覽與正式環境。先完成必要驗證，確認目標、版本及本次部署許可。不可逆操作另行確認影響範圍與授權。演練不授予部署權限。

| 復原路徑 | 適用時機 | 怎麼驗 |
|---|---|---|
| 版本回退 Rollback | 舊版可安全處理新資料、事件及設定 | 切回舊版，讀取新版剛確認的寫入，驗證舊流程與在途工作可正常完成。 |
| 向前修復 Roll Forward | 舊版已無法安全使用現有資料 | 保留現況，套用修正版，處理尚未完成的工作，核對先前成功的操作未重做。 |
| 資料還原 Restore | 資料受損，需回到可驗證的復原點 | 隔離還原備份，補回必要增量，核對備份後已確認的交易。重播本地紀錄不可再次觸發外部扣款。 |

**共同證據**　演練前後以同一組操作識別讀回已確認的寫入、在途工作、外部效果及核心操作。量測實際資料缺口與服務恢復時間，對照[RPO、RTO](#domain-14)。逐筆核對差異及補救結果。超標列失敗，缺少必要目標或證據列未驗。

<a name="domain-14"></a>

### 14 可觀測性與維運

- **Logging、Metrics、Tracing**　用去敏關聯識別串起請求、佇列與外部事件。日誌說明發生什麼，指標顯示影響範圍，追蹤指出耗時位置。
- **Health Check**　區分程序存活與可接流量。非核心依賴暫停時，避免整組服務反覆重啟。
- **SLI、SLO、Alerting**　先選能反映使用者結果的指標，再訂時間窗與目標。例如「已確認付款但尚未入帳的筆數與最久等待時間」。每個告警附負責人、處理入口及解除條件。
- **RPO、RTO**　RPO 指故障後資料至少須復原到哪個時間點，通常以可容忍的資料損失時間表示。RTO 指中斷後多久內須恢復服務。用同一時間線量測兩者，另核對不能遺失的個別交易。
- **Incident Response、Postmortem**　保留時間線、受影響範圍、暫時措施、原因、復發預防與驗證人。Capacity Planning 依用量趨勢、尖峰與餘量安排調整。

<a name="domain-15"></a>

### 15 AI 工程

| 面向 | 建議驗法 |
|---|---|
| Structured Output、Schema Enforcement | 獨立驗欄位與業務語意。格式正確但金額錯誤仍應停止寫入。 |
| Prompt Versioning、Model Versioning | 記提示、模型、工具與參數版本。變更前後用同一組去敏 Evaluation Dataset 對照。 |
| Grounding、Hallucination Control | 要求關鍵結論有可查來源，資料不足時明列未知。另核對引用是否真的支持主張。 |
| Human in the Loop、Tool Permission | 依工具分開讀、寫、對外發送、付費及不可逆操作。高影響決策保留人工確認。 |
| Prompt Injection Defense、Context Isolation | 外部內容視為資料，不能自行增加權限。不同使用者、租戶與任務的上下文分隔。 |
| Token Budget、Cost Control | 設每次、每任務與重試總上限，記錄用量。成本未知不得當成免費，實際新增費用先確認預算與授權。 |
| Model Fallback | 先驗品質、資料去向、延遲與價格。沒有獲准的替代方案時停止或交人工處理。 |
| Agent Termination、Checkpoint | 設停止條件、無進展上限、取消與恢復點。續跑前查已完成的外部操作，避免再次付費或發送。 |
| Output Provenance、Deterministic Validation | 可追查輸入、模型、工具結果及驗證版本。金額、授權、狀態與配額由可驗證程式最終裁定。 |

<a name="domain-16"></a>

### 16 技術治理

- **技術債與 ADR**　記決策背景、替代方案、選擇、代價、負責人、何時重看。技術債要能說明風險與清理條件。
- **Code Review、Coding Standards、Naming Convention**　先查需求、狀態與失敗路徑，再看命名、介面與重複知識。對照真實差異，不用行數代替品質。
- **Static Analysis、Type Safety、Dependency Management**　固定檢查與依賴版本，例外有理由和期限。型別不能取代外部資料的執行期驗證。
- **Documentation as Code、Dead Code Removal、Refactoring Safety**　規格與行為同步，刪除前核對呼叫者、動態入口與回復路徑。重構前先鎖定舊行為。
- **Backward Compatibility、Deprecation Policy**　列支援窗口、替代入口、受影響使用方及移除條件。
- **License Compliance、Vendor Lock-in、Build Reproducibility**　記依賴授權、匯出格式、遷移與切換成本。乾淨環境重建後核對產物與可接受差異。

<a name="risks"></a>

## 依風險補驗的 12 個觀念

先從實際風險挑選驗法，把結果記在右欄對應的既有編號下。這 12 個觀念供設計和審查時參考，強制項目維持 29 項。具體技術可用能提供相同保證的做法替代。

| 觀念 | 遇到什麼情境，要看什麼結果 | 對應驗收 |
|---|---|---|
| 業務不變條件 Invariant | 一筆款項有兩次退款申請時，交錯執行後，累計已退加已占用待退仍不超過可退總額。 | [P0-03](engineering-checklist.md#p0-03)、[P0-04](engineering-checklist.md#p0-04)、[P0-10](engineering-checklist.md#p0-10) |
| 為故障設計 Design for Failure | 逐步假設工作會中斷。外部已完成、本地尚未確認就重啟，仍能查明原操作並安全續作。 | [P0-02](engineering-checklist.md#p0-02)、[P1-01](engineering-checklist.md#p1-01)、[P1-05](engineering-checklist.md#p1-05) |
| 可逆性 Reversibility | 評估改動前先問哪些資料回不來。切回舊程式後仍須讀回新寫入，演練不可逆變更的資料修復。 | [P1-08](engineering-checklist.md#p1-08)、[P1-09](engineering-checklist.md#p1-09) |
| 故障影響範圍 Blast Radius | 讓一個租戶的非核心工作積壓，同時量另一租戶的結帳延遲與成功率，對照既定服務目標。 | [P1-04](engineering-checklist.md#p1-04)、[P1-10](engineering-checklist.md#p1-10) |
| 資料生命週期 Data Lifecycle | 資料到期後核對主庫、快取、匯出、副本及備份的保留與刪除政策。從備份還原後，已刪資料不應違規重現。 | [P0-05](engineering-checklist.md#p0-05)、[P0-06](engineering-checklist.md#p0-06)、[P1-09](engineering-checklist.md#p1-09) |
| 資料來源與流向 Data Lineage | 報表數字有差異時，沿來源紀錄、轉換版本、彙總及匯出逐步重算，定位第一個不同的值。 | [P0-04](engineering-checklist.md#p0-04)、[P1-07](engineering-checklist.md#p1-07)、[P2-01](engineering-checklist.md#p2-01) |
| 時間語意 Time Semantics | 區分事件發生時間、收到時間、業務時區和期限是否含端點。固定時鐘，測跨日、倒序及期限前後。 | [P0-07](engineering-checklist.md#p0-07)、[P1-03](engineering-checklist.md#p1-03)、[P2-03](engineering-checklist.md#p2-03) |
| 重試預算 Retry Budget | 客戶端、服務與佇列都有重試時，讓下游持續失敗。以同一操作統計全程嘗試次數、耗時與成本，驗達限會停。 | [P1-02](engineering-checklist.md#p1-02)、[P1-03](engineering-checklist.md#p1-03)、[P1-10](engineering-checklist.md#p1-10) |
| 取消安全 Cancellation Safety | 分別在提交前後取消。未提交的變更依契約中止並釋放資源，已提交的結果仍可查證，重試同一操作不得再次生效，獨立合法新操作依契約處理。 | [P0-01](engineering-checklist.md#p0-01)、[P1-01](engineering-checklist.md#p1-01)、[P1-03](engineering-checklist.md#p1-03) |
| 防止舊持有者寫回 Fencing Token | 租約交接時發出遞增序號。寫入端接受第 8 代後，須能原子地拒絕晚到的第 7 代寫入，核對資料未被覆蓋。 | [P0-03](engineering-checklist.md#p0-03)、[P1-01](engineering-checklist.md#p1-01) |
| 結構演進 Schema Evolution | 新舊資料表或事件格式共存時，讓兩版讀寫端交錯作業。核對舊欄位、預設值、回填及淘汰條件。 | [P1-08](engineering-checklist.md#p1-08)、[P1-09](engineering-checklist.md#p1-09)、[P2-06](engineering-checklist.md#p2-06) |
| 複雜度評估 | 每多一層服務、設定或抽象，指出它保住哪個已確認的需求。拿掉後仍滿足驗收時，評估省去的維護與復原成本。 | [P2-09](engineering-checklist.md#p2-09) |

<a name="tasks"></a>

## 六種任務怎麼選規則

每次先判定 29 項。點選領域編號可直接查看設計與驗法。

- **品牌形象網站**　[04](#domain-04)、[05](#domain-05)、[06](#domain-06)、[10](#domain-10)、[12](#domain-12)。核對圖片失效、窄螢幕、鍵盤操作與搜尋索引。聯絡表單若會寫入或寄信，加查 [07](#domain-07)、[08](#domain-08) 與 [P0-01](engineering-checklist.md#p0-01)，驗伺服器能防重送。
- **POS 結帳**　[04](#domain-04)、[07](#domain-07)、[08](#domain-08)、[09](#domain-09)、[10](#domain-10)、[11](#domain-11)、[12](#domain-12)、[14](#domain-14)。防重和爭庫存分開測，另核對金額、退款、歷史快照。
- **AI 客服**　[07](#domain-07)、[08](#domain-08)、[10](#domain-10)、[11](#domain-11)、[14](#domain-14)、[15](#domain-15)。核對跨租戶、來源不足、成本上限、人工接手與停止條件。
- **資料庫遷移**　[09](#domain-09)、[10](#domain-10)、[12](#domain-12)、[13](#domain-13)、[14](#domain-14)。測舊版本升級、並行寫入、回填、中斷續跑、回復及實際還原。
- **新增會員登入**　[04](#domain-04)、[05](#domain-05)、[06](#domain-06)、[07](#domain-07)、[08](#domain-08)、[10](#domain-10)、[12](#domain-12)。核對登出撤權、返回舊頁、切換帳號、快取及無障礙。
- **新增金流**　[02](#domain-02)、[03](#domain-03)、[07](#domain-07)、[08](#domain-08)、[09](#domain-09)、[10](#domain-10)、[11](#domain-11)、[12](#domain-12)、[13](#domain-13)、[14](#domain-14)。測付款結果未知、亂序或缺失通知、查單、對帳、補償與人工例外。

<a name="adoption"></a>

## 四級分類與治理路線

| 建議標記 | 用法 |
|---|---|
| MUST | 適用就須達標。採用本手冊時，29 項都須判定適用性。 |
| SHOULD | 預設採用，偏離時說明理由、代價及替代控制。 |
| CONDITIONAL | 先寫出觸發條件。觸發後必驗，例如使用快取就驗失效。 |
| REFERENCE | 候選模式，需能說明引入後改善哪個問題。 |

P0／P1／P2 描述要檢查的風險與驗法。四級分類供專案擴充時選用。條件式規則依手冊或專案明訂的情境觸發。不能把既有 P2 改列選讀。

| 路線 | 首次投入與維護 | 依賴、故障與改選條件 |
|---|---|---|
| A 工程知識庫 | 整理模式與案例，維護手冊和索引 | 查閱成本低，可能漏讀。重複漏驗時加入 B 的證據要求。 |
| B 工程驗收制度 | 建立適用判斷、測試及審查證據，持續校準案例 | 先處理重要且反覆出現的風險。相同證據可合併，避免每次抄寫整本手冊。 |
| C 自動化工程治理 | 在持續整合（CI）中執行可重跑的檢查，維護環境及反例 | 先觀察誤判，再將穩定檢查設為攔截。工具故障列未驗，保留人工複核與復原方式。 |

**建議順序**　可先查閱 A，再把 29 項驗收表帶進日常審查。沿用 B 的紀錄，充實專項案例與證據，再挑機械可判斷的項目走 C。架構是否過度、業務條件是否恰當仍需審查。新增工具或付費資源前另估一次性與經常性成本，先比較既有本機測試的能力。

<a name="references"></a>

## 技術資料來源

- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) · [Core Web Vitals](https://web.dev/articles/vitals) · [OWASP ASVS](https://asvs.owasp.org/) · [Microsoft 架構模式目錄](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- 請求與資料複製語意見 [RFC 9110 §15.5.4](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.4)、[MDN 淺拷貝](https://developer.mozilla.org/en-US/docs/Glossary/Shallow_copy)。不同服務的防重期限和參數比對方式須分別確認，可參考 [Stripe 的冪等請求](https://docs.stripe.com/api/idempotent_requests)。
- 訊息可靠性見 [AWS 交易式 Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)、[Microsoft 冪等消費者](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)。資料遷移見 [GitLab 無停機遷移實例](https://docs.gitlab.com/development/database/avoiding_downtime_in_migrations/)。
- 重試與分散式寫入見 [Google SRE 過載處理](https://sre.google/sre-book/handling-overload/)、[Martin Kleppmann 對 Fencing Token 的說明](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)。復原目標見 [AWS RPO 與 RTO](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_objective_defined_recovery.html)。

[回到領域索引](#index) · [填寫驗收表](../templates/acceptance-checklist.md) · [署名與授權](../README.zh-TW.md#license)
