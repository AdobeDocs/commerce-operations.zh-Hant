---
title: 概觀： [!DNL Quality Patches Tool] (QPT) v1.1.87
description: 此小節提供[!DNL Quality Patches Tool] (QPT) v1.1.87中可用修補程式所修正問題的詳細說明。
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
TQID: 'https://experienceleague.adobe.com/5dv9zY4gAxNHypa5Jscb3yYzpRIKQo8gtmIPwSgrcHA'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 792a7e9b-6519-5e99-a913-56c3dd2408da
    internal-label: Quotes
  - id: 87a7991b-da7e-5440-875b-2c60830b183a
    internal-label: Quality Patches Tool
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: d9ced453-36f4-4eb5-b2f3-1d593e32476b
    internal-label: Account management
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: fd25b52e440ac2588bf5e7fb56d8bc9f3e236af4
workflow-type: tm+mt
source-wordcount: '762'
ht-degree: 0%
---
# 概觀： [!DNL Quality Patches Tool] (QPT) v1.1.87

此小節提供[!DNL Quality Patches Tool] (QPT) v1.1.87中可用修補程式所修正問題的詳細說明。

QPT v1.1.87包含下列修補程式：

1. **[AC-17867](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-17867.md)**：修正舊版[!DNL Redis]、[!DNL Valkey]、檔案及L1/L2快取設定在升級至Adobe Commerce 2.4.9後停止運作的問題。
1. **[ACP2E-5278](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5278.md)**：修正為進階報告匯出大型資料集失敗的問題。
1. **[ACP2E-5167](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5167.md)**：修正[!DNL Customer Grid]索引子在部署期間失效的問題，即使其設定未變更亦然，進而觸發不必要的完整重新索引。
1. **[ACP2E-5252](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5252.md)**：修正將特定商店檢視的產品儲存為許可權有限的管理員使用者時，即使已在&#x200B;**[!UICONTROL Global]**&#x200B;範圍設定其狀態且未變更，仍會停用該產品的問題。
1. **[ACP2E-5257](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5257.md)**：修正使用共用目錄之客戶將產品加入購物車速度緩慢的問題，尤其是在擁有大型產品目錄或許多共用目錄指派的商店中。
1. **[ACP2E-5375](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5375.md)**：修正相同資料庫資料表之訂閱的並行更新可能因資料庫死鎖或&#x200B;*觸發器已存在而失敗的問題*&#x200B;錯誤。
1. **[ACP2E-5305](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5305.md)**：修正建立或編輯稅率時出現PHP 8.5過時錯誤的問題。
1. **[ACP2E-5320](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5320.md)**：修正透過API更新的部分客戶帳戶會以預設值重設客戶屬性的問題，即使請求中未包含這些屬性亦然。
1. **[ACP2E-5346](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5346.md)**：修正即使更新僅變更帳戶欄位，客戶儲存的地址計數增加時，`updateCustomerV2`個GraphQL突變也需要更長時間回應的問題。
1. **[ACP2E-5367](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5367.md)**：修正客體訪客符合客戶區段而造成不必要的&#x200B;**[!UICONTROL Full Page Cache]**&#x200B;片段的問題。
1. **[ACP2E-5379](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5379.md)**：修正預覽包含變數的電子郵件範本時發生錯誤的問題。
1. **[ACP2E-5390](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5390.md)**：修正類別URL管理的問題，包括URL索引鍵變更後的過時存放區檢視URL路徑、將URL索引鍵重設為&#x200B;**[!UICONTROL Use Default Value]**&#x200B;時更新的URL路徑、在存放區中移動具有大量URL重寫的類別時失敗，以及遺失已移動類別及其子類別的URL路徑重新計算。
1. **[ACP2E-5326](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5326.md)**：修正將上層類別的&#x200B;**[!UICONTROL URL Key]**&#x200B;回覆成商店檢視預設值時，子類別URL路徑即使符合所有商店檢視所使用的值，仍會被覆寫的問題，除非子類別有自己的URL金鑰覆寫。
1. **[ACP2E-5411](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5411.md)**：修正未指派給公司的客戶的帳戶資訊會意外撤銷客戶在B2B網站上的作用中存取權杖的問題。
1. **[ACP2E-5441](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5441.md)**：修正&#x200B;**[!UICONTROL Display Product Prices in Catalog]**&#x200B;和&#x200B;**[!UICONTROL Display Shipping Amount]**&#x200B;皆設為&#x200B;**[!UICONTROL Including Tax]**&#x200B;時，GraphQL產品價格不含稅退貨的問題。
1. **[ACP2E-5477](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5477.md)**：修正同時處理類別許可權時，更新共用目錄可能會導致鎖定等待逾時的問題。
1. **[ACP2E-5457](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5457.md)**：修正客戶在並行訂單處理期間停用&#x200B;**[!UICONTROL Manage Stock]**&#x200B;時，無法完成產品結帳的問題。
1. **[ACP2E-5496](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5496.md)**：修正結帳顯示原始出貨費率，而非可議價報價之&#x200B;**[!UICONTROL Order Summary]**&#x200B;中議價$0.00出貨金額的問題。
1. **[ACP2E-5498](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5498.md)**：修正GraphQL要求設定購物車帳單或送貨地址時，省略電話號碼時遭到拒絕的問題，即使&#x200B;**[!UICONTROL Show Telephone]**&#x200B;設定為&#x200B;*選擇性*&#x200B;亦然。
1. **[ACP2E-5510](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5510.md)**：修正將索引子從&#x200B;**[!UICONTROL Update on Save]**&#x200B;切換至&#x200B;**[!UICONTROL Update by Schedule]**&#x200B;失敗的問題，並遺失必要的變更記錄檔資料表。
1. **[ACP2E-5522](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5522.md)**：修正當`X-Adobe-Company`標頭包含在請求中時，`updateCustomerV2` GraphQL突變不會為非預設網站上的客戶儲存客戶自訂屬性值的問題。
1. **[ACP2E-5532](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5532.md)**：修正GraphQL購物車作業在擁有許多客戶區段的商店中回應緩慢，以及根據客戶區段提供購物車價格規則折扣，且在購物車中新增或移除合格產品時未更新的問題。
1. **[ACP2E-3493](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-3493.md)**：修正`persistent_clear_expired` cron工作執行時未清除過期的永久性引號的問題。
1. **[ACP2E-5547](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5547.md)**：修正當商店檢視的產品屬性明確為空白時，目錄價格規則將產品價格降低為零的問題。
1. **[ACP2E-5550](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5550.md)**：修正當規則的優先順序相等時，可設定的產品變體未收到所有相符目錄價格規則折扣的問題。
1. **[ACP2E-5240](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5240.md)**：修正訂購期間發生錯誤時，部分存貨預留未結清的問題。
1. **[AC-15054](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-15054.md)**：修正未指派至目前網站的產品仍可新增至購物車及購買的問題。

使用左側的功能表，導覽至特定的修補程式頁面。
