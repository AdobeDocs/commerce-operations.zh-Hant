---
title: Commerce升級工具組總覽
description: 瞭解Commerce Upgrade Toolkit如何協助開發人員使用GitHub Copilot或Claude Code規劃、評估及執行已核准的Adobe Commerce升級。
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
source-git-commit: ee6180bc29be3220f876ce72a1007833e2fa816f
workflow-type: tm+mt
source-wordcount: '951'
ht-degree: 0%
---
# Commerce升級工具組

>[!NOTE]
>
>Commerce升級工具組目前提供測試版版本。 功能、命令和行為可能會在一般可用性之前變更。

Commerce升級工具組提供AI引導式、開發人員核准的工作流程，以便在雲端基礎結構(PaaS)上升級Adobe Commerce。 使用GitHub Copilot或Claude程式碼來評估相容性、規劃升級步驟、檢閱提議的變更，以及準備部署Runbook。

Commerce Upgrade Toolkit會使用[升級相容性工具](../upgrade-compatibility-tool/overview.md) (UCT)來評估您的專案，然後引導您規劃和套用升級。

此工具組可與現有的本機或開發Commerce簽出搭配使用。 它支援版本升級，而非Adobe Commerce as a Cloud Service (SaaS)的擴充功能開發。

>[!NOTE]
>
>開始升級之前，請備份您的本機資料庫和`app/etc/env.php`檔案。 在沒有生產存取權或憑證的本機或開發環境中使用工具組。 AI產生的計畫、報告和成功的掃描不能證明相容性或生產整備。 在執行之前，請先檢閱並核准環境、升級計畫及確切變更。

## 本指南適用對象？

本指南適用於在雲端基礎結構上維護Adobe Commerce、熟悉撰寫器、Commerce命令列工具及其專案開發環境的開發人員和整合人員。

## 工具組提供的內容

| 功能 | 說明 |
| --- | --- |
| 相容性評估 | `/upgrade-hop`的第一個階段。 產生對核心、服務、PHP、協力廠商擴充功能和修補程式相容性的唯讀HTML評估，並包含高、Medium或小複雜度評等。 |
| 升級計畫 | 將評估轉換為已排序的相依性感知任務清單和升級藍圖。 Planning不授權任何專案。 |
| 躍點分析 | 收集目標的升級相容性工具(UCT)發現專案、加以分類，並產生具有風險和封鎖程式的預先跳轉報告。 |
| 已核准的執行 | 使用`/upgrade-hop-execute`一次套用一項個別核准的變更、驗證變更並記錄結果。 |
| 部署準備 | `/upgrade-hop-execute`的最後階段。 檢查整備並產生人力操作的部署Runbook。 工具組未部署。 |
| 狀態和說明 | `/upgrade-help`顯示您的升級狀態、確切的下一個命令，並回答操作方法問題。 這是唯讀的。 |
| 服務需求升級 | `/upgrade-hop --require mariadb=10.6`尋找符合服務需求的最低版本。 |
| 安全閘道 | 在套用AI產生的程式碼變更之前會先掃描這些變更，並且需要輸入的人工核准才能進行敏感性變更。 |

## 工具組與UCT的關係

[升級相容性工具](../upgrade-compatibility-tool/overview.md) (UCT)會針對目標Commerce版本分析已安裝的模組與核心程式碼。 Commerce Upgrade Toolkit使用UCT證據作為更廣泛的評估、分析和驗證工作流程的一部分。 它不會取代UCT。

Toolkit安裝程式不會安裝UCT。 如果評估執行時遺失UCT，代理程式可以將獨立復本安裝至專案的`var/commerce-upgrade/uct-standalone`目錄，但必須先您核準確切的命令。

完整的相容性評估需要運作中的UCT可執行檔、成功的必要掃描以及擷取結果的支援標準化。 「計畫」階段產生的工作清單不是相容性評估。 請參閱[已知限制](limitations.md#compatibility-evidence)。

## 主要條款 {#key-terms}

| 詞語 | 定義 |
|---|---|
| 躍點 | 從您目前的[!DNL Commerce]版本升級至工具組套用的下一個版本。 Hop包括評估、規劃、分析、核准、執行和驗證。 |
| 中繼版本 | 介於目前版本和目標版本之間的版本。 如果無法直接升級，您可以確認中間版本，工具組會先完成一個躍點。 |
| 掃描結果 | 工具組讀取用來評估專案的[升級相容性工具](../upgrade-compatibility-tool/overview.md) (UCT)輸出。 |
| 隔離的發現 | 掃描發現工具組因無法自動分類而將其置之不理。 您必須先檢閱再繼續。 |
| 區塊 | 工具組一起驗證的一組相關工作。 使用`--chunk=N`在特定區塊繼續。 |
| 延後專案 | 您延遲至稍後躍點或部署後至的工作。 在部署之前，請解決或核准所有延遲的專案。 |
| 部署Runbook | 您的團隊在部署升級專案時所遵循的逐步指南。 工具組會建立Runbook，但不會部署您的專案。 |

## 開始使用

1. 檢閱先決條件，並從您的主機終端機（macOS、Linux或WSL）或Linux開發容器中[安裝工具組](installation.md)。
1. 在GitHub Copilot或Claude程式碼中開啟相同的Commerce簽出。
1. 在代理程式聊天中執行`/upgrade-hop`。 第一次執行從唯讀相容性評估開始。 針對每個下一個階段再次執行：計畫，然後分析。
1. 執行`/upgrade-hop-execute`以套用核准的變更之前，請先檢閱結果。

如需命令、範例、自然語言提示和工作流程圖表，請參閱[使用方式及升級工作流程](usage.md)。

如果即時探索尚未核准或可用，則`/upgrade-hop`可以在聊天中利用已知的非機密輸入提供臨時藍圖。 如果沒有必要的核准，它就不會執行專案命令或寫入專案狀態。 臨時藍圖不授權執行升級。 檢視[不使用即時探索](usage.md#planning-without-live-discovery)的規劃。

## 本章節的指南

| 指南 | 說明 |
| --- | --- |
| [安裝及設定](installation.md) | 開發環境需求、CLI安裝、代理程式設定、驗證和更新。 |
| [使用情況和升級工作流程](usage.md) | 評估、規劃、跳躍分析、核准的執行、自然語言提示、核准、報告和部署準備。 |
| [疑難排解](troubleshooting.md) | 安裝、環境、UCT證據和中斷更新復原。 |
| [已知限制和考量事項](limitations.md) | 平台界限、不完整的評估、核准、資料處理和人為控制的作業。 |

## 資源與意見反應

- [Commerce Upgrade Toolkit存放庫](https://github.com/adobe/commerce-upgrade-toolkit)
- [Commerce升級程式概觀](../overview.md)
- [升級Runbook](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [Toolkit安裝指南](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md)
- [回報工具組問題](https://github.com/adobe/commerce-upgrade-toolkit/issues)

請勿在公開問題中包含客戶代碼、認證、個人資料或機密資料。 透過[Adobe的安全性報告管道](https://helpx.adobe.com/tw/security/alertus.html)報告可疑的漏洞。
