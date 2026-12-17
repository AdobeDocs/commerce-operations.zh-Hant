---
title: 使用Commerce升級工具組
description: 評估相容性、規劃及分析升級躍點、執行核准的變更，以及使用Commerce Upgrade Toolkit準備部署Runbook。
feature: Upgrade
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 2acc001f3a65ff45dc083b284e7089ee47344533
workflow-type: tm+mt
source-wordcount: '2134'
ht-degree: 0%
---
# 使用情況和升級工作流程

完成安裝後，請在程式碼代理程式中開啟Commerce專案根目錄。 這是包含`composer.json`和`bin/magento`的目錄。 在代理程式聊天中（而不是在終端機中）執行slash命令。 目前的代理程式工作階段會協調工作流程，因此您不需要選取自訂代理。

工具組提供下列三個指令：

- `/upgrade-hop`執行唯讀階段（評估、計畫和分析）。
- `/upgrade-hop-execute`套用核准的變更並準備部署。
- `/upgrade-help`個您所在的報告。

躍點是指從一個Commerce版本升級至下一個版本。

從`/upgrade-hop`開始。 分別檢閱和核准每個躍點，而不是將命令視為要執行而不檢閱的指令碼。

## 命令參考

以您所檢閱的目標版本取代`<version>`。 請勿按字面輸入角括弧或預留位置。 方括弧會標示選用的引數。

| 命令 | 用途 |
| --- | --- |
| `/upgrade-hop [version] [--require component=minimum]` | 每個回合執行一個唯讀階段： **評估**，然後&#x200B;**計畫**，然後&#x200B;**分析**。 裸回合會開始下一個階段並停止。 它會要求您提供版本和目標或建議版本。 使用`--require mariadb=10.6`尋找符合服務需求的最低版本。 |
| `/upgrade-hop-execute [version]` | 針對單一躍點套用個別核准的變更，並具有驗證和安全閘道。 使用`--task=ID`選取工作或使用`--chunk=N`在區塊繼續。 每個躍點完成之後，其&#x200B;**部署**&#x200B;階段會產生整備檢查以及人力操作的Runbook。 它不會部署。 |
| `/upgrade-help [topic]` | 唯讀指南。 顯示您的升級狀態、確切的下一個命令，並回答操作方法問題，例如`/upgrade-help approvals`或`/upgrade-help uct`。 |

空的`/upgrade-hop`絕不會將一個階段推進到下一個階段，而且`/upgrade-hop-execute`絕不會未經您的確認而開始變更程式碼。 如果您不確定要執行的專案，請使用`/upgrade-help`。

## 升級工作流程

![升級工作流程圖表顯示「評估」、「計畫」、「分析」、「核准」、「執行」和「部署」階段。](../../assets/upgrade-guide/commerce-upgrade-toolkit-workflow.svg)

1. **評估。** 執行`/upgrade-hop`。 確認本機或開發專案和環境、您的版本以及目標版本。

   此工具組會產生唯讀的HTML相容性評估，評估每個區域&#x200B;**高**、**Medium**&#x200B;或&#x200B;**小**&#x200B;複雜性。

1. **計畫。** 再次執行`/upgrade-hop`。

   工具組會將評估轉換為排序的工作清單，並寫入升級狀態。 Planning不授權變更應用程式程式碼或相依性。

1. **分析。** 再次執行`/upgrade-hop`。

   工具組收集[升級相容性工具(UCT)](../upgrade-compatibility-tool/overview.md)發現並產生前置躍點報告。 當證據仍相符時，它會重複使用評估掃描。

1. **檢閱並核准**&#x200B;前置躍點報告，並解決任何封鎖程式。

   然後核准您想要工具組進行的每項變更。 封鎖程式包括遺漏的掃描結果，以及工具組所保留以供檢閱的隔離發現專案。 如需說明，請參閱[疑難排解Commerce升級工具組](troubleshooting.md)。 報告或工作清單不會核准變更。

1. **執行並驗證。** 執行`/upgrade-hop-execute`。 確認您有目前的備份，並在工具組進行變更前核准變更。

   在每項工作之後重新執行`/upgrade-hop-execute`，直到工具組報告躍點已完成。 工具組會依相依性順序執行每個呼叫一個可執行的任務，並驗證每個任務群組和完成的躍點。

1. **如有需要，請重複。**

   如果工具組無法直接升級至您的目標版本，則建議使用中繼版本。 確認中間版本，然後完成該躍點的「透過執行進行評估」與「驗證」階段。 當躍點完成時，請再次執行`/upgrade-hop`。 工具組會在「評估」階段開始新的步驟，並針對您的原始目標版本進行目標設定。 重複此步驟，直到工具組報告您的專案為目標版本。 然後繼續部署。

1. **部署。** 在您完成所有計畫的躍點並解析或核准所有延遲的專案後，請執行`/upgrade-hop-execute`。

   此工具組會檢查部署整備程度，並建立部署Runbook。 它不會部署您的專案。 您核准並執行部署。

>[!NOTE]
>
>在每個躍點之前備份您的本機資料庫和`app/etc/env.php`檔案，包括加密金鑰。 將備份保留在公開報告和原始檔控制之外。 生產部署、基礎架構變更和加密金鑰操作仍由人為控制。

## 評估涵蓋範圍

「評估」階段是唯讀的。 它會評估：

- **Adobe Commerce核心與平台** — 從專案的鎖定檔讀取已安裝的版本。 工具組會建議目標，但您不選取目標。
- **服務和PHP** — 目標發行版本所需的服務版本和PHP版本。
- **協力廠商擴充功能** — 每個擴充功能都是透過Composer針對目標PHP平台來解析。 報告顯示三個不同的欄： **Composer解析度、Adobe Commerce (UCT)相容性和PHP (PHPStan)相容性**
- **修補程式和自訂專案** — 會針對順行目標版本樹狀結構檢查修補程式。

評定會執行一個`--ignore-current-version-compatibility-issues`的UCT掃描。 如果安裝的UCT不支援該選項，工具組會改為執行基準線與目標掃描配對。

某些評定步驟只會寫入`var/commerce-upgrade/`目錄，並停止以核準確切的命令。 檢視[可能要求您核准](#approvals-you-may-be-asked-for)。

## 範例：評估、計畫、分析和執行

在代理程式聊天中，從以下開始：

```text
/upgrade-hop
```

回答您的版本和目標提示，並檢閱評估報告。 假設您選擇`2.4.9`作為目標。 再次執行`/upgrade-hop`以建立工作清單，並再次進行分析：

```text
/upgrade-hop 2.4.9
```

此版本僅供說明用途，並非適用於每個專案的建議。 選擇您目前實際版本、環境、相依性和已稽核評估所支援的版本。

檢閱跳躍前報表並解決任何封鎖程式，然後執行下列命令。 出現提示時，請先檢閱並核准每個確切的變更，再由工具組加以套用：

```text
/upgrade-hop-execute 2.4.9
```

在稍後的執行中，版本是選用的。 如果驗證失敗，請保持躍點不完整，解決失敗，並透過執行閘道繼續。 不要略過前面。

## 使用自然語言提示

您可以透過在代理程式聊天中描述您想要的內容，來推動整個升級。 GitHub Copilot會從簡單語言中選取相符的技能。 在Claude程式碼中，slash指令是最可靠的觸發程式。 如果純語言請求無法啟動工作流程，請使用它。

每個核准門仍然適用。 純語言要求是&#x200B;**不是**&#x200B;核准。 備份、確切的變更、金鑰輪換以及生產部署仍需人工確認。 絕對不要在提示中包含認證、金鑰或權杖。

在第一個訊息中完整顯示代理程式。 您提供的每個答案都是代理程式不必停下來詢問的問題：

```text
Assess upgrading this project to Adobe Commerce 2.4.9.
It is Adobe Commerce on cloud infrastructure, a local development checkout with no production access.
Read source only through the toolkit's controlled reader and never open auth.json, .env files,
env.php, or keys. If something cannot be read that way, mark it not assessed and keep going.
Run UCT in the project container if it is available. If it is missing, tell me the exact install
step and I will approve it.
```

如果您不確定目標，請要求建議：「我想升級但不知道是哪個版本。 推薦一個。」

### 樸素語言的歷程

依序依照階段進行。 每個提示都是範例。 使用您自己的措辭，並將`2.4.9`取代為您的目標版本。

| 階段 | 範例提示 | 工具組的功能 | 您所做的工作 |
| --- | --- | --- | --- |
| 評估 | `Assess upgrading to 2.4.9.` | `/upgrade-hop`會建立相容性、服務、協力廠商模組和修補程式的唯讀HTML評估。 | 如果代理程式要求，請確認您的版本和目標版本。 |
| 計畫 | `The assessment looks right. Build the task list.` | `/upgrade-hop`會從評定建立排序的工作清單。 這不會授權任何專案。 | 檢閱清單。 |
| 分析 | `Continue with the upgrade.` | `/upgrade-hop`執行UCT分析，然後停止。 | 檢閱發現。 |
| 執行 | `The analysis looks good. Start the next task.` | `/upgrade-hop-execute`會執行預先執行檢查，然後一次執行一個工作。 | 確認您的備份，並核准每個確切變更。 |
| 繼續 | `Continue with the next task.` | `/upgrade-hop-execute`執行下一個可執行的任務。 | 核准每項確切變更。 |
| 部署 | `Everything is fixed. Prepare the deployment runbook.` | `/upgrade-hop-execute`會執行整備檢查並寫入Runbook。 不會部署任何專案。 | 自行執行Runbook。 |

在任何時候，您都可以詢問狀態或答案，而不需變更任何專案：

| 範例提示 | 發生什麼情況 |
| --- | --- |
| `Where do things stand, and what should I do next?` | `/upgrade-help`會顯示唯讀狀態以及確切的下一步。 |
| `Which third-party modules and patches will cause problems?` | 代理程式會從評估報告中回答。 沒有任何專案執行。 |

### 您可以詢問的其他事項

| 範例提示 | 開始的內容 |
| --- | --- |
| `Upgrade straight to 2.4.9. Tell me if that is not possible.` | 直接路徑。 只有在路徑遭到封鎖或目標已取消發佈時，代理程式才會詢問一次，並附上證據。 |
| `Our MariaDB is too old. What is the smallest upgrade that gets us to 10.6 or later?` | `/upgrade-hop --require mariadb=10.6` |
| `How do I approve a sensitive change?` | `/upgrade-help approvals` |
| `How do I set up UCT?` | `/upgrade-help uct` |

### 代理程式停止詢問時

僅以決定回覆。 例如，如果代理程式詢問如何讀取來源檔案：

```text
Use the controlled reader for reviewed source paths, no secrets. Mark anything unreadable as not
assessed and continue.
```

指出專案是本機執行個體時，會告訴代理程式沒有生產存取權，但不會取代已驗證的讀取排除專案，因此工具組仍然可以詢問。 報表中會顯示無法完成的步驟為&#x200B;**未評估**、**未知**&#x200B;或&#x200B;**已封鎖**。 不會回報為通過。

## 可能會要求您核准的專案

工具組會在敏感步驟之前停止進行核准。 您核準確切的命令或每次都變更。

| 停止 | 原因 | 如果您拒絕 |
| --- | --- | --- |
| 例行執行通知 | 識別執行的本機或開發執行個體、版本配對和常式命令。 不需要回應。 | 不適用。 如果工具組偵測到生產訊號，就會停止。 需要個別核准的動作會維持封鎖狀態，直到核准為止。 |
| 安裝UCT （僅在遺失時） | 在`var/commerce-upgrade/uct-standalone`中安裝獨立復本。 代理程式會接著檢查安裝。 | 暫停或繼續不完整，UCT顯示為&#x200B;**未評估**。 |
| 修補旱作樹 | 執行兩個Composer命令，以建置立即傳送的目標版本樹狀結構。 | 修補程式資料列保持&#x200B;**未評估**。 |
| 協力廠商解析 | 針對目標PHP平台執行Composer解析。 | 協力廠商撰寫器資料行仍為&#x200B;**未評估**。 |
| php相容性工具 | 僅在`var/commerce-upgrade/tools/phpstan/`中安裝PHPStan。 專案撰寫器檔案未變更。 | PHP相容性保持為&#x200B;**未評估**。 |
| 確切的變更 | 每個提議的變更都會個別核准。 | 不會套用變更。 |
| 敏感變更 | 安全性敏感程式碼需要型別化核准。 請參閱下列段落。 | 已封鎖變更。 |

在第一次執行之前安裝UCT一次，之後執行時該停止會消失。

如需敏感變更，請在您自己的終端機中執行核准命令（如提示中所示），然後輸入完整的片語`APPROVE`，後面接著它顯示的12個字元代碼，例如`APPROVE 3fa9c0b17d2e`。 僅輸入`APPROVE`被拒絕。 執行`/upgrade-help approvals`以取得確切步驟。

受控制的讀取器封鎖已知的認證路徑，包括`auth.json`、`.env`個檔案和`env.php`。 其排除專案不適用於原生代理程式工具或殼層命令。 在使用原生檔案工具之前，請使用檢閱過的無密碼快照並驗證主機讀取排除專案。 請參閱升級工具組GitHub來源存放庫中的[工具組安全性指引](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md)。 將備份參考記錄為存放庫外部的路徑，或記錄為URI、`vault:` ID或`ticket:` ID。 絕對不要包含認證。

## 不進行即時探索的規劃

如果本機或開發環境、來源存取或探索範圍尚未核准或可用，請在代理程式聊天中要求&#x200B;**臨時藍圖 — 未授權執行**。 提供目前的Commerce版本、版本和所需的目標（如果已知）。 您可以將未解析的輸入標示為未知，或暫時略過它們。

臨時回應會將已知事實與提案分開，並列出未知專案、封鎖的動作、遺失的證據或核准，以及後續步驟。 它使用提供的非機密事實和允許的公開檔案。 它不會檢查未稽核的簽出、執行專案命令，或在沒有必要核准的情況下寫入專案狀態和報告。 缺少版本證據會產生非版本化的檢查清單，而不是虛構的升級躍點。

若要繼續即時探索，請確認確切的本機或開發執行個體沒有生產憑證或存取權。 在受影響的動作繼續之前，檢閱例行執行通知並回應任何個別的核准要求。 在規劃之前，請先檢閱評估結果。 先前提供的事實不會取代必要的核准。

## 報表及其使用方式

「評估」、「計畫」和「分析」階段會寫入專案中的工具組狀態與報告，而不需修改應用程式程式碼或相依性。

| 階段 | 輸出 | 評論焦點 |
| --- | --- | --- |
| 評估 | 唯讀HTML相容性評估，在`.claude/reports/`或`.github/reports/`中儲存為`upgrade-assessment-{date}.html` | 相容性發現、複雜性評等、協力廠商和修補程式狀態、服務、限制，以及必要的使用者端輸入。 |
| 計畫 | 在`.claude/context/`或`.github/context/`中儲存為`upgrade-state.md`的升級狀態，以及儲存為`output/upgrade-roadmap-{date}.html`的升級藍圖 | 任務順序、環境假設和風險。 |
| 分析 | 前置躍點報告 | 針對一個目標的調查結果、建議的工作、決定、風險和封鎖程式。 |
| 執行 | 跳出後報告和更新進度 | 套用的變更、驗證結果和剩餘工作。 完成需要通過驗證。 |
| 部署 | 整備判斷和部署Runbook | 整備封鎖程式和人為操作的部署指示。 |

報表是Commerce專案中獨立的本機檔案。 建立或檢閱報告不會授權變更。 目前的代理程式工作階段會執行已核准的掃描和標準化，而檔案代理程式會撰寫報表。 此評估僅適用於HTML。

工具組也會在`.commerce-upgrade/audit-log.jsonl`記錄稽核記錄。 它包含路徑和雜湊，絕不包含原始程式碼。 暫存工作檔案儲存在`var/commerce-upgrade/`中。

產生報表不會清除掃描、隔離、驗證或部署核准閘道。 請勿在失敗的擷取或發佈後重複使用過時報表。 請勿手動編輯`upgrade-state.md`。

## 繼續已中斷的升級

執行`/upgrade-help`以識別目前階段和下一個命令，然後執行該命令以繼續。 若要評估、計畫或分析，請使用`/upgrade-hop`。 若要執行，請使用`/upgrade-hop-execute <version>`。 在執行期間，使用`--chunk=N`在特定區塊繼續，或使用`--task=ID`選取工作。 工具組不允許您略過未完成的相依性。

## 準備部署

在您完成並驗證所有核准的躍點後，請執行：

```text
/upgrade-hop-execute
```

「部署」階段會檢查部署整備。 請先檢閱整備封鎖程式並加以解決，然後再繼續。 產生的Runbook支援人為操作的部署；這個命令不會部署應用程式。

## 進一步指引

- [已知限制和考量事項](limitations.md)
- [疑難排解](troubleshooting.md)
- [升級Runbook](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [詳細的工具組工作流程與證據門圖表](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-workflow.md)
