---
title: 概觀： [!DNL Quality Patches Tool] (QPT) v1.1.86
description: 此小節提供[!DNL Quality Patches Tool] (QPT) v1.1.86中可用修補程式所修正問題的詳細說明。
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-11-30T21:53:49.912Z'
TQID: 'https://experienceleague.adobe.com/J8k5iVIqbropMH9MpVMYY8ebn3Qan3Do43GLyxzA0Qo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 3d633a3d9e4b54bb03796e3732607abdeaa72304
workflow-type: tm+mt
source-wordcount: '658'
ht-degree: 0%
---
# 概觀： [!DNL Quality Patches Tool] (QPT) v1.1.86

此小節提供[!DNL Quality Patches Tool] (QPT) v1.1.86中可用修補程式所修正問題的詳細說明。

QPT v1.1.86包含下列修補程式：

1. **[ACP2E-5046](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5046.md)**：修正在Admin中建立訂單時，重新整理頁面多次新增相同SKU的問題。
1. **[ACP2E-3094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3094.md)**：修正檢視或編輯具有許多許可權的類別的&#x200B;**[!UICONTROL Category Permissions]**&#x200B;時，可能導致瀏覽器無回應的問題。
1. **[ACP2E-5050](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5050.md)**：修正在Admin中檢視或儲存RMA時，**[!UICONTROL Action Logs]**&#x200B;報告中未顯示RMA號碼的問題。
1. **[ACP2E-5057](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5057.md)**：修正當&#x200B;**[!UICONTROL Catalog Price Scope]**&#x200B;設為&#x200B;**[!UICONTROL Website]**&#x200B;時，套件組合產品的[!DNL GraphQL]查詢傳回全域套件組合選項價格而非網站特定價格的問題。
1. **[ACP2E-5094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5094.md)**：修正設定`MAGENTO_DC_*`環境變數時頁面載入速度顯著變慢的問題。
1. **[ACP2E-5071](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5071.md)**：修正購物者的購物車已包含完整可用數量時，產品頁面上不一定會顯示庫存無法使用訊息的問題。
1. **[ACP2E-5061](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5061.md)**：修正類別銷售規則無法將AND條件與符合數個值之任一值的條件結合的問題。
1. **[ACP2E-5134](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5134.md)**：修正從公司的共用目錄移除套件組合中包含的產品後，該套件組合產品會留在購物車中，並在購物車和結帳期間發生錯誤的問題。
1. **[ACP2E-5118](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5118.md)**：修正停用&#x200B;**[!UICONTROL Translations]**&#x200B;快取時，[!DNL Page Builder]預覽未呈現的問題。
1. **[ACP2E-5146](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5146.md)**：修正當其他網站上的客戶與管理員使用者具有相同的ID時，管理員使用者受限於特定網站無法刪除客戶的問題。
1. **[ACP2E-5176](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5176.md)**：修正透過Google Tag Manager傳送至Google Analytics 4的電子商務事件使用Universal Analytics格式並忽略數個結帳事件的問題。
1. **[ACP2E-5185](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5185.md)**：修正移動類別樹狀結構中的類別時，會顯示「發生類別移動錯誤」錯誤，或當存放區有多個URL重寫時，需要幾分鐘才能完成的問題。
1. **[ACP2E-4191](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4191.md)**：修正停用EAV型別和屬性快取時，特定REST API要求進入無限回圈的問題。
1. **[ACP2E-4973](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4973.md)**：修正從&#x200B;**[!UICONTROL In-Store Delivery]**&#x200B;切換至其他傳遞方式時，無法從購物車中清除相關商店位址的問題。
1. **[ACP2E-5254](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5254.md)**：修正當客戶開啟請購單清單，直到快取清除為止，產品未顯示的問題。
1. **[ACP2E-5221](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5221.md)**：修正在多個商店和客戶群組的安裝中啟用&#x200B;**[!UICONTROL Quick Order]**&#x200B;時，**[!UICONTROL Catalog Product Permissions]**&#x200B;索引子需要更長時間的問題。
1. **[ACP2E-5248](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5248.md)**：修正在PHP 8.5上開啟&#x200B;**[!UICONTROL Add Product]**&#x200B;頁面時，沒有&#x200B;**[!UICONTROL Edit Product Status]**&#x200B;許可權的Admin使用者會看到&#x200B;*null作為陣列位移*&#x200B;過時錯誤的問題。
1. **[ACP2E-5245](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5245.md)**：修正新註冊客戶第一次訂購時使用相同地址進行運送和帳單時，在下次結帳期間看到該地址列示兩次的問題。
1. **[ACP2E-5268](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5268.md)**：修正當&#x200B;**[!UICONTROL Enable Frontend Resize]**&#x200B;設為&#x200B;**[!UICONTROL No]**&#x200B;時，建立可設定產品失敗的問題。
1. **[ACP2E-5280](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5280.md)**：修正啟用&#x200B;**[!UICONTROL Category Permissions]**&#x200B;時，客戶在登入時遇到錯誤的問題。
1. **[ACP2E-3752](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3752.md)**：修正建立許多產品匯入作業時，產品匯入處理擲回錯誤&#x200B;*警告：未定義的陣列索引鍵&quot;apply_to&quot;*&#x200B;的問題。
1. **[ACP2E-5295](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5295.md)**：修正平行產品價格重新索引在同一個處理程式中的&#x200B;**[!UICONTROL Inventory]**&#x200B;索引器之後執行時失敗，並出現錯誤`Fail in child process`的問題。
1. **[ACP2E-5298](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5298.md)**：修正對購物車價格規則具有僅限檢視存取權的管理員使用者可以產生或刪除優惠券代碼的問題。
1. **[ACP2E-5333](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5333.md)**：修正重新整理客戶區段的問題，該客戶區段具有使用&#x200B;**[!UICONTROL is not]**&#x200B;運運算元的&#x200B;**[!UICONTROL Total Number of Orders]**&#x200B;條件，以及一或多個值的值失敗，並出現錯誤&#x200B;*指定了未知的運運算元*。
1. **[ACP2E-5425](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5425.md)**：修正客戶收到相同訂單的重複訂單確認電子郵件的問題。

使用左側的功能表，導覽至特定的修補程式頁面。
