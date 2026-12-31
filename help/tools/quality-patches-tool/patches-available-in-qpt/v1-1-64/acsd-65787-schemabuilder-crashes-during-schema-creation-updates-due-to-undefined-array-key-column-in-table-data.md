---
title: ACSD-65787：由於表格資料中未定義的陣列索引鍵「欄」，SchemaBuilder在結構描述建立或更新期間當機
description: 套用ACSD-65787修補程式，修正Adobe Commerce中在結構描述建立或更新期間，由於處理表格資料時未定義的陣列索引鍵「欄」而SchemaBuilder類別當機的問題。
feature: Backend Development, Deploy
role: Admin, Developer
exl-id: c01d1799-13fe-4657-a480-698efbe45a30
type: Troubleshooting
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '262'
ht-degree: 0%
---
# ACSD-65787：由於資料表資料中未定義的陣列索引鍵「資料行」，`SchemaBuilder`會在結構描述建立或更新期間當機

ACSD-65787修補程式修正了架構建立期間`SchemaBuilder`類別當機，或處理表格資料時由於未定義的陣列索引鍵「欄」而更新的問題。 安裝[[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.64時，即可使用此修補程式。 修補程式ID為ACSD-65787。 請注意，此問題已排程在Adobe Commerce 2.4.9中修正。

## 受影響的產品和版本

**已為Adobe Commerce版本建立修補程式：**

* Adobe Commerce （所有部署方法） 2.4.7-p5

**與Adobe Commerce版本相容：**

* Adobe Commerce （所有部署方法） 2.4.7-p5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## 問題

`SchemaBuilder`類別會在結構描述建立期間當機，或在處理資料表資料時由於未定義的陣列索引鍵「資料行」而更新。

<u>要再現的步驟</u>：

1. 執行以下命令：

```shell
bin/magento setup:upgrade
```

<u>預期結果</u>：

沒有錯誤。

<u>實際結果</u>：

```text
Error "Warning: Undefined array key "column" in SchemaBuilder.php on line 90
```

## 套用修補程式

若要套用個別修補程式，請根據您的部署方法使用下列連結：

* Adobe Commerce或Magento Open Source內部部署： [!DNL Quality Patches Tool]指南中的[[!DNL Quality Patches Tool] >使用狀況](/help/tools/quality-patches-tool/usage.md)。
* 雲端基礎結構上的Adobe Commerce：雲端基礎結構上的Commerce指南中的[升級和修補程式>套用修補程式](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches)。

## 相關閱讀

若要進一步瞭解[!DNL Quality Patches Tool]，請參閱：

* [[!DNL Quality Patches Tool]：「工具」指南中，品質修補程式](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md)的自助服務工具。
