---
title: ACSD-67347：使用優惠券代碼時，訂單失敗並出現「無法取得鎖定」錯誤
description: 將ACSD-67347修補程式套用至Adobe Commerce問題，該問題發生在優惠券代碼包含特殊字元（例如BIT/123456）且啟用檔案鎖定時，訂單失敗並出現「無法取得鎖定」錯誤。
feature: Checkout, Shopping Cart
role: Admin, Developer
type: Troubleshooting
exl-id: a439e163-8b09-456c-91bd-6ee67528744e
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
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
source-wordcount: '335'
ht-degree: 0%
---
# ACSD-67347：訂單失敗並出現&#x200B;*使用優惠券代碼時無法取得鎖定*&#x200B;錯誤

ACSD-67347修補程式修正了當優惠券代碼包含特殊字元（例如，BIT/123456）且啟用檔案鎖定時，訂單失敗並出現&#x200B;*無法取得鎖定*&#x200B;錯誤的問題。 安裝[[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69時，即可使用此修補程式。 修補程式ID為ACSD-67347。 請注意，此問題已排程在Adobe Commerce 2.4.9中修正。

## 受影響的產品和版本

**已為Adobe Commerce版本建立修補程式：**

* Adobe Commerce （所有部署方法） 2.4.5-p12

**與Adobe Commerce版本相容：**

* Adobe Commerce （所有部署方法） 2.4.5-p11 - 2.4.5-p13

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## 問題

使用含特殊字元的優惠券且啟用檔案鎖定時，訂單失敗並出現&#x200B;*無法取得鎖定*&#x200B;錯誤。

<u>要再現的步驟</u>：

1. 安裝2.4-develop。
1. 在`env.php`檔案中設定檔案鎖定組態：

   ```text
   'lock' => [
           'provider' => 'file',
           'config' => [
               'path' => '/Users/awijesooriya/sites/acsd15194dev/locks'
           ]
       ],
   ```

1. 使用優惠券代碼格式： *BIT/123456*，以優惠券建立購物車規則。
1. 建立簡單的產品。
1. 將產品新增到購物車並套用優惠券代碼。
1. 繼續結帳並下訂單。

<u>預期結果</u>：

已成功下訂單，因為建立優惠券代碼沒有限制。

<u>實際結果</u>：

無法下訂單。 出現下列錯誤： *無法取得鎖定。*

```text
File "/Users/test/sites/test/locks/coupon_code_123/abc" cannot be opened Warning!fopen(/Users/test/sites/test/locks/coupon_code_123/abc): Failed to open stream: No such file or directory
```

## 套用修補程式

若要套用個別修補程式，請根據您的部署方法使用下列連結：

* Adobe Commerce或Magento Open Source內部部署： [!DNL Quality Patches Tool]指南中的[[!DNL Quality Patches Tool] >使用狀況](/help/tools/quality-patches-tool/usage.md)。
* 雲端基礎結構上的Adobe Commerce：雲端基礎結構上的Commerce指南中的[升級和修補程式>套用修補程式](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches)。

## 相關閱讀

若要進一步瞭解[!DNL Quality Patches Tool]，請參閱：

* [[!DNL Quality Patches Tool]：「工具」指南中，品質修補程式](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md)的自助服務工具。
