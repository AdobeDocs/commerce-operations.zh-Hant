---
title: Commerce升級工具組限制與考量事項
description: 使用Commerce Upgrade Toolkit前，請先瞭解平台支援、UCT證據需求、資料處理和人為控制的作業。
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
source-git-commit: bf09fae20ab7661a43514c4d1a5d2fff1d1715bb
workflow-type: tm+mt
source-wordcount: '1122'
ht-degree: 0%
---
# 已知限制和考量事項

在[安裝](installation.md)或[開始升級](usage.md)之前，請先檢閱這些界限。 此工具組可協助開發人員。 它不會認證相容性、取代人工審查或自動化生產部署。

## 支援的範圍

- Commerce升級工具組可協助您將雲端基礎結構(PaaS)專案上的現有Adobe Commerce從一個Adobe Commerce版本升級至另一個版本。 它不是Adobe Commerce as a Cloud Service (SaaS)擴充功能開發的工具。
- 安裝程式需要Node.js 22或更新版本，以及可寫入的Commerce簽出。 它可以在Linux、macOS上執行，或透過適用於Linux的Windows子系統(WSL)在Windows上執行。 不支援原生Windows安裝。 您可以從主機終端機或專案的Linux開發容器內執行設定。
- 在macOS上，設定依賴於inode型`/.vol` (volfs)路徑。 如果您的專案位於這些路徑無法解析的網路或外部磁碟區上，安裝程式會因錯誤而停止，而不是使用不安全的遞補。 使用本機磁碟區或[工具組安裝指南](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container)中所述的暫時Linux容器備援。
- 專案路徑及其父目錄不得包含符號連結。 在macOS上，`/var`、`/tmp`和`/etc`等系統路徑是符號連結。 使用`cd -P`解析實際路徑。
- 1.0.9之前的外掛程式版本會拒絕macOS主機。
- 證據發行也需要支援的檔案系統功能，包括目錄相關作業和目錄同步處理。 不支援的功能會封鎖工作流程，而非使用不安全的遞補功能。
- macOS支援尚未進行獨立的安全性審查，而且在斷電後的檔案同步耐用性比Linux上弱。
- 僅使用沒有生產存取權或憑證的本機或開發環境。 請勿以根身分執行安裝程式。

## 相容性證據

完整的評估需要運作中的UCT、成功的必要擷取以及支援的標準化。 `/upgrade-hop`的「評估」階段會執行一個具有`--ignore-current-version-compatibility-issues`的UCT掃描，或如果安裝的UCT不支援該選項，則執行基準線與目標掃描配對。 版本探查、安裝、工作清單或產生的報告不是完成的掃描。

協力廠商擴充功能和修補程式列取決於個別核准的步驟。 如果您拒絕Composer解析度或修補程式試執行樹狀結構，受影響的資料列會顯示&#x200B;**未評估**。 PHP相容性使用PHPStan作為目標PHP版本；Magento2 PHPCS是修正門，而不是PHP相容性掃描器。

目前的標準化程式介面卡涵蓋記錄的`MC-43`方法移除和`W-083`類別淘汰診斷。 其他結構描述或診斷需要人力檢閱和夾具支援的介面卡支援。 隔離的記錄仍會被計入封鎖程式，而不是健康的帳單。 使用其他工具組版本時，請檢查工具組的[目前安全性指引](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md)。

如果未執行UCT，則報告會顯示&#x200B;**UCT：未嘗試**，而非失敗。 不完整的報告必須將不可用的證據識別為&#x200B;**未評估**，將不可用的計數保留為`null`而不是零，並保留已知的隔離封鎖程式。 失敗或不支援的證據不會標籤已分析、完成或準備執行的躍點。

## 核准與人為控制的作業

- 在分析之前先檢閱環境、評估、下一個目標和掃描範圍。 工具組會推薦目標，但不會為您選取目標。
- 在執行前分別核準確切的變更。 無論是報表還是先前的計畫核准，都不會授予套用修正的許可權。 純語言請求不是核准。 敏感變更需要您自行輸入的輸入`APPROVE`片語。
- 在每個躍點之前備份您的本機資料庫和`app/etc/env.php`檔案，包括加密金鑰。
- 核心和廠商變更會加上標籤，不會套用為自動修正。 前端分析會產生稽核核對清單，而非自動編輯主題。
- 生產部署、基礎架構變更和加密金鑰操作仍由人為控制。
- 在分析下一個之前，請先完成並驗證一個已核准的躍點。 `/upgrade-hop-execute`的部署階段需要完成的躍點以及已解析或已簽署的延遲專案。

## 安全性閘道與來源分析

- 安全性閘道會使用[!DNL Semgrep]規則掃描提議的程式碼變更。 這些規則會比對程式碼模式，因此不會偵測到下列專案：

  - 跨檔案流動的資料。
  - GraphQL或僅限SOAP的宣告上缺少存取控制檢查。
  - 遺失`ADMIN_RESOURCE`。

  工具組未設定[!DNL Psalm]汙點分析，該分析會透過您的程式碼追蹤不受信任的輸入。 若要使用，請自行設定[!DNL Psalm]。 請參閱[Psalm](https://psalm.dev/docs/security_analysis/)的安全性分析。

- 閘道會掃描提議的檔案，而非周圍的專案。 遺失的掃描器、PHPCS或PHPUnit永遠不會計為通過。
- 在變更前已經存在於相同行上的發現會顯示為預先存在，而不會封鎖不相關的編輯。 一律會檢查新的或已編輯的程式碼。
- 核准記錄會儲存在專案中。 閘道會拒絕不完整的記錄，但無法證明是人類輸入了這些記錄。 讓代理程式寫入存取權遠離安全性閘道記錄。
- 工具組未提供MCP伺服器。 它直接讀取和搜尋專案檔案。 檢閱您自己的全域和IDE MCP設定，因為工具組不會讀取或變更主目錄組態。

## Docker環境中的開發人員憑證

Warden、Markshust和DDEV可以將主機撰寫器`auth.json`和轉送的SSH代理程式掛載到PHP容器中。 這些是開發認證。 在容器中執行的程式碼（例如UCT、PHPCS、PHPUnit和Composer外掛程式）技術上可觸及他們。 此工具組不會讀取、列出或列印這些掛載，並使用固定的唯讀撰寫器查詢。

使用本機或開發執行個體，並將具生產功能的金鑰阻擋在轉送至該執行個體的SSH代理程式之外。 如果您無法接受這個風險，請使用[升級Runbook](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)自行執行步驟。

## 資料處理和報表

報告是Commerce專案中的本機檔案，而非託管評估服務。 在共用或新增至原始檔控制之前，請先檢閱其內容。 將客戶程式碼、認證、個人資料、原始擷取和機密設定排除在公開問題和檔案之外。

評估報告僅限HTML。 轉換至PDF或DOCX為人工操作。 工具組也會在`.commerce-upgrade/audit-log.jsonl`中記錄路徑與雜湊的稽核記錄，絕不記錄原始程式碼。 成功的掃描和報告無法建立安全性、相容性或生產整備。

檔案發佈並非跨所有人工因素的交易。 某些檔案寫入後可能會發生失敗。 檢查工作區並遵循[復原指引](troubleshooting.md#interrupted-updates-or-publication)，而不使用混合或過時的證據。

## 授權與支援

此工具組已授權給[Apache-2.0](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/LICENSE)。 其授權不涵蓋Adobe Commerce或外部AI服務，且不會建立託管服務條款或支援承諾。

請參閱[toolkit存放庫](https://github.com/adobe/commerce-upgrade-toolkit)，瞭解目前行為與發行版本特定指南。
