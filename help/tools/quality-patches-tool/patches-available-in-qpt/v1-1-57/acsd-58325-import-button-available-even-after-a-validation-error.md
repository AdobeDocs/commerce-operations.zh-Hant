---
title: ACSD-58325：即使在驗證錯誤後也可使用[!UICONTROL Import]按鈕
description: 套用ACSD-58325修補程式以修正Adobe Commerce問題，此問題導致[!UICONTROL Import]按鈕在驗證錯誤後仍可使用。
feature: Data Import/Export
role: Admin, Developer
exl-id: 551a9ac7-9b7f-49b5-9255-2014c330fb07
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 601e4abe-d9bf-58de-a779-32ed6794dcbe
    internal-label: Data Import/Export
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '247'
ht-degree: 0%
---
# ACSD-58325：即使在驗證錯誤後也可使用[!UICONTROL Import]按鈕

ACSD-58325修補程式修正了在驗證錯誤後也可使用&#x200B;**[!UICONTROL Import]**&#x200B;按鈕的問題。 安裝[[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.57時，即可使用此修補程式。 修補程式ID為ACSD-58325。 請注意，問題已在Adobe Commerce 2.4.7中修正。

## 受影響的產品和版本

**已為Adobe Commerce版本建立修補程式：**
* Adobe Commerce （所有部署方法） 2.4.6-p3

**與Adobe Commerce版本相容：**
* Adobe Commerce （所有部署方法） 2.4.6 - 2.4.6-p8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## 問題

[!UICONTROL Import]按鈕即使在驗證錯誤後也可使用。

<u>要再現的步驟</u>：

1. 為產品匯入建立CSV檔案，該檔案中的影像名稱不正確。
1. 使用建立的CSV檔案建立排程產品匯入。
1. 等候執行排定的匯入。
1. 檢查&#x200B;**[!UICONTROL Scheduled Imports/Exports]**&#x200B;格線中的[!UICONTROL Last outcome]。

<u>預期結果</u>：

[!UICONTROL Last outcome]應為[!UICONTROL Failed]。

<u>實際結果</u>：

[!UICONTROL Last outcome]是[!UICONTROL Successful]。

## 套用修補程式

若要套用個別修補程式，請根據您的部署方法使用下列連結：

* Adobe Commerce或Magento Open Source內部部署： [!DNL Quality Patches Tool]指南中的[[!DNL Quality Patches Tool] >使用狀況](/help/tools/quality-patches-tool/usage.md)。
* 雲端基礎結構上的Adobe Commerce：雲端基礎結構上的Commerce指南中的[升級和修補程式>套用修補程式](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches)。


## 相關閱讀

若要進一步瞭解[!DNL Quality Patches Tool]，請參閱：

* [[!DNL Quality Patches Tool]：「工具」指南中，品質修補程式](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md)的自助服務工具。
