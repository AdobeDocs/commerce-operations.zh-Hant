---
title: 修補程式發行排程
description: 瞭解Adobe何時計畫針對每個支援的Adobe Commerce版本線發行每月安全性修補程式、隔離的重要安全性修補程式和其他修補程式。
exl-id: ae1e09cd-966f-44a3-9e4d-b90bb838429d
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 9fc4df3f46ed65affd2994085f784a795bd3b35d
workflow-type: tm+mt
source-wordcount: '1027'
ht-degree: 3%
---

# 修補程式發行排程

Adobe持續努力在簡化產品升級且可預測之間取得適當的平衡，同時加快改善早期採用者的速度（請參閱[版本設定原則](versioning-policy.md)）。

此排程的目的是提供Adobe計畫針對核心Adobe Commerce PHP應用程式的每個受支援的發行行宣佈[修補程式](versioning-policy.md#patch-release)發行的日期。 修補程式發行可升級核心程式碼基底，確保平台安全、可靠及效能。

>[!NOTE]
>
>若要進一步瞭解新功能、雲端基礎結構和擴充功能發行，請參閱[Adobe Commerce Services](https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/release-information/release-notes-all)發行說明檔案。

除了此頁面上列出的排程品質、安全性及Beta版修補程式之外，Adobe還透過[品質修補程式工具](../tools/quality-patches-tool/usage.md)提供[個別修補程式](versioning-policy.md#individual-patch)的存取權。 此工具可讓您套用、還原及檢視已安裝Adobe Commerce版本可用的所有個別修補程式的一般資訊。

Adobe Commerce修補程式發行版本遵循下列准則：

- **隔離式安全性修正** — 自2027年1月起，Adobe將每月發行[個隔離式安全性修正](versioning-policy.md#isolated-critical-security-fix)，以供標準或延伸支援的發行版本使用。 Adobe只有在需要解決常見弱點評分系統(CVSS)分數高的嚴重弱點幾個月後，才會發佈這些修正&#x200B;**&#x200B;**。 幾個月內不會發佈任何獨立的重大安全修正，且不會出現這類漏洞。 為協助確保儘快修復重大漏洞，Adobe除了累積安全性「 — p」版本外，還發行這些獨立的修正。 客戶在準備安裝完整累積式安全性版本時，可立即套用這些軟體作為臨時保護。

- **隔離安全性修補程式** — 從2027年1月開始，在延伸支援結束後，只在Adobe Commerce 2.4.4和2.4.5各自的[僅限安全性過渡期間](lifecycle-policy.md#security-only-transitional-period)內，發行個別非累積的[安全性修補程式](versioning-policy.md#isolated-security-patch)。 這些修補程式提供有限的安全性修正，不包含品質修正。 客戶必須在發行版本行上使用最新的安全性修補程式發行版本（最新的`-p`版本），因為孤立的安全性修補程式僅針對該版本進行測試。

- **安全性修補程式** — 自2027年1月起，[安全性修補程式](versioning-policy.md#security-patch-release) （`-p`發行版本）每月針對[標準或延伸支援](lifecycle-policy.md)中的所有Adobe Commerce發行行發行。 這些累積修補程式包含適用發行版本線的所有先前發行安全性、法規遵循和品質Hotfix。 為協助確保儘快修復重大漏洞，Adobe除了發行累積式安全性修補程式外，也會發行隔離的重要安全性修正（如適用）。

- **修補程式**—Adobe Commerce 2.4.x LTS發行系列的完整[修補程式](versioning-policy.md#patch-release) （3年支援期）每年都會發行。


- **Beta修補程式** — 每年都會發行適用於Adobe Commerce 2.4.x LTS發行系列的[Beta修補程式](versioning-policy.md#beta-patch-release)。

如需詳細資訊，請參閱下列行事曆。 現有政策下的發行遵循2026年行事曆。 2026年11月或12月未發行隔離的安全修補程式。 2027年行事曆顯示從2027年1月開始的每月`-pN`節奏。

>[!BEGINTABS]

>[!TAB 2026]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar.drawio -->

![2026 Adobe Commerce發行行事曆顯示安全性修補程式和隔離安全性修補程式（依月份顯示），11月或12月未發行隔離安全性修補程式。 含有相同資訊的資料表如下。](../assets/release/release-calendar.png)

+++以表格檢視2026年行事曆

| 發行日期 | 版本 | 安全性修補程式 | 隔離的安全性修補程式 |
| --- | --- | --- | --- |
| 一月 | 無 | 無 | 未發行任何專案 |
| 2 | 無 | 無 | 未發行任何專案 |
| 3月10日 | 2.4.9-beta1 | 2.4.8-p4， 2.4.7-p9， 2.4.6-p14， 2.4.5-p16， 2.4.4-p17 | 無 |
| 4月14日 | 無 | 無 | 未發行任何專案 |
| 5月12日 | 2.4.9 | 2.4.8-p5、2.4.7-p10、2.4.6-p15、2.4.5-p17、2.4.4-p18 | 無 |
| 6月9日 | 無 | 無 | 未排程 |
| 7月14日 | 無 | 無 | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 8月11日 | 無 | 無 | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 9月8日 | 無 | 無 | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 10月13日 | 2.4.10阿爾法 | 無 | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 11月10日 | 無 | 無 | 未發行隔離的安全性修補程式。 |
| 12月8日 | 無 | 無 | 未發行隔離的安全性修補程式。 |

+++

>[!TAB 2027]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar-2027.drawio -->

![2027 Adobe Commerce發行行事曆顯示2.4.4和2.4.5的每月安全性修補程式、選用的隔離式安全性修正程式和隔離式安全性修補程式。 含有相同資訊的資料表如下。](../assets/release/release-calendar-2027.png)

>[!NOTE]
>
>9月的Adobe Commerce `2.4.6-p24`和10月的`2.4.6-p25`為僅限安全性的版本，不提供新的品質修正。 2.4.6僅限安全性的過渡期從2027年9月1日到2028年5月31日止。

+++以表格檢視2027年行事曆

在標準或延伸支援中適用於發行版本時，可能會發行隔離的重要安全性修正。

| 發行日期 | 版本 | 安全性修補程式 | 隔離的安全性修補程式 | 隔離的重要安全性修正 |
| --- | --- | --- | --- | --- |
| 1月12 | 無 | 2.4.9-p1、2.4.8-p6、2.4.7-p11、2.4.6-p16 | 2.4.5, 2.4.4 | 如果適用 |
| 2月8日 | 無 | 2.4.9-p2， 2.4.8-p7， 2.4.7-p12， 2.4.6-p17 | 2.4.5, 2.4.4 | 如果適用 |
| 3月9日 | 無 | 2.4.9-p3、2.4.8-p8、2.4.7-p13、2.4.6-p18 | 2.4.5, 2.4.4 | 如果適用 |
| 4月13日 | 2.4.10-beta1 | 2.4.9-p4， 2.4.8-p9， 2.4.7-p14， 2.4.6-p19 | 2.4.5, 2.4.4 | 如果適用 |
| 5月11日 | 無 | 2.4.9-p5、2.4.8-p10、2.4.7-p15、2.4.6-p20 | 2.4.5, 2.4.4 | 如果適用 |
| 6月8日 | 2.4.10 | 2.4.9-p6、2.4.8-p11、2.4.7-p16、2.4.6-p21 | 無 | 如果適用 |
| 7月13日 | 無 | 2.4.10-p1、2.4.9-p7、2.4.8-p12、2.4.7-p17、2.4.6-p22 | 無 | 如果適用 |
| 8月10日 | 無 | 2.4.10-p2、2.4.9-p8、2.4.8-p13、2.4.7-p18、2.4.6-p23 | 無 | 如果適用 |
| 9月14日 | 無 | 2.4.10-p3、2.4.9-p9、2.4.8-p14、2.4.7-p19、2.4.6-p24 | 無 | 如果適用 |
| 10月12日 | 無 | 2.4.10-p4、2.4.9-p10、2.4.8-p15、2.4.7-p20、2.4.6-p25 | 無 | 如果適用 |
| 11月9日 | 無 | 無 | 無 | 如果適用 |
| 12月14 | 無 | 無 | 無 | 如果適用 |

+++

>[!ENDTABS]

>[!NOTE]
>
>延長支援修補程式僅適用於Adobe Commerce發行版本線上的客戶，其提供延長支援。 自2027年1月起，在[僅限安全性過渡期間](lifecycle-policy.md#security-only-transitional-period)內，只有發行行中的Adobe Commerce客戶才能使用隔離的安全性修補程式。

## 發行通知通道

Adobe會透過下列管道，通知客戶有關新修補程式發行的資訊：

- [Adobe安全性佈告欄和建議](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
- 電子郵件
- 產品內警示

>[!NOTE]
>
> 如需每個次要、修補程式和安全性版本的發行日期，以及定期支援結束的日期，請參閱[已發行版本](/help/release/versions.md)。
