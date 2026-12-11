---
title: 安裝及使用
description: 瞭解如何使用品質修補程式工具來檢閱、套用、還原及管理Adobe Commerce的品質修補程式。
exl-id: f9ad37e9-2d0f-4bc8-a98b-6d60b6f56d42
feature: Configuration, Install
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 5219b4574e819db7cb72abdbdfbe30a562e9120c
workflow-type: tm+mt
source-wordcount: '1065'
ht-degree: 0%
---
# 安裝及使用

[[!DNL Quality Patches Tool]](https://github.com/magento/quality-patches) (QPT)提供由Adobe和Magento Open Source社群開發的精選品質修正集合。 使用QPT檢閱、套用、還原及管理Adobe Commerce或Magento Open Source安裝的修補程式。

QPT除了排程的產品發行外，還透過對商家群進行廣泛影響而選取的重點修正集，補充了正常的Adobe Commerce發行週期。 個別錯誤修正可能無法透過QPT取得，修補程式的可用性因Adobe Commerce版本而異。 如果修補程式無法使用，並不表示問題不受支援。

QPT旨在解決目標問題，而非進行中的維護作業。 如需長期品質修正策略，請升級至最新支援的Adobe Commerce版本。 QPT修補程式可解決品質問題，且不會取代必要的安全性更新。 在套用修補程式之前，請以適用的安全性修補程式版本保持您的安裝最新，並遵循[Adobe Commerce安全性修補原則](/help/release/security-patching-policy.md)。

QPT不會取代Adobe Commerce升級、安全性更新程式或自訂開發。

觀看[技術影片](https://experienceleague.adobe.com/docs/commerce-learn/tutorials/tools/quality-patch-tool.html?lang=zh-Hant)，瞭解如何使用品質修補工具。

>[!INFO]
>
>請參閱[套用個別修補程式](#apply-individual-patches)，以取得將修補程式套用至Adobe Commerce專案的指示。
>請參閱[[!DNL Quality Patches Tool]：搜尋修補程式](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=zh-Hant)，以檢視已發行的修補程式及其支援的Adobe Commerce版本。

>[!WARNING]
>
>套用大量修補程式可能會增加程式碼基底的複雜性，並使日後的升級更加困難。 如有可能，請升級至支援的Adobe Commerce版本，而非依賴大量個別修補程式。

## 安裝

針對雲端基礎結構上的Adobe Commerce，`magento/quality-patches`套件包含在ECE-Tools套件中。 針對內部部署和Magento Open Source，請將套件新增至您的專案。

在內部部署或Magento Open Source專案上安裝套件之前，請先安裝[[!DNL Git]](https://github.com/git-guides/install-git)或[修補程式](https://man7.org/linux/man-pages/man1/patch.1.html)。 然後將`magento/quality-patches` Composer套件新增至`composer.json`：

```shell
composer require magento/quality-patches
```

## 檢視個別修補程式

若要檢視適用於您Adobe Commerce版本的修補程式：

```shell
./vendor/bin/magento-patches status
```

範例輸出：

| Id | 標題 | 型別 | 狀態 | 詳細資料 |
|--- |--- |--- |--- |--- |
| MAGECLOUD-5069 | FPC在部署期間遭到停用 | 可選 | 未套用 | 受影響的元件：<br> - magento/module-page-cache |
| MCLOUD-5650 | 從檔案讀取後保留部署設定 | 可選 | 未套用 | 受影響的元件：<br> - magento/framework |
| MCLOUD-5684 | 分頁無法運作 — product_list_limit=all | 可選 | 未套用 | 受影響的元件： - magento/module-elasticsearch |
| MCLOUD-5837 | 修正負載平衡器問題 | 已棄用 | 已套用 | 建議的取代： MC-1 <br>受影響的元件： - magento/framework |
| BUNDLE-2554 | 設定付款資訊錯誤 | 可選 | 未套用 | 受影響的元件： <br>- amzn/amazon-pay-module |
| MC-1 | 修正問題1 | 可選 | 已套用 | 受影響的元件： <br> - magento/module-cms |
| MC-2 | 修正問題2 | 可選 | 未套用 | 受影響的元件： <br> - magento/module-cms |
| MC-3 | 修正問題3 | 可選 | 未套用 | 必要的修補程式： <br> - MC-2 <br>受影響的元件： <br>- magento/module-cms |
| MC-3-V2 | 更新問題3的修正，取代MC-3修補程式 | 可選 | 不適用 | 受影響的元件： <br>- magento/module-cms |

Adobe Commerce 2.3.5。

可用的修補程式由下列專案決定：
- 已安裝的Adobe Commerce版本。
- 已安裝的QPT版本。
- 修補程式相容性需求。

### 修補程式型別

| 型別 | 說明 |
|--- |--- |
| 可選 | 在Adobe Commerce安裝中，[!DNL Quality Patches Tool]和[Commerce on Cloud Infrastructure Guide > Apply patches](https://experienceleague.adobe.com/docs/commerce-cloud-service/user-guide/develop/upgrade/apply-patches.html?lang=zh-Hant)套件中的所有修補程式都是選用的。 |
| 已棄用 | 不再建議使用的修補程式，通常會由替代修補程式取代。 如果您已套用修補程式，建議您還原修補程式。 修補程式還原後，會從狀態表格中移除。 |

### 修補程式狀態

| 狀態 | 說明 |
|--- |--- |
| 已套用 | 已套用修補程式。 |
| 未套用 | 尚未套用修補程式。 |
| 不適用 | 由於發生衝突，無法判斷修補程式狀態。 |

### 修補程式詳細資料

| 詳細資料 | 說明 |
|--- |--- |
| 受影響的元件 | 受此問題影響的Adobe Commerce模組。 |
| 必要的修補程式 | 必須套用的修補程式，所選修補程式才能正常運作。 |
| 建議的替代方案 | 建議用來取代已棄用修補程式的修補程式。 |

## 套用個別修補程式 {#apply-individual-patches}

>[!WARNING]
>
>在部署到生產環境之前，請先在開發或中繼環境中測試修補程式。 在套用修補程式之前建立備份。 請參閱[備份並復原檔案系統、媒體及資料庫](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=zh-Hant)。

在套用修補程式之前，請先檢閱修補程式說明，判斷問題是否影響您的環境。

若要套用單一修補程式，請執行以下命令，其中`ACP2E-XXXX`是狀態表格中指定的修補程式ID：

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX
```

您也可以將修補程式ID與空格分隔來套用多個修補程式：

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX ACP2E-YYYY
```

套用修正程式後，請先清除快取，再驗證變更：

```shell
./bin/magento cache:clean
```

>[!INFO]
>
>升級至新的Adobe Commerce版本後，請重新套用該版本中未包含的任何修補程式。 請參閱[升級後重新套用修補程式](#re-apply-patches-after-an-upgrade)。 升級之前，Adobe建議您保留套用至專案的修補程式記錄。 此記錄可協助您識別升級後可能需要重新套用的任何修補程式。

## 還原個別修補程式

>[!WARNING]
>
>在部署到生產環境之前，請先在開發或中繼環境中測試修補程式回覆。 在還原修補程式之前建立備份。 請參閱[備份並復原檔案系統、媒體及資料庫](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=zh-Hant)。

若要還原單一修補程式，請執行以下命令，其中`ACP2E-XXXX`是狀態表格中指定的修補程式ID：

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX
```

還原多個修補程式：

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX ACP2E-YYYY
```

若要還原所有套用的修補程式：

```shell
./vendor/bin/magento-patches revert --all
```

還原修補程式後，請先清除快取，然後再驗證變更：

```shell
./bin/magento cache:clean
```

## 更新QPT

Adobe會定期發行新的個別修補程式。 若要存取新發行的修補程式，請將[!DNL Quality Patches Tool]更新至最新版本：

```shell
composer update magento/quality-patches
```

若要檢視新可用的修補程式，請執行：

>[!TIP]
>
>最新發行版本中新增的修補程式會顯示在表格底部。

```shell
./vendor/bin/magento-patches status
```

## 升級後重新套用修補程式 {#re-apply-patches-after-an-upgrade}

升級Adobe Commerce後，重新套用升級版本中未包含的任何修補程式。

1. 更新[!DNL Quality Patches Tool]：

   ```shell
   composer update magento/quality-patches
   ```

1. 檢閱升級前您維護的先前套用修補程式記錄。 請參閱[套用個別修補程式](#apply-individual-patches)中的建議。

1. 套用任何仍需要的修補程式：

   ```shell
   ./vendor/bin/magento-patches apply ACP2E-XXXX
   ```

   個別套用修補程式可讓驗證和疑難排解更容易。

1. 清除快取：

   ```shell
   ./bin/magento cache:clean
   ```

   >[!INFO]
   >
   >當您執行`status`命令時，新版本中包含的修補程式將不再顯示在可用修補程式表格中。

## 記錄

[!DNL Quality Patches Tool]會在`<Commerce_root>/var/log/patch.log`檔案中記錄所有作業。
