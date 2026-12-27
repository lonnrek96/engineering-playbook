# 工程驗收紀錄

複製本頁，先確認候選版本與受影響流程，再逐項填寫。驗法見[工程驗收清單](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md)，設計取捨見[設計模式](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/design-patterns.md)。

## 驗收範圍

- 變更或需求連結　〔填寫〕
- 候選版本、驗收日期與環境　〔填寫〕
- 受影響的操作、入口、資料及依賴　〔填寫〕
- 必須維持的條件、規格依據及驗法　〔填寫〕
- 合成資料、外部替身與真實整合涵蓋範圍　〔填寫〕

## 逐項判定

狀態選「通過／失敗／未驗／不適用」。每項附上案例編號或審查位置。列為不適用時，填入支持判斷的專案事實。缺測、受阻、結果不明或適用性未確認時，維持未驗並記錄影響。

| 驗收項目 | 狀態 | 案例編號、審查位置或不適用理由 |
| --- | --- | --- |
| [P0-01 冪等性](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p0-01) | 未驗 | 〔填寫〕 |
| [P0-02 原子性](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p0-02) | 未驗 | 〔填寫〕 |
| [P0-03 併發控制](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p0-03) | 未驗 | 〔填寫〕 |
| [P0-04 資料一致性](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p0-04) | 未驗 | 〔填寫〕 |
| [P0-05 資料完整性](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p0-05) | 未驗 | 〔填寫〕 |
| [P0-06 權限隔離](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p0-06) | 未驗 | 〔填寫〕 |
| [P0-07 狀態轉移限制](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p0-07) | 未驗 | 〔填寫〕 |
| [P0-08 失敗時安全關閉](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p0-08) | 未驗 | 〔填寫〕 |
| [P0-09 輸入驗證](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p0-09) | 未驗 | 〔填寫〕 |
| [P0-10 金額精度](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p0-10) | 未驗 | 〔填寫〕 |
| [P1-01 可恢復性](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p1-01) | 未驗 | 〔填寫〕 |
| [P1-02 有限重試](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p1-02) | 未驗 | 〔填寫〕 |
| [P1-03 逾時控制](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p1-03) | 未驗 | 〔填寫〕 |
| [P1-04 故障隔離](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p1-04) | 未驗 | 〔填寫〕 |
| [P1-05 最終一致性](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p1-05) | 未驗 | 〔填寫〕 |
| [P1-06 可觀測性](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p1-06) | 未驗 | 〔填寫〕 |
| [P1-07 可追溯性](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p1-07) | 未驗 | 〔填寫〕 |
| [P1-08 向後相容](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p1-08) | 未驗 | 〔填寫〕 |
| [P1-09 可回復部署](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p1-09) | 未驗 | 〔填寫〕 |
| [P1-10 資源與成本上限](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p1-10) | 未驗 | 〔填寫〕 |
| [P2-01 單一事實來源](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p2-01) | 未驗 | 〔填寫〕 |
| [P2-02 關注點分離](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p2-02) | 未驗 | 〔填寫〕 |
| [P2-03 確定性](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p2-03) | 未驗 | 〔填寫〕 |
| [P2-04 最小權限](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p2-04) | 未驗 | 〔填寫〕 |
| [P2-05 可測試性](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p2-05) | 未驗 | 〔填寫〕 |
| [P2-06 契約相容性](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p2-06) | 未驗 | 〔填寫〕 |
| [P2-07 回歸保護](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p2-07) | 未驗 | 〔填寫〕 |
| [P2-08 優雅降級](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p2-08) | 未驗 | 〔填寫〕 |
| [P2-09 避免過度設計](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p2-09) | 未驗 | 〔填寫〕 |

## 個別案例與證據

每個案例或審查結論複製一列。適用時分開測正常、異常、邊界、併發與復原。P2 須核對實際差異及依賴，行為有變更時加附測試結果。

| 驗收 ID 與案例編號 | 前置條件、輸入與步驟或審查位置 | 預期 | 實際 | 持久化結果 | 外部呼叫次數 | 外部實際生效次數 | 狀態 | 去識別證據 | 證據缺口及影響 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 〔填寫〕 | 〔填寫〕 | 〔填寫〕 | 〔待驗〕 | 〔填寫〕 | 〔填寫〕 | 〔填寫〕 | 未驗 | 〔連結〕 | 〔填寫〕 |

有寫入時讀回最終資料。有外部操作時分別記錄各依賴的預期與觀測次數，並標示資料來自替身或真實整合。只有觀測確定時才填零次。沿用既有證據時，附原始連結及版本、輸入、環境可比對的依據。

### 反例與不適用

- 防重反例可拆為兩個案例。重送同一操作應只生效一次。另送兩筆內容相同、操作識別各自有效的獨立請求，應各生效一次。各自填寫讀回結果、呼叫次數及實際生效次數。
- 不適用理由可寫「此次修改靜態說明頁的文字，受影響入口只有讀取，查核差異後確認未新增寫入或外部操作」，對應 P0-01。若入口是否寫入仍未知，維持未驗。
- 以上案例是填寫示意，請以本次規格決定預期，並以實際執行結果填寫證據。

## 整體判定

- 判定　未驗（通過／失敗／未驗擇一）
- 判定依據　〔列出失敗或未驗 ID、對交付的影響及證據連結〕
- 剩餘風險、負責角色、處理方式與回查條件　〔填寫〕

只有所有適用項通過，且每項不適用都有依據，整體才可判為通過。清單無法核對或適用性未確認時維持未驗。

## 署名與修改

範本來源為 madebyteh (@lonnrek96) 的《Engineering Playbook》[工程驗收紀錄範本][origin]，依 [CC BY 4.0][license] 授權。[手冊入口](https://github.com/lonnrek96/engineering-playbook/blob/main/README.zh-TW.md)

- 改編者　〔填寫〕
- 修改摘要　〔填寫〕

[origin]: https://github.com/lonnrek96/engineering-playbook/blob/main/templates/acceptance-checklist.md
[license]: https://creativecommons.org/licenses/by/4.0/
