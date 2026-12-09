---
title: 安全性修補原則
description: 瞭解每月的Adobe Commerce安全性修補程式、隔離的重要安全性修補程式和隔離的安全性修補程式，以及如何套用每個更新。
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: f2261633-201d-46c5-8a66-999e70527a83
    internal-label: PCI
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 4ccfba681106c8eae3da2589dd68335293c0771f
workflow-type: tm+mt
source-wordcount: '1173'
ht-degree: 0%
---
# 安全性修補原則

從2027年1月開始，Adobe Commerce將根據每個發行行的生命週期階段提供安全性修正：

- **標準或延伸支援：**&#x200B;每月累積安全性修補程式發行版本(`-pN`)，透過Composer傳遞。 當有嚴重漏洞且通用漏洞評分系統(CVSS)分數較高時，Adobe也會發行選用的隔離嚴重安全性修正。
- **僅限安全性的過渡期間：**&#x200B;適用於Adobe Commerce 2.4.4和2.4.5的有限、非累積的隔離安全性修補程式，只可在延伸支援結束後每個發行行的[僅限安全性的過渡期間](lifecycle-policy.md#security-only-transitional-period)提供。 Adobe Commerce 2.4.6在其過渡期間會接收僅限安全性的`-pN`版本。

## 每月安全性修補程式發行

自2027年1月起，Adobe將每月發行安全性修補程式，針對以`-pN`尾碼識別的標準或延伸支援（作為版本設定的Composer套件）中的發行行提供。

這些累積發行包含所有先前針對適用發行版本行發行的安全性、法規遵循和品質Hotfix。 客戶應升級至最新的安全性修補程式版本，以維持目前的安全性基準。

延伸支援安全性修補程式僅適用於Adobe Commerce客戶，不適用於Magento Open Source安裝。

Adobe Commerce 2.4.6繼續在2027年9月1日到2028年5月31日期間，在僅限安全性的過渡期間（而不是隔離的安全修補程式）收到僅限安全性的`-pN`版本。 Adobe未在該期間提供此版本行的新品質修正，包括透過Adobe Commerce支援上報的功能性錯誤的修正。

## 隔離的重要安全性修正

自2027年1月起，當弱點的CVSS分數為9.0或以上時，Adobe將針對標準或延伸支援中的發行行每月發行[個隔離的重要安全性修正](versioning-policy.md#isolated-critical-security-fix)。 套用這些修正是選擇性的，對應的`-pN`版本包含每個修正。 它們不會取代升級至最新的`-pN`版本。 在僅限安全性轉換期間，Adobe Commerce 2.4.4和2.4.5會接收隔離的安全性修補程式，而2.4.6會接收僅限安全性的`-pN`發行版本。

## 僅安全性轉換期間隔離的安全性修補程式

自2027年1月起，延長支援結束後，Adobe Commerce 2.4.4和2.4.5在各自的[僅限安全性過渡期間](lifecycle-policy.md#security-only-transitional-period)內只能使用隔離的安全性修補程式。

隔離的安全性修補程式僅包含解決一或多個特定安全性弱點所需的程式碼，以特定程式碼差異檔案傳送，而非完整的Composer套件。

在這段期間，獨立的安全性修補程式會取代合格發行系列的每月`-pN`發行版本。 非累積性：每個檔案僅包含其指定的修正，且客戶必須依所需順序套用所有適用檔案。

| Adobe Commerce版本行 | 僅安全性過渡期結束 |
| --- | --- |
| 2.4.4 | 2027年5月31日 |
| 2.4.5 | 2027年5月31日 |

僅限安全性的過渡期間是在每個合格發行明細行的延長支援結束之後，出現一次性、有時間限制的例外狀況。 它為Adobe Commerce 2.4.4和2.4.5提供隔離的安全性修補程式，並為2.4.6提供僅安全性的`-pN`發行版本。 在此期間，兩種傳送方法都未包含品質修正。

## 套用安全性更新

根據您的發行行支援狀態，以下程式從2027年1月起適用。

### 標準或延伸支援中的發行行

1. 檢閱發行行的[發行排程](schedule.md)、安全性公告和發行說明。

1. 依照[安全性修補程式升級指示](../upgrade/implementation/perform-upgrade.md#example---security-patch)，透過Composer升級至最新的每月`-pN`版本。

1. 在部署到生產環境之前，請先在測試環境中驗證升級。

>[!NOTE]
>
>從2027年1月開始，如果您無法立即部署累積`-pN`版本，您可以選擇套用對應的隔離嚴重安全性修正。 該`-pN`版本包含相同的修正。

### 僅限安全性過渡期間的發行行

對於Adobe Commerce 2.4.6，請依照[安全性修補程式升級指示](../upgrade/implementation/perform-upgrade.md#example---security-patch)，透過Composer升級至最新的僅限安全性的`-pN`版本。 在部署到生產環境之前，請先在測試環境中驗證升級。

下列隔離的安全性修補程式指示僅適用於Adobe Commerce 2.4.4和2.4.5：

1. **確認資格。** 確認您的發行版本處於其僅限安全性的過渡期內。
1. **檢閱安全性公告和安裝指示。** 識別受影響的漏洞、元件，以及任何修補程式的先決條件。
1. **確認您的基準線版本。** 隔離式安全性修補程式僅針對適用版本行的最新安全性修補程式發行版本（最新`-p`版本）進行測試。 在套用隔離的修補程式之前，請升級至該基準線。
1. **檢查已安裝的修正。** 使用[Commerce版本工具](../tools/commerce-version-tool/intro.md)識別已安裝及遺漏的修補程式。 Cloud客戶也應檢閱已安裝的Commerce版本[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/release-notes/cloud-patches#latest)的Cloud修補程式，然後再手動套用可能已包含的修正。
1. **依序套用所有適用的遺失修補程式。** 請依照安裝指示操作，並使用與您安裝的元件版本相符的檔案。 僅套用最新的獨立修補程式不包含先前的修正。
1. **驗證並部署。** 在測試環境中測試，透過一般變更流程進行部署，以及驗證產生的修補程式狀態。

## 常見問題集

下列答案說明每月的安全修補程式發行版本、隔離的關鍵安全修補程式和隔離的安全修補程式的差異。

### 2027年受支援的發行版本是否收到隔離的安全修補程式？

不適用。 從2027年1月開始，標準或延伸支援的發行版本將改為每月收到累積`-pN`安全性修補程式發行版本，加上選用的隔離關鍵安全性修正。 在此之前，現有的隔離式安全性修補程式原則會維持有效，[2026行事曆](schedule.md)之後才會發行。

### 隔離式安全性修正程式與隔離式安全性修正程式有何不同？

自2027年1月起，隔離式安全性修正將提供標準或延伸支援中發行版本的選擇性單一更新修正，而對應的`-pN`發行版本將包含這些修正。 這些變數只會針對CVSS分數為9.0或更高的漏洞發行。 根據此原則，隔離式安全性修補程式僅適用於Adobe Commerce 2.4.4和2.4.5在僅限安全性的過渡期間。 這兩個發行行不會收到新的`-pN`發行。 Adobe Commerce 2.4.6在其過渡期間接收僅限安全性的`-pN`版本。

### 每個較舊的發行版本都會收到隔離的安全修補程式嗎？

不適用。 自2027年1月起，在每行發行行的延長支援結束後，資格將限製為Adobe Commerce 2.4.4和2.4.5，期間為已發佈的僅限安全性過渡期。

### 我可以等待累積發行版本，而不是套用獨立的安全性修補程式嗎？

對於Adobe Commerce 2.4.4和2.4.5，修正是透過隔離的安全性修補程式來提供，而不是在僅限安全性的過渡期間每月累計發行`-pN`。 請勿假設下一個累積發行會針對每個發行版本明細行包含這些修正。 套用所有適用的隔離安全性修補程式，或升級至支援的發行版本。 Adobe Commerce 2.4.6在其過渡期間接收僅限安全性的`-pN`版本。

### 套用獨立的安全性修補程式是否會延長發行系列的生命週期？

不適用。 套用修補程式不會變更發佈的結束日期。 隔離的安全性修補程式發行會在僅限安全性的過渡期間結束時停止。

### 此變更是否會消除緊急Hotfix？

不適用。 緊急Hotfix是受[Adobe Commerce發行原則](versioning-policy.md#hotfix)控制的個別修補程式型別。 此變更與已排程安全性更新的傳送有關。

## 相關資源

- [Adobe Commerce生命週期原則](lifecycle-policy.md)
- [Adobe Commerce發行原則](versioning-policy.md)
- [修補程式發行排程](schedule.md)
- [Commerce版本工具](../tools/commerce-version-tool/intro.md)
- [Adobe安全性佈告欄和建議](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
