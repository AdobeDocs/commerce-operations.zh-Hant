---
title: 品質修補工具v1.0.3-1.0.26發行說明
description: 瞭解Adobe Commerce可用的修補程式及其解決的問題。
type: Troubleshooting
autotag-review: '2026-05-29T17:40:45.034Z'
TQID: 'https://experienceleague.adobe.com/HHiR-UPHRK-dZCKE9L6H1bfm4hykrOgYsBm-XJv8zyE'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 869b216eb9aa41d61dccc2c4cfa2cb65e24212dc
workflow-type: tm+mt
source-wordcount: '5402'
ht-degree: 0%
---
# 品質修補工具v1.0.3-1.0.26發行說明

[[!DNL Quality Patches Tool]](https://github.com/magento/quality-patches)提供由Adobe和Magento Open Source社群開發的個別修補程式。 它可讓您套用、還原和檢視已安裝的Adobe Commerce版本可用的所有個別修補程式的一般資訊。 無論修補程式的開發者是誰，您都可以將修補程式套用至Adobe Commerce和Magento Open Source專案。 例如，您可以將社群開發的修補程式套用至Adobe Commerce專案。

>[!INFO]
>
>如需將修補程式套用至您的Adobe Commerce專案的指示，請參閱[套用修補程式](https://experienceleague.adobe.com/docs/commerce-operations/tools/quality-patches-tool/usage.html?lang=zh-Hant#apply-individual-patches)。 請參閱「軟體更新指南」中的[[!DNL Quality Patches Tool]：搜尋修補程式](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=zh-Hant)，以檢視已發行修補程式的完整清單。

>[!INFO]
>
>如需Magento Open Source社群所建立[!DNL quality patches]的相關資訊，請參閱[發行說明](https://github.com/magento/quality-patches/blob/master/community-release-notes.md)。

## v1.0.26 {#v1-0-26}

* **MDVA-38468** （*適用於Adobe Commerce >=2.3.2 &lt;=2.3.5-p2*） — 修正儲存CMS頁面時的錯誤： *已有相同識別碼PAGE_ID的專案*。
* **MDVA-34680** (*適用於Adobe Commerce >=2.3.6 &lt;=2.3.7 || >=2.4.1 &lt;2.4.3*) — 修正客戶格線中客戶帳戶建立時間未正確篩選的問題。
* **MDVA-37068** （*適用於Adobe Commerce >=2.3.1 &lt;2.4.4*） — 修正當購物車只有虛擬產品時顯示錯誤稅率的問題。
* **MDVA-38608** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修正重新索引未成功完成時暫時資料表未刪除的問題。
* **MDVA-38308** (*適用於Adobe Commerce >=2.3.5 &lt;=2.3.6-p1 || >=2.4.0 &lt;=2.4.1-p1 || >=2.4.2 &lt;2.4.4*) — 修正將[!DNL Vimeo]影片新增至產品的相關問題。

## v1.0.25 {#v1-0-25}

* **MDVA-37916** （*適用於Adobe Commerce >=2.3.6 &lt;2.4.3*） — 修正使用[!DNL Paypal Payment Advanced]方法時客戶未進入付款確認頁面的問題。
* **MDVA-37082** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修正儲存分組產品的自訂庫存時導致產品在前端無存貨的問題。
* **MDVA-36572** （*適用於Adobe Commerce >=2.3.5 &lt;2.4.3*） — 修正銷退折讓單更新不再導致資料庫中重複產品預訂更新的問題。
* **MDVA-38132** （*適用於Adobe Commerce >=2.3.3 &lt;2.4.3*） — 修正因&#x200B;*太多重新導向*&#x200B;錯誤而無法存取管理員面板的問題。
* **MDVA-38270** （*適用於Adobe Commerce >=2.4.1 &lt;2.4.3*） — 修正GraphQL訂單總計中遺失禮卡資訊的問題。

## v1.0.24 {#v1-0-24}

* **MDVA-37779** （*適用於Adobe Commerce >=2.4.2 &lt;=2.4.4*） — 修正當網站ID與商店ID不一致時，透過GraphQL將可設定產品加入購物車的問題。
* **MDVA-36832** （*適用於Adobe Commerce >=2.3.4 &lt;=2.4.2-p1*） — 修正當檢視寬度為768px時，影像在頁面上重複的問題。
* **MDVA-37874** (*適用於Adobe Commerce >=2.3.6 &lt;=2.3.7 || >=2.4.1 &lt;=2.4.2-p1*) — 修正&#x200B;*整個購物車*&#x200B;的固定折扣金額不正確套用至包含多個選項的套件組合產品的問題。
* **MDVA-37913** （*適用於Adobe Commerce >=2.3.0 &lt;=2.4.0-p1*） — 修正透過API更新可下載產品時，可下載連結消失的問題。
* **MDVA-34330** （*適用於Adobe Commerce >=2.3.1 &lt;=2.4.2-p1*） — 修正「訂單」格線中的訂單未根據管理員時區進行篩選的問題。

## v1.0.23 {#v1-0-23}

* **MDVA-37478** （*適用於Adobe Commerce >=2.3.0 &lt;=2.3.7*） — 修正針對透過REST API以&#x200B;*帳戶付款*&#x200B;付款方式下的訂單，Adobe Commerce建立部分發票時擲回錯誤的問題。
* **MDVA-37362** （*適用於Adobe Commerce >=2.3.4 &lt;=2.4.2-p1*） — 修正GraphQL回應中可設定的產品選項值和變數屬性值為空白的問題。
* **MDVA-37288** （*適用於Adobe Commerce 2.4.2*） — 修正GraphQL要求後傳回錯誤層級價格的問題。
* **MDVA-37225** （*適用於Adobe Commerce >=2.4.1 &lt;=2.4.2-p1*） — 修正當匯入SKU中有整數值時快速建立訂單期間上傳程式卡住的問題。
* **MDVA-37224** （*適用於Adobe Commerce >=2.3.3 &lt;=2.4.2-p1*） — 修正客戶無法針對購物車中其他產品的[!DNL PayFlow Pro]可轉讓報價付款的問題。
* **MDVA-36286** （*適用於Adobe Commerce >=2.3.6 &lt;=2.4.2-p1*） — 修正若同一SKU在子類別中有不同位置，頁面產生器產品Widget預覽會中斷的問題。
* **MDVA-30186** （*適用於Adobe Commerce >=2.3.4 &lt;=2.3.5-p2， >=2.4.0 &lt;=2.4.0-p1， >=2.4.2 &lt;=2.4.2-p1*） — 修正GraphQL回應中，屬性選項是依選項值排序而非屬性專案計數的問題。

## v1.0.22 {#v1-0-22}

* **MDVA-36718** （*適用於Adobe Commerce >=2.3.0 &lt;=2.4.2*） — 修正透過API變更舊自訂選項後仍留存的問題。
* **MDVA-35773** (*適用於Adobe Commerce >=2.3.6 &lt;=2.3.6-p1 || >=2.4.1 &lt;=2.4.2*) — 修正發票上100%折扣訂單的「總計」未顯示為零的問題。
* **MDVA-36833** （*適用於Adobe Commerce 2.4.2*） — 修正將部分產品排除在共用目錄外後，搜尋結果為每頁顯示隨機產品數的問題。
* **MDVA-37182** （*適用於Adobe Commerce >=2.4.1 &lt;=2.4.2*） — 修正[!DNL Elasticsearch]版本6和版本7中取得不正確搜尋結果的問題。
* **MDVA-36253** （*適用於Adobe Commerce >=2.4.0 &lt;=2.4.1-p1*） — 修正刪除專案後，迷你購物車中顯示錯誤小計的問題。
* **MDVA-36853** （*適用於Adobe Commerce 2.4.2*） — 修正載入大型媒體集時未顯示影像的問題。

## v1.0.21 {#v1-0-21}

* **MDVA-34665** （*適用於Adobe Commerce >=2.3.4 &lt;=2.3.4-p2*） — 修正類別頁面上遺失套件產品的問題。
* **MDVA-36615** （*適用於Adobe Commerce 2.4.2*） — 修正Admin產品格線中產品計數不正確的問題。
* **MDVA-36464** （*適用於Adobe Commerce >=2.4.0 &lt;=2.4.2*） — 修正電子郵件通知設定在商店檢視層級無法運作的問題。
* **MDVA-36138** （*適用於Adobe Commerce ^2.3.2*） — 修正未調整送貨價格，且購物車中並非所有專案都符合免運費購物車規則時，向客戶顯示完整送貨價格的問題。
* **MDVA-36424** (*適用於Adobe Commerce >=2.3.0 &lt;=2.3.3-p1 || >=2.0.0 &lt;2.2.0*) — 修正當後端基底URL與店面基底URL不同時，附加至頁面產生器元素的媒體影像在內容重複編輯時消失的問題。
* **MDVA-35984** （*用於Adobe Commerce ^2.4.0*） — 修正建立相同產品的多次並行出貨後，產品數量和可銷售數量不正確的問題。

## v1.0.20 {#v1-0-20}

* **MDVA-36170** （*適用於Adobe Commerce >=2.3.4 &lt;2.4.2*） — 這修正了使用類別快取標籤，GraphQL查詢未快取的問題。
* **MDVA-33168** （*適用於Adobe Commerce >=2.3.3 &lt;2.4.2*） — 修正透過API更新產品屬性時，所有其他屬性會變更為空值的問題。
* **MDVA-19640** （*適用於Adobe Commerce >=2.3.0*） — 修正[!DNL Advanced Reporting]未顯示任何資料的問題。
* **MDVA-11189** （*適用於Adobe Commerce >=2.3.0 &lt;2.3.5*） — 修正匯入CSV檔案以更新產品庫存後，`cataloginventory_stock`表格中的列會遭到刪除的問題。
* **MDVA-26639** （*適用於Adobe Commerce >=2.3.3-p1 &lt;2.3.6*） — 修正若建立新的訂單確認電子郵件範本，訂單郵件中遺失訂單專案的問題。
* **MDVA-15546** （*適用於Adobe Commerce >=2.3.0*） — 修正建立訂單後，例外狀況記錄中顯示&#x200B;*Column entity_id where子句模稜兩可的*&#x200B;錯誤的問題。
* **MDVA-21095** （*適用於Adobe Commerce >=2.3.0 &lt;2.3.5*） — 修正大量屬性值更新後查詢`INSERT INTO search_tmp`未結束的問題。
* **MDVA-23845** （*適用於Adobe Commerce >=2.3.2-p2 &lt;2.3.5*） — 修正啟用JavaScript縮制後無法預覽電子郵件範本的問題。
* **MDVA-22026** （*適用於Adobe Commerce >=2.3.2 &lt;2.3.4*） — 修正從CSV檔案匯入產品（包括來自外部URL的影像）失敗的問題。
* **MDVA-22383** （*適用於Adobe Commerce >=2.3.0 &lt;2.3.4*） — 修正儲存產品需花很長時間且分頁的問題。
* **MC-41359** （*適用於Adobe Commerce >=2.3.6-p1 &lt;2.3.7， >=2.4.2 &lt;2.4.3*） — 修正SameSite Cookie引數設定不正確的問題。

## v1.0.19 {#v1-0-19}

* **MDVA-33614** （*適用於Adobe Commerce 2.4.1*） — 修正頁面產生器擲回下列錯誤的問題： *起始頁面產生器時發生錯誤。 請洽詢您的技術支援連絡人。*
* **MDVA-35356** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修正取消部份開立商業發票後的商店信用退款不正確的問題。
* **MDVA-33289** （*適用於Adobe Commerce >=2.4.0 &lt;2.4.3*） — 修正結帳期間帳單地址UI顯示原始JavaScript程式碼（如果已啟用[!DNL Google Tag Manager]）的問題。
* **MDVA-35982** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修正管理員使用者受限於特定網站時，無法為相同網站上的訂單建立出貨的問題。
* **MDVA-35155** （*適用於Adobe Commerce >=2.3.0 &lt;2.3.6*） — 修正選項標題變更時無法購買套件組合產品的問題。
* **MDVA-35910** （*適用於Adobe Commerce >=2.4.1 &lt;2.4.3*） — 修正停用「登入為客戶」功能後無法建立新客戶帳戶的問題。
* **MDVA-34474** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修正使用API將產品新增至請購單清單的問題。
* **MDVA-34591** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修正&#x200B;*最大數量折扣套用至*&#x200B;和&#x200B;*折扣數量步驟（購買X）*&#x200B;的購物車規則折扣計算錯誤的問題。
* **MDVA-33704** （*適用於Adobe Commerce >=2.4.0 &lt;2.4.3*） — 修正&#x200B;*店內提貨*&#x200B;送貨選項未顯示的問題，儘管已設定為可用。
* **MDVA-34928** （*適用於Adobe Commerce >=2.3.5 &lt;2.3.5-p2*） — 修正從付款中移除市集點數後，頁面載入器會無限期顯示的問題。
* **MDVA-35254** （*適用於Adobe Commerce >=2.3.1 &lt;2.4.3*） — 修正簽出期間驗證碼的問題。
* **MDVA-35569** （*適用於Adobe Commerce >=2.3.4 &lt;2.4.2*） — 修正指定狀態時GraphQL回應中未填入&#x200B;*已修正產品稅捐*&#x200B;欄位的問題。
* **MDVA-35847** （*適用於Adobe Commerce >=2.4.1 &lt;2.4.3*） — 修正使用自訂客戶屬性時「公司使用者」表單中斷的B2B問題。
* **MDVA-31307** （*適用於Adobe Commerce >=2.4.0 &lt;2.4.2*） — 修正因快取區塊的動態CSP白名單發生問題，導致某些類別出現&#x200B;*記憶體不足*&#x200B;錯誤的問題。

## v1.0.18 {#v1-0-18}

* **MDVA-32655** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.3*） — 刪除數個產品後，將消費者`quoteItemCleaner`的不正確&#x200B;*進行中*&#x200B;訊息狀態修正為正確的&#x200B;*完成*&#x200B;訊息。
* **MDVA-34102** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修正「產品網格」和「管理」區域中「編輯產品」頁面上已停用產品的預設庫存量為零。
* **MDVA-35286** （*適用於Adobe Commerce >=2.4.0 &lt;2.4.2*） — 修正客戶在購物車中捆綁產品，並從多個地址簽出切換為單一頁面簽出時發生錯誤的問題。
* **MDVA-35312** （*適用於Adobe Commerce >=2.4.1-p1 &lt;2.4.2*） — 修正空白GraphQL請求時的回應代碼500。
* **MDVA-34189** （*適用於Adobe Commerce >=2.3.4 &lt;2.4.3*） — 載入管理類別頁面時，修正[!DNL Visual Merchandiser]個查詢的503個第一個位元組逾時。
* **MDVA-34695** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.1*） — 刪除類別後修正負值`children_count`。

## v1.0.17 {#v1-0-17}

* **MDVA-34012** （*適用於Adobe Commerce >=2.3.1 &lt;2.4.3*） — 修正套用排程變更後，*使用預設值*&#x200B;核取方塊被清除的問題。 一旦排程的變更不再有效，問題就會出現。
* **MDVA-35064** （*適用於Adobe Commerce >=2.3.3 &lt;2.4.3*） — 修正無法針對透過API建立的可設定產品產生URL重寫的問題。
* **MDVA-34943** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正快速訂購快取先前輸入SKU的問題。
* **MDVA-35197** （*適用於Adobe Commerce >=2.3.5 &lt;2.4.0*） — 修正先前新增的產品無存貨時，使用GraphQL新增購物車時出現錯誤的問題。
* **MDVA-34850** （*適用於Adobe Commerce >=2.3.1 &lt;2.4.0*） — 修正可設定產品無庫存選項未顯示而非顯示為刪除的問題。
* **MDVA-34867** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修正排程更新之條件欄位集值未儲存的問題。
* **MDVA-35092** （*適用於Adobe Commerce >=2.3.5 &lt;2.4.3*） — 修正使用者因已棄用[!DNL Vimeo] API而無法新增[!DNL Vimeo]視訊的問題。

## v1.0.16 {#v1-0-16}

* **MDVA-33453** （*適用於Adobe Commerce >=2.3.6 &lt;2.4.3*） — 修正如果相符產品對每個網站的價格不同，頁面產生器產品內容型別預覽會中斷的問題。
* **MDVA-32634** （*用於Adobe Commerce ^2.3.1*） — 修正指派給所有存放區的類別`url_path`在階層中移動類別後未變更的問題。
* **MDVA-33344** （*用於Adobe Commerce ^2.3.0*） — 修正使用硬式編碼`rma_item`實體預設屬性集ID而非資料庫值的問題。
* **MDVA-34192** （*適用於Adobe Commerce >=2.3.4 &lt;2.4.3*） — 修正無法使用dd/mm/yyyy格式修改/指定客戶出生日期的問題。
* **MDVA-34847** （*適用於Adobe Commerce ^2.3.0*） — 修正具有自訂許可權之管理員使用者在管理集合中，SQL條件的SQL存放區ID型別轉換為整數。
* **MDVA-34886** （*用於Adobe Commerce ^2.3.2*） — 修正當&#x200B;*權重*&#x200B;產品屬性設定為可搜尋時，搜尋無法傳回結果的問題。

## v1.0.15 {#v1-0-15}

* **MDVA-33559** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修正[!DNL PayPal Payflow Pro]付款失敗且發生重新導向引數清單格式錯誤的問題。
* **MDVA-34023** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修正錯誤&#x200B;*沒有這類具有addressId*&#x200B;的實體在訪客的瀏覽器上隨機顯示的問題。
* **MDVA-32759** (*適用於Adobe Commerce >=2.3.1 &lt;2.4.3 （含B2B擴充功能）*) — 修正共用目錄刪除現有層級定價的問題。
* **MDVA-33482** （*用於Adobe Commerce ^2.3.5*） — 修正針對部份商業發票產生「銷退折讓單」，導致對訂單總額計稅，而非該部份商業發票計稅的問題。
* **MDVA-33393** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正錯誤&#x200B;*所提供的國家/地區識別碼不存在*。
* **MDVA-33632** （*適用於Adobe Commerce >=2.3.0 &lt;2.3.7*） — 提供例外狀況訊息&#x200B;*此產品無庫存*&#x200B;的修正，現在會在嘗試重新訂購無庫存產品時向管理員使用者顯示。
* **MDVA-34469** （*適用於Adobe Commerce >=2.4.1 &lt;2.4.2*） — 修正使用多個商店檢視時，客戶購物車上GraphQL突變失敗的問題。
* **MDVA-33976** （*適用於Adobe Commerce >=2.3.0 &lt;2.3.7*） — 修正從套件產品移除第二個選項後，在店面顯示套件產品無存貨的問題。
* **MDVA-33894** (*適用於Adobe Commerce >=2.4.0 &lt;2.4.1 （含B2B擴充功能）*) — 修正快速訂購功能的多個問題，包括新增和移除多個產品以及SKU區分大小寫。
* **MDVA-27664** （*適用於Adobe Commerce >=2.3.4 &lt;2.3.6*） — 修正客戶登錄檔單中顯示錯誤的問題： *錯誤 — 出生日期不應晚於今天。*
* **MDVA-33970** （*適用於Adobe Commerce >=2.3.4 &lt;2.4.2*） — 修正當價格屬性的範圍設定為網站時，銷退折讓單中有錯誤貨幣符號的問題。
* **MDVA-33992** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正結帳時B2B特殊價格顯示不正確的問題。
* **MDVA-34100** (*適用於Adobe Commerce >=2.3.4 &lt;2.4.2 （具有B2B副檔名）*) — 修正無法從公司結構頁面建立公司帳戶的問題。

## v1.0.14 {#v1-0-14}

* **MDVA-31969** （*適用於Adobe Commerce >=2.3.3 &lt;2.3.5， >=2.4.0 &lt;2.4.2*） — 修正從CSV檔案匯入產品後重複影像的問題。
* **MDVA-33382** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正從類別移除產品後，索引子失效的問題。
* **MDVA-28511** （*適用於Adobe Commerce >=2.3.5 &lt;2.3.6*） — 修正Name欄位包含特定字元（如重音大寫字母）時無法完成[!DNL PayPal]結帳的問題。
* **MDVA-31519** （*適用於Adobe Commerce >=2.3.5 &lt;2.3.6*） — 修正使用全網站銷售規則時，訪客結帳中的等待逾時問題。
* **MDVA-33281** （*適用於Adobe Commerce >=2.3.4 &lt;2.3.6*） — 修正`inventory:reservation:list-inconsistencies`中由於SKU引數型別錯誤而發生嚴重錯誤的問題。
* **MDVA-24201** （*適用於Adobe Commerce >=2.3.0 &lt;2.3.5*） — 修正除非手動重新編列索引，否則價格無法反映排程購物車價格規則的問題。
* **MDVA-32694** (*適用於Adobe Commerce >=2.3.0 &lt;2.3.6 || >= 2.4.0 &lt;2.4.2*) — 修正管理員使用者無法將產品新增至可轉讓報價單（如果產品與非預設商店有關）的問題。
* **MDVA-33516** （*適用於Adobe Commerce >=2.3.0 &lt;2.3.6*） — 修正編輯請購單清單中的套件組合產品導致錯誤的問題。
* **MDVA-33975** （*適用於Adobe Commerce >=2.3.4 &lt;2.4.2*） — 修正GraphQL要求中有關價格計算的多個問題。

## v1.0.13 {#v1-0-13}

* **MDVA-30858** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正&#x200B;**報告** > **銷售** > **[!DNL PayPal]**&#x200B;結算下未如預期提供[!DNL PayPal]結算報告的問題。
* **MCP-87** （*適用於Adobe Commerce >=2.3.1 &lt;2.4.2*） — 改善大型設定檔的類別產品和庫存索引器的索引時間。
* **MDVA-33106** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正執行cron `run`命令後清除重新排程產品變更的問題。
* **MDVA-19391** （*適用於Adobe Commerce >=2.3.0 &lt;2.3.5*） — 修正`analytics_collect_data`因`catalog_category_entity_text`表格中有NULL描述記錄而發生錯誤的問題。
* **MDVA-20376** （*適用於Adobe Commerce >=2.3.2 &lt;2.3.4*） — 修正下單後登入客戶的`exception.log`中&#x200B;*沒有customerId = 1*&#x200B;這類實體錯誤的問題。
* **MDVA-23764** （*適用於Adobe Commerce >=2.3.2 &lt;2.3.5*） — 修正`JsFooterPlugin.php`中影響動態區塊顯示的錯誤。
* **MDVA-13203** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正完整重新索引後出現&#x200B;*完整性限制違規search_tmp_ table*&#x200B;錯誤的問題。
* **MDVA-23426** （*適用於Adobe Commerce >=2.3.3 &lt;2.3.5*） — 修正Adobe Commerce傳送的通知電子郵件包含空白內文，且內容已新增為附件的問題。
* **MDVA-22150** （*適用於Adobe Commerce >=2.3.1 &lt;2.3.4*） — 修正購物車中擁有可設定產品且已套用優惠券的客戶無法在Admin中登入該可設定產品的問題。
* **MDVA-32545** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正從管理員建立訂單時未自動送出發票的問題。
* **MDVA-32714** （*適用於Adobe Commerce >=2.3.4 &lt;2.4.1*） — 修正GraphQL產品查詢中客戶群組價格無法正常運作的問題。

## v1.0.12 {#v1-0-12}

* **MDVA-31399** （*適用於Adobe Commerce >=2.3.2 &lt;2.4.2*） — 新增&#x200B;*小計(包括 稅捐)*&#x200B;價格規則條件的選項。
* **MDVA-31236** （*適用於Adobe Commerce >=2.4.0 &lt;2.4.2*） — 修正具有自訂資源存取權的管理員無法設定2FA或登入的問題。
* **MDVA-30845** （*適用於Adobe Commerce >=2.3.5 &lt;2.3.7*） — 修正&#x200B;*很抱歉，此訂單目前沒有報價的問題*&#x200B;當無法連線至UPS XML/USPS/DHL時顯示，且沒有其他送貨方法可用。
* **MDVA-32133** （*適用於Adobe Commerce >=2.4.0 &lt;2.4.1*） — 修正某些情況下無法從頁面產生器載入媒體集的問題。
* **MDVA-12304** （*用於Adobe Commerce >=2.3.0*） — 將Cookie的最大數量從50增加到200。
* **MDVA-32632** （*適用於Adobe Commerce >=2.3.2 &lt;2.3.5*） — 修正訂單出現在付款系統中，但未出現在Adobe Commerce中的問題。
* **MDVA-32449** (*適用於Adobe Commerce >=2.3.0 &lt;2.3.6 || 2.4.0 || >=2.4.1 &lt;2.4.2 （含B2B擴充功能）*) — 修正訂單歷史記錄載入非常緩慢或完全沒有載入的問題。
* **MDVA-32739** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正啟用非同步電子郵件通知傳送舊銷售電子郵件的問題。

## v1.0.11 {#v1-0-11}

* **MC-38509** （*適用於Adobe Commerce 2.3.6、2.4.1*） — 修正&#x200B;*建立帳戶*&#x200B;按鈕在修正&#x200B;*建立新客戶帳戶*&#x200B;表單中的無效資料後仍保持停用狀態的問題。
* **MDVA-31006** （*適用於Adobe Commerce 2.3.0、2.3.1*） — 修正使用[!DNL Paypal Express]付款下訂單後出現重複訂單的問題。
* **MDVA-25602** （*適用於Adobe Commerce 2.3.0*） — 修正[!DNL PayPal Payflow Pro]付款方法的問題，並在Chrome 80瀏覽器中將Cookie依預設視為`SameSite=Lax`，且API回應重新導向至客戶登入頁面。

## v1.0.10 {#v1-0-10}

修補程式版本的微幅修正

## v1.0.9 {#v1-0-9}

* **MDVA-31363** （*適用於Adobe Commerce >=2.3.2 &lt;2.4.2*） — 修正使用&#x200B;*整個購物車*&#x200B;動作的固定金額折扣時，未透過GraphQL套用含抵用券購物車價格規則的問題。
* **MDVA-30889** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正以虛擬及簡單產品作為選項開立套件組合發票後發生錯誤的問題。
* **MDVA-31791** （*用於Adobe Commerce >=2.3.4 &lt;2.3.5*） — 在使用目標規則或連結的產品時，改善產品頁面的效能。
* **MDVA-31168** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正產品匯出CSV檔案未出現，以及記憶體配置錯誤的問題。
* **MDVA-32313** （*適用於Adobe Commerce >=2.3.0 &lt;2.3.4*） — 修正可設定產品會以錯誤的設定選項新增至願望清單的問題。
* **MDVA-31759** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正產品在CSV匯入期間未使用&#x200B;*下拉式清單*&#x200B;和&#x200B;*textarea*&#x200B;屬性值更新的問題。
* **MDVA-32012** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正無法驗證韓國和阿根廷郵遞區號的問題。
* **MDVA-31640** (*適用於Adobe Commerce >=2.3.1 &lt;2.3.6 || >=2.4.0 &lt;2.4.1*) — 修正無法透過REST API更新特殊價格的問題。
* **MDVA-28651** (*適用於Adobe Commerce >=2.3.0 &lt;2.3.6 || >2.4.0搭配B2B擴充功能*) — 修正透過REST API載入可轉讓引號時出現效能問題的問題。

## v1.0.8 {#v1-0-8}

* **MDVA-31242** (*適用於Adobe Commerce >=2.3.0 &lt;2.4.1 （含B2B副檔名*）) — 修正「銷退折讓單」格線中顯示錯誤貨幣符號的問題。
* **MDVA-31295** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正部分訂單完成且專案徵稅時未計算獎勵點數的問題。
* **MDVA-30112** （*適用於Adobe Commerce >=2.3.4 &lt;2.4.2*） — 修正若訂購數量超過&#x200B;*bunch-size*&#x200B;值，Adobe Commerce會將狀態為&#x200B;*擱置*&#x200B;的訂購視為不一致的問題。
* **MDVA-31150** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正GET Invoice Rest API呼叫未傳回商店信用卡與禮品卡餘額的問題，當商業發票以Rest API呼叫過帳且訂單部分由商店信用卡與禮品卡帳戶支付時。
* **MDVA-30963** （*適用於Adobe Commerce >=2.3.2 &lt;2.4.2*） — 修正產品篩選結果設為僅包含針對Admin中的&#x200B;*所有商店檢視*&#x200B;範圍所指定值的問題，其中包括在商店檢視層級上覆寫值的產品。
* **MDVA-29954** (*適用於Adobe Commerce >=2.3.0 &lt;2.3.6 || 2.4.0 || 2.4.2含B2B擴充功能*) — 修正&#x200B;*新公司註冊要求*&#x200B;與&#x200B;*您已連結至公司*&#x200B;電子郵件傳送錯誤地址的問題。
* **MDVA-28357** (*適用於Adobe Commerce >=2.3.2 &lt;2.3.6 || >=2.4.0 &lt;2.4.1*) — 在[!DNL ElasticSearch]索引的SKU欄位中，以具有關鍵字tokenizer的自訂分析器取代標準分析器，讓萬用字元搜尋查詢可搭配包含連字型大小(&quot;-&quot;)的SKU運作。

## v1.0.7 {#v1-0-7}

* **MDVA-30972** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正使用WebApi建立部分出貨後，自訂訂單狀態變更為&#x200B;*處理*&#x200B;的問題。
* **MDVA-30428** （*適用於Adobe Commerce >=2.3.4 &lt;2.3.5*） — 修正客戶無法新增產品至願望清單的問題（若此產品已指派給自訂詳細目錄來源）。
* **MDVA-30594** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正設定FPT時，無法在結帳期間儲存含有多個位址之訂單的問題。
* **MDVA-29148** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正透過API呼叫建立產品時的問題，如果承載中未提供任何值，則`\Magento\Eav\Model\Entity\Attribute\Backend\ArrayBackend` （如Multiselect）型別的產品自訂屬性不會使用其預設值。
* **MDVA-30837** （*適用於Adobe Commerce >=2.3.1 &lt;2.3.5*） — 已在免運費方式設定中新增組態設定&#x200B;*包含稅金至金額：是/否*。 當&#x200B;*含稅金額*&#x200B;設定為&#x200B;*是*&#x200B;時，最小訂購金額會以小計+稅捐計算。 當&#x200B;*含稅金額*&#x200B;設定為&#x200B;*否*&#x200B;時，最小訂購金額會以小計計算
* **MDVA-25028** (*適用於Adobe Commerce >=2.3.2 &lt;2.3.3 || >=2.3.5 &lt;2.3.6*) — 修正觸發欺詐篩選時，使用[!DNL PayPal Payflow Pro]下訂單未設定為疑似欺詐狀態的問題。
* **MDVA-31224** （*適用於Adobe Commerce >=2.3.3 &lt;2.3.5*） — 改善套件組合產品之`catalog_product_price`重新索引作業的效能。
* **MDVA-31321** （*適用於Adobe Commerce >=2.3.2 &lt;2.3.5*） — 修正選取&#x200B;*全部顯示*&#x200B;時的空白頁面（錯誤）。 [!DNL Elasticsearch]會傳回大量的產品ID清單。 在此案例中，order by子句會轉換為不正確的SQL格式。
* **MDVA-30815** （*適用於Adobe Commerce >=2.3.2 &lt;2.3.4*） — 修正當您變更搜尋結果頁面上應顯示的搜尋結果數目時，Adobe Commerce會顯示空白頁面的問題。 當您變更每頁檢視的搜尋結果數目時，[!DNL Elasticsearch]現在可以正確顯示類別頁面的結果。
* **MDVA-30782** （*適用於Adobe Commerce >=2.3.5 &lt;2.4.2*） — 修正不論購物車規則為何，都會顯示動態區塊的問題。
* **MDVA-31021** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正`module-catalog-import-export/Model/Import/Product/Option.php`中存在效能問題的相關問題。 如果`catalog_product_option`表格中有超過~100k筆記錄，則含有單一產品的新CSV需要少於10秒的驗證時間。
* **MDVA-31007** （*適用於Adobe Commerce >=2.4.0 &lt;2.4.1*） — 修正我的帳戶區域和後端的訂單詳細資料頁面未正確顯示自訂地址屬性的問題。
* **MDVA-29389** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正進階報告的問題，其中`analytics_collect_data` cronjob指出： *連線埠必須在主機引數中設定（如localhost：3306）*。
* **MDVA-31343** （*適用於Adobe Commerce >=2.3.4 &lt;2.3.6*） — 修正排程類別時，已移除內文類別`page-layout-category-full-width`的問題。
* **MDVA-30945** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正您在更新購物車`Call to a member function getValue() on null in module-configurable-product CartItemProcessor.php`時收到嚴重錯誤訊息的問題。

## v1.0.6 {#v1-0-6}

* **MDVA-28993** （*適用於Adobe Commerce >=2.3.4 &lt;2.4.0*） — 實作&#x200B;*最小值應符合*&#x200B;功能和[!DNL Elasticsearch]引擎的部分搜尋。 解決搜尋查詢中連字型大小的問題。
* **MDVA-30102** （*適用於Adobe Commerce >=2.3.2 &lt;=2.4.0*） — 修正Redis快取快速成長的問題，因為配置快取沒有TTL。
* **MDVA-30599** （*適用於Adobe Commerce >=2.3.4 &lt;=2.4.0*） — 修正使用API建立的訪客報價錯誤地標籤為已登入客戶的報價的問題。
* **MDVA-29446** （*適用於Adobe Commerce >=2.3.3 &lt;=2.4.0*） — 修正結帳期間不適用送貨方法價格顯示為零的問題。
* **MDVA-30357** （*適用於Adobe Commerce >=2.3.2 &lt;=2.4.0*） — 修正當cron產生Sitemap時，建立錯誤影像URL的問題。
* **MDVA-30565** （*適用於Adobe Commerce >=2.3.2 &lt;=2.3.3-p1*） — 修正問題：如果已啟用永久性購物車，店面結帳時不會針對訪客客戶顯示具有cartid = 0 *錯誤的實體。*
* **MDVA-29787** （*適用於Adobe Commerce >=2.3.0 &lt;=2.4.0*） — 修正當&#x200B;*是*&#x200B;條件之一用來定義要顯示的產品時，相關產品的目標規則無法運作的問題。
* **MDVA-30977** （*適用於Adobe Commerce >=2.3.4 &lt;=2.3.5-p2*） — 修正重新索引後類別中隨機產品遺失的問題。
* **MDVA-28202** （*適用於Adobe Commerce >=2.3.4 &lt;=2.4.2*） — 修正使用MSI時，分層導覽無法正確篩選可設定產品的問題。
* **MDVA-28300** （*適用於Adobe Commerce >=2.3.0 &lt;2.3.6*） — 修正GQL要求未反映目錄價格規則之價格變更的問題。
* **MDVA-31006** （*適用於Adobe Commerce >=2.3.2 &lt;=2.4.2*） — 修正使用[!DNL Paypal Express]付款下訂單後出現重複訂單的問題。

## v1.0.5 {#v1-0-5}

* **MDVA-30841** (*適用於Adobe Commerce >=2.3.4 &lt;2.3.6 || 2.4.0*) — 修正階層導覽的問題，若使用[!DNL Elasticsearch]做為搜尋引擎，則階層導覽不會包含布林型別產品屬性的&#x200B;*No*&#x200B;值。
* **MDVA-28191** （*適用於Adobe Commerce >=2.3.3 &lt;2.4.2*） — 修正透過Admin建立訂單期間未載入付款方式的問題。
* **MDVA-29959** (*適用於Adobe Commerce >=2.3.0 &lt;=2.3.3-p1 （具有B2B擴充功能）*) — 修正具有&#x200B;*公司*&#x200B;許可權的受限制管理員使用者無法刪除公司帳戶的問題。
* **MDVA-30265** （*適用於Adobe Commerce >=2.3.3 &lt;2.4.2*） — 修正發票建立後出貨追蹤連結停止運作的問題。
* **MDVA-28409** (*適用於Adobe Commerce >=2.3.4 &lt;2.3.6 || 2.4.0*) — 當資料庫中的過期引號數目非常多時，修正`sales_clean_quotes` cron作業失敗並出現&#x200B;*記憶體不足*&#x200B;錯誤的問題。
* **MDVA-30593** （*適用於Adobe Commerce >=2.3.0 &lt;2.3.4*） — 修正未清除根據Quote Lifetime設定過期的報價的問題。
* **MDVA-30107** （*適用於Adobe Commerce >=2.3.0 &lt;2.3.6*） — 修正將不同基底URL用於存放區檢視時，存放區切換器無法如預期運作的問題。
* **MDVA-28763** （*適用於Adobe Commerce >=2.3.2 &lt;2.3.4*） — 修正使用REST API多次更新產品資訊後產品影像重複的問題。
* **MDVA-30284** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正目錄搜尋索引子因下列&#x200B;*[!DNL Elasticsearch]錯誤而失敗的問題：已超過索引中欄位總數的限制。*
* **MDVA-29042** (*適用於Adobe Commerce >=2.3.3 &lt;=2.3.4-p2 （具有B2B擴充功能）*) — 修正將新產品新增至共用目錄後，目錄許可權自動變更為&#x200B;*允許*&#x200B;的問題。
* **MDVA-30428** （*適用於Adobe Commerce >=2.3.3 &lt;2.4.2*） — 修正客戶無法新增產品至願望清單的問題（若此產品已指派給自訂詳細目錄來源）。
* **MDVA-28661** (*適用於Adobe Commerce >=2.3.0 &lt;2.4.2 （具有B2B副檔名）*) — 修正公司管理員變更後，「公司使用者」公司帳戶區段中擲回錯誤的問題。

## v1.0.4 {#v1-0-4}

* **MDVA-30195** （*適用於Adobe Commerce 2.3.1 - 2.3.4-p2*） — 修正資料庫名稱太長時cron工作失敗，導致前端未更新類別的問題。
* **MDVA-30106** （*用於Adobe Commerce ^2.3.0*） — 修正結帳付款期間未載入&#x200B;*無法讀取JS主控台中null為*&#x200B;之屬性「長度」錯誤的問題。
* **MDVA-28656** (*適用於Adobe Commerce >=2.3.1 &lt;2.3.6 || >=2.4.0 &lt;2.4.2*) — 修正下列問題：如果下訂單時不需要付款資訊（例如，有100%折扣），且已針對訂單建立發票，則訂單狀態會變更為&#x200B;*已關閉*，而非「完成」。
* **MDVA-30209** （*適用於Adobe Commerce 2.3.0 - 2.3.3-p1*） — 修正客戶更新其帳戶資訊時，客戶群組變更為預設的問題。
* **MDVA-30123** （*適用於Adobe Commerce >=2.3.4 &lt;2.4.2*） — 修正GraphQL查詢的屬性選項標籤未正確轉譯的問題。
* **MDVA-29996** （*適用於Adobe Commerce >=2.3.3 &lt;2.4.2*） — 修正啟用類別許可權後，類別頁面無法由完整頁面快取快取的問題。
* **MDVA-30164** （*適用於Adobe Commerce >=2.3.1 &lt;2.4.2*） — 修正當存在自訂客戶屬性時，無法從客戶格線匯出客戶記錄的問題。
* **MDVA-30444** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.1*） — 修正使用GraphQL下訂單時未傳送確認電子郵件的問題。
* **MDVA-30490** （*適用於Adobe Commerce 2.3.4 - 2.3.5-p2*） — 修正當其中一個產品的簡短描述空白時，產品比較會擲回500錯誤頁面的問題。
* **MDVA-30232** （*適用於Adobe Commerce >=2.3.1 &lt;2.4.1*） — 修正原始訂單含有禮品卡時無法重新訂購的問題。
* **MDVA-29965** （*適用於Adobe Commerce >=2.3.3 &lt;2.4.0*） — 修正客戶將產品加入購物車時出現無效表單金鑰錯誤的問題。
* **MDVA-30008** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修正無法透過管理應用程式開發介面為公開目錄中的產品下單的B2B問題。
* **MDVA-22469** （*適用於Adobe Commerce 2.3.2-p2 - 2.3.3-p1*） — 修正升級至Adobe Commerce 2.3.3後，頁面產生器在「管理」面板中無法運作以及部分JS和CSS檔案無法載入的問題。
* **MC-35984** （*適用於Adobe Commerce >=2.4.0 &lt;2.4.1*） — 修正商家為退貨授權(RMA)建立運送標籤後，無法在「退貨」頁面上與任何頁面元素互動的問題。

## v1.0.3 {#v1-0-3}

* **MDVA-25602** （*適用於Adobe Commerce 2.3.0 - 2.3.4*） — 修正[!DNL PayPal Payflow Pro]付款方法的問題，並在Chrome 80瀏覽器和API回應重新導向至客戶登入頁面中，將Cookie預設視為`SameSite=Lax`。
* **MDVA-26694** (*適用於Adobe Commerce >=2.3.0 &lt;2.3.6 || 2.4.0*) — 修正產品和目錄快取每天過期的問題，但過期時間排程不同。
* **MDVA-27825** （*適用於Adobe Commerce >=2.3.0 &lt;2.4.1*） — 修正因記憶體洩漏而匯出大量資料失敗的問題。
* **MDVA-29085** （*適用於Adobe Commerce >=2.3.0 &lt;=2.3.5-p1*） — 修正B2B問題，若公司是由API建立，則不會傳送必要的新公司電子郵件。
* **MDVA-29344** （*適用於Adobe Commerce >=2.3.5 &lt;=2.4.0-p1*） — 修正頁面產生器從標題元素複製文字至文字元素後卡住的問題。
* **MDVA-29835** （*適用於Adobe Commerce >2.3.1 &lt;2.4.2*） — 修正禮卡訂單包含兩個代碼而非一個代碼的問題。
* **MDVA-30052** （*適用於Adobe Commerce >=2.3.2-p2 &lt;2.3.5*） — 修正未正確填入私人內容（本機儲存）而導致效能問題的問題。
* **MDVA-30131** (*適用於Adobe Commerce >=2.3.4 &lt;2.3.6 || 2.4.0*) — 修正階層導覽的問題，若使用[!DNL Elasticsearch]做為搜尋引擎，則階層導覽不會包含布林型別產品屬性的&#x200B;*No*&#x200B;值。
* **MDVA-35514** （*適用於Adobe Commerce >=2.4.0 &lt;2.4.1*） — 修正在「建立封裝」強制回應視窗中建立送貨標籤並將訂購的產品新增至封裝的問題。
