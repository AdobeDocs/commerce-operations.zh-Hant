---
title: 使用品質修補工具檢查Adobe Commerce問題的修補程式
description: 本文提供品質修補工具(QPT)的概觀，以及說明其使用方式的資源連結。
feature: Tools and External Services
role: Admin
exl-id: 4d651c3c-95ad-4b53-bf77-92758acb795d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
subfeature_v2:
  - id: 618ab558-d6ad-5352-99d6-d5702c6fdf80
    internal-label: Tools and External Services
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: a3013213045d429e3534415b035c1967d5f57d72
workflow-type: tm+mt
source-wordcount: '456'
ht-degree: 0%
---
# 使用品質修補工具檢查Adobe Commerce問題的修補程式

本文提供品質修補工具(QPT)的概觀，以及說明其使用方式的資源連結。

## 受影響的產品和版本

* Adobe Commerce內部部署，所有[支援的版本](https://www.adobe.com/content/dam/cc/en/legal/terms/enterprise/pdfs/Adobe-Commerce-Software-Lifecycle-Policy.pdf)
* 雲端基礎結構上的Adobe Commerce，所有[支援的版本](https://www.adobe.com/content/dam/cc/en/legal/terms/enterprise/pdfs/Adobe-Commerce-Software-Lifecycle-Policy.pdf)

## 什麼是品質修補工具

[品質修補工具](https://github.com/magento/quality-patches) (QPT)是由Adobe和Magento Open Source社群開發的個別修補程式。

它可讓您：

* 套用封裝內含的品質修補程式
* 回覆先前套用的修補程式
* 檢視已安裝Adobe Commerce版本可用的品質修補程式的一般資訊。

以下是您可以取得狀態表以檢視可用修補程式的範例：

![品質修補程式工具狀態表，顯示可用的修補程式及其安裝狀態](/help/assets/tools/status_table.png)

此工具旨在協助您針對使用Adobe Commerce時可能遇到的問題自助提供修補程式，或輕鬆套用Adobe Commerce支援人員建議的修補程式。

>[!NOTE]
>
>QPT僅適用於品質修補程式。 [Magento安全性中心](/help/release/release-notes/overview.md)提供安全性修補程式。

## Quality Patches Tool提供的修補程式

如需可用的修補程式清單，請參閱開發人員檔案中的[品質修補程式工具](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=zh-Hant)。

## 如何安裝及使用品質修補工具

雲端基礎結構上的Adobe Commerce內部部署和Adobe Commerce的安裝和使用命令不同，因為對於雲端，QPT套件包含在ece-tools套件中。

### 如何在Adobe Commerce內部部署安裝及使用QPT

請參考開發人員檔案中的[軟體更新指南>修補](/help/tools/quality-patches-tool/usage.md)，瞭解如何安裝及使用QPT來套用及還原修補程式的詳細資訊。

### 如何在雲端基礎結構上安裝和使用適用於Adobe Commerce的QPT

如需如何在雲端基礎結構上安裝和使用QPT來套用及還原Adobe Commerce修補程式的詳細資訊，請參閱我們的開發人員檔案中的[Cloud for Adobe Commerce >套用修補程式](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches)。

## 相關閱讀

* 品質修補程式工具發行說明 {#quality-patches-tool-release-notes}
  * [品質修補工具v1.0.3-1.0.26發行說明](/help/tools/quality-patches-tool/quality-patches-tool-release-notes/release-notes-1-0-x.md)
  * [品質修補工具v1.1.0 - 1.1.X發行說明](/help/tools/quality-patches-tool/quality-patches-tool-release-notes/release-notes-1-1-x.md)
* [如何套用Adobe](https://experienceleague.adobe.com/zh-hant/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/how-to-apply-a-composer-patch-provided-by-magento)在&#x200B;_Adobe支援與工具指南_&#x200B;中提供的撰寫器修補程式。
