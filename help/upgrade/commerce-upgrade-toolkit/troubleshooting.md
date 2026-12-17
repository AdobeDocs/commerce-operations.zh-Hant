---
title: 疑難排解Commerce升級工具組
description: 解決Commerce Upgrade Toolkit安裝、開發環境、UCT擷取、標準化和中斷更新問題。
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
source-git-commit: 9e9d39d6578dfa0d72f54bbd1d124a283857ddcb
workflow-type: tm+mt
source-wordcount: '1624'
ht-degree: 0%
---
# 疑難排解

在重新啟動工作流程之前解決報告的錯誤。 失敗的設定、掃描或標準化不是成功的評估，且不可以陳舊報告取代。

## 安裝和環境問題

安裝在主機電腦上的工具無法在Docker容器中使用，為一位使用者安裝的工具無法供另一位使用者使用。 在相同的環境中以您用來設定的相同使用者身分執行每個檢查：

如果您在容器中執行安裝程式，請在該容器中執行檢查。

如果您在主機上執行安裝程式，請在相同的主機終端機、macOS、Linux或[!DNL Windows Subsystem for Linux] (WSL)中執行檢查。

| 症狀 | 復原 |
| --- | --- |
| Docker中的`aio: command not found` | 為容器的開發使用者安裝Adobe I/O CLI，並將`$HOME/.local/bin`新增至`PATH`。 主機安裝不會將其安裝在容器中。 |
| 重新建立容器後，CLI或外掛程式會消失 | 儲存開發使用者的首頁，或使用環境支援的設定在開發影像中安裝工具。 否則，請重新安裝。 |
| npm報告`EACCES` | 使用[安裝](installation.md)中說明的使用者擁有的安裝首碼。 要求環境維護者解決不正確的首頁或快取擁有權。 請勿以根身分執行安裝程式。 |
| Node.js遺失或早於22 | 在執行安裝程式的環境中，將Node.js更新至22版或更新版本。 針對主機設定，請更新主機或WSL殼層中的Node.js，然後執行`node --version`。 對於容器設定，請更新開發影像，重新建立並重新輸入容器，然後執行`node --version`。 若您使用[!DNL Warden]，請參閱[Warden](#update-nodejs-in-warden)中的Update Node.js。<br>主機執行階段變更不會更新容器。 |
| 無法辨識安裝程式命令 | 為同一個使用者安裝或更新`@adobe/commerce-upgrade-toolkit`。 然後執行`aio commerce upgrade tools-setup --help`以確認命令可用。 您不需要個別的[!DNL Commerce] CLI外掛程式。 |
| 設定報告macOS不受支援 | 1.0.9之前的外掛程式版本不支援macOS主機。 執行`aio plugins:update`以更新外掛程式，然後再次執行安裝程式命令。 |
| `getaddrinfo ENOTFOUND registry.npmjs.org`或其他網路錯誤 | 環境無法連線npm登入。 如果您在容器內進行設定，請改從主機終端機執行設定。 |
| npm下載傳回`403`或`404` | 檢查登入和套件可用性。 如果您設定的封裝存取需要驗證，請使用適當的npm許可權。 絕不認可認證。 |
| 設定報告專案路徑無法用於受保護的檔案寫入 | 路徑或父目錄包含符號連結，或檔案系統不支援受保護的寫入。 使用真實路徑（例如，`cd -P /path/to/project`）、將專案移至本機磁碟區，或使用工具組的[臨時Linux容器遞補](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container)。 不支援原生Windows安裝。 使用WSL。 |
| `node`、`php`或掃描器報告為無法使用，例如`scanner-unavailable`或`php-tokenizer-unavailable` | 工具不在執行Toolkit協助程式的Shell的`PATH`上。 與Homebrew一起安裝的工具位於`/opt/homebrew/bin` (Apple Silicon)或Intel Mac的`/usr/local/bin`中。 將目錄新增至`PATH`並重新執行。 工具組報告搜尋的`PATH`，但從未執行它找到的其他位置的復本。 |
| `composer.json`或`bin/magento`遺失 | 變更為Commerce專案根目錄。 對於主機設定，請使用主機上的專案路徑。 若要進行容器設定，請使用將專案掛接在開發容器中的路徑。 |
| 代理程式看不到已安裝的工作流程 | 驗證繫結掛載或雙向同步是否公開相同的簽出。 等候同步處理，然後重新啟動或重新載入代理程式工作階段。 |

## 更新監獄管理員中的Node.js

若要在[!DNL Warden]環境中更新Node.js：

1. 在專案`.env`檔案中設定`NODE_VERSION=22`。
1. 執行`warden env up -d`。
1. 執行`warden shell`以重新輸入容器。
1. 執行`node --version`以確認版本。

如需詳細資訊，請參閱[工具組安裝指南](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#nodejs-and-user-permissions)。 對於其他影像，請遵循開發環境的影像自訂指示。

## 升級相容性工具和相容性證據

區分缺少的升級相容性工具(UCT)可執行檔與失敗的掃描或不支援的報表格式。 這些需要不同的復原動作。

| 症狀 | 復原 |
| --- | --- |
| 缺少UCT | Commerce Upgrade Toolkit會先檢查已註冊的Magento、Composer和已複查的獨立可執行檔。 Toolkit安裝程式不會安裝UCT，但代理程式可以在您核準確切的命令後，在`var/commerce-upgrade/uct-standalone`中安裝獨立復本。 專案內撰寫器變更仍以人為執行。 |
| UCT擷取是空的，或擷取路徑已變更 | 主機和容器之間可能不會共用專案目錄。 請勿重試相同的擷取。 核准隔離的執行器。 只有在影像具有相容的PHP和Node.js且開始於執行者的限制時，才使用`--from-container <php container>`。 否則，請使用專用流道影像。 |
| 找不到UCT執行器影像 | 執行者不會提取影像。 使用`--image <local image>`選取已經可用的相容影像，或依照`uct-install`技能建置專屬的執行者影像。 |
| UCT報告為無法使用、無效或過時 | 在代理程式聊天中，執行`/upgrade-hop --phase=assess --rescan`以進行評估，或執行`/upgrade-hop --phase=analyze --rescan`以進行前置躍點報告。 只有在格式正確且符合目前證據時，報告才會計算。 |
| UCT顯示&#x200B;**未嘗試** | 未執行UCT探查。 核准UCT安裝或擷取步驟，或選擇&#x200B;**繼續未完成**&#x200B;選項。 |
| 雲端中繼套件版本與已安裝的產品版本不同 | 這是資訊性(`versionDivergence`)，不是封鎖程式。 工具組會從lockfile讀取已安裝的版本。 |
| UCT探查或掃描失敗 | 解決報告的PHP、環境、存取或配置錯誤。 重新執行已核准的命令，並驗證目標版本的擷取是否成功。 |
| 掃描成功，但標準化拒絕結構描述或診斷 | 保留擷取做為僅限稽核的證據。 需要人工稽核、清潔的夾具和介面卡支援。 重新安裝UCT不是解決之道。 |
| 發現專案已隔離 | 將其顯示為人力審查封鎖程式。 請勿將隔離視為乾淨掃描或清除其計數。 |
| PHP或UCT顯示為未評估 | 檢閱所述原因和人力跟進。 明確不完整的報表不會授權修正。 |
| 評估中缺少基準或目標證據 | 解決擷取問題，然後在代理程式聊天中執行`/upgrade-hop --phase=assess --rescan`。 必要的擷取和支援的標準化對於完整性是必要的。 |
| 協力廠商或修補程式資料列顯示&#x200B;**未評估** | 請檢閱受影響列的原因和後續追蹤。 在代理程式聊天中執行`/upgrade-hop --phase=assess`並核准缺少的步驟，或遵循所述的人為執行動作。 |

選擇&#x200B;**手動安裝或修復**、**繼續未完成**，或在必要的證據不可用時&#x200B;**停止**。 在人工執行修復之後，代理程式會重新探索可執行檔。 確認工具已安裝並不表示掃描已成功。

## 安全性閘道與核准

| 症狀 | 復原 |
| --- | --- |
| 閘道報告`review-missing` | 請先為確切的計畫執行`review_change_plan.py review`。 對計畫或寫入原則的任何變更都需要新的稽核。 |
| 發現專案標示為預先存在(`baseline`)，且不會封鎖 | 此發現存在於變更前的相同行上。 在其稽核的變更中加以修正。 新的或已編輯的程式碼和重要發現一律會封鎖。 |
| PHPCS或PHPUnit報告為未安裝 | 遺失的工具永遠不會計為通過。 核准開發相依性安裝，或記錄`not-applicable: tool not installed`並附上原因。 |
| 敏感變更已封鎖等待核准 | 在您自己的終端機執行提示字元中所顯示的核准命令，並輸入完整的片語，例如`APPROVE 3fa9c0b17d2e`。 僅輸入`APPROVE`被拒絕。 請針對步驟執行`/upgrade-help approvals`。 |
| `state-validate`報告專案內的備份參考 | 將備份記錄為存放庫外部的絕對路徑，或記錄為URI、`vault:` ID或`ticket:` ID。 不要包含認證。 |
| 必須移除`m2-hotfixes/`中的Hotfix修補程式 | 沒有代理程式角色可以編輯該目錄。 自行執行列出的命令。 |
| 您不確定接下來要執行哪個命令 | 執行`/upgrade-help`。 它是唯讀的，會顯示目前階段和確切的下一個指令。 |

## 檔案研究失敗

如果正式檔案擷取傳回HTTP `404`，則工具組會記錄`http-not-found`。 這與`401`或`403`存取錯誤不同。 只有在已驗證連結的取代頁面之後，才會將錯誤的路徑`404`視為相同路徑。 檔案擷取間隙不會阻擋獨立核准的UCT工作。

如果正式檔案擷取傳回HTTP `403`，則控制的CURL遞補會驗證TLS和重新導向。 如果同樣失敗，請使用已安裝的檢閱瀏覽器或手動檔案遞補。 請勿停用TLS驗證，或將失敗的擷取視為已驗證的證據。

## 評估或規劃因缺少輸入或核准而遭到封鎖

要求[臨時藍圖](usage.md#planning-without-live-discovery)並提供已知的非機密版本和版本詳細資料。 將不確定值保留為未知，而非猜測。 此回應會識別遭封鎖的動作及其必要的證據或核准，而不會執行專案命令或進行未經授權的寫入。

在即時探索或掃描之前，請確認確切的本機或開發環境、檢閱例行執行通知，並回應任何個別的核准請求。 請勿移除安全指示或授予總括殼層存取權以略過封鎖程式。 如果無法使用必要的UCT證據，請明確選擇是否要繼續進行不完整的評估。 該選擇不會授權執行。

## 已中斷的更新或發佈

發佈後的錯誤並不意味著沒有變更任何檔案。 停止受影響的代理程式和設定工作階段。 在重試之前，請檢查已檢閱的工作區。 請勿自動回覆使用者變更、重新建立遺漏的標籤，或沖銷混合或過時的報表。

對於保留的安裝與中斷的舊版清理，請遵循工具組的[existing-install修復指引](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md#repair-an-existing-installation-before-resuming-upgrades)。 復原需要檢閱確切的專案、環境和效果。 請勿僅因為鎖定已過時或包含不熟悉的處理序識別碼而移除鎖定。

## 取得協助

報告[toolkit存放庫](https://github.com/adobe/commerce-upgrade-toolkit/issues)中可複製、不敏感的工具組問題。 包含工具組版本、程式碼代理程式、開發殼層內的作業系統、執行階段版本，以及失敗步驟的淨化說明。

請勿附加客戶來源、原始擷取、密碼或機密設定。 使用[Adobe的安全性報告管道](https://helpx.adobe.com/tw/security/alertus.html)找出可疑的漏洞。
