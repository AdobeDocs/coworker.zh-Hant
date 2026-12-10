---
title: 管理同事的積分
description: 瞭解如何檢視信用使用情況、設定使用者的每月信用限制，以及瞭解Adobe CX Enterprise Coworker中的警報。 監控組織的耗用並控制支出。
last-substantial-update: '2026-12-02T00:00:00.000Z'
level: Beginner
role: Admin
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 581cd6ce-99bf-5c0a-91a6-4c785bc9bf93
    internal-label: Admin settings
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: cd35d1453d12adc8412fe50d20576fe71f6fe014
workflow-type: tm+mt
source-wordcount: '1462'
ht-degree: 0%
---
<!--
DRAFT. Sources: product demo transcript and the Monetization PRD (December release).
Remove this comment and all FLAG and TODO comments before commit.

OUT OF SCOPE FOR THIS PAGE (internal, later phases, or hidden at the December release):
rate card and tiers, credits by action, flat 25 credits per prompt, limits for user groups,
agent limits and human-vs-agent split, request-more-credits flow, audit of limit changes,
org-level alerts, runaway-prompt cap, per-user own-usage view. Do not add them until they ship.
-->
# 管理同事中的積分 {#manage-credits}

使用Adobe CX Enterprise Coworker中的信用管理，可檢視您的組織和每個使用者花費的信用數，並設定使用者的每月信用額度。 信用額度可協助您在授權範圍內使用同事。

>[!NOTE]
>
>信用管理正在逐步推出。 如果您在&#x200B;**[!UICONTROL 管理員設定]**&#x200B;中未看到&#x200B;**[!UICONTROL 積分]**，表示貴組織尚未擁有該積分。

<!-- FLAG: PRD says the Credits page is shown only to allowlisted orgs (feature flag). Confirm the customer-facing wording of this note. -->

## 開始之前 {#before-you-begin}

您必須是同事管理員，才能檢視信用使用量或設定信用額度。 您不需要Adobe Experience Platform授權即可使用信用管理。

* 貴組織必須有包含積分的「同事」授權。
* 您必須是您組織的&#x200B;**[!UICONTROL 系統管理員]**，或是[!DNL Adobe Admin Console]中[!DNL Adobe Experience Platform]的&#x200B;**[!UICONTROL 產品管理員]**。 如需詳細資訊，請參閱[同事的存取控制](./access-control.md#add-coworker-admins)。

不是管理員的使用者看不到&#x200B;**[!UICONTROL 管理員設定]**。

## 信用管理的運作方式 {#how-credits-work}

每個組織都有其合約期間的授權積分總數。 同事在人們使用積分時也會使用積分。 信用管理為管理員提供下列控制項：

* **可見度：**&#x200B;檢視貴組織的授權、已使用及可用積分、一段時間內的使用量，以及每位使用者的使用量。
* **限制：**&#x200B;設定每個使用者的每月信用額度。
* **警示：**&#x200B;當使用量接近限制時，使用者和管理員會收到通知。
* **強制執行：**&#x200B;當使用者達到限制時，同事會封鎖來自該使用者的新提示，直到限制重設或您提高為止。

限制預設為關閉。 在您設定限制之前，使用者不會有任何變更。 信用額度適用於個別使用者。 尚未提供使用者群組的限制。

## 開啟信用管理 {#open-credit-management}

1. 開啟同事體驗。 如需指示，請參閱[登入同事](/help/chat/ui-guide.md#sign-in)。
1. 開啟設定檔功能表並按一下&#x200B;**[!UICONTROL 管理員設定]**。
1. 按一下&#x200B;**[!UICONTROL 積分]**。

   **[!UICONTROL 信用額度]**&#x200B;頁面開啟時有兩個標籤： **[!UICONTROL 總覽]**&#x200B;和&#x200B;**[!UICONTROL 信用使用量]**。

   <!-- TODO: Add screenshot of Admin settings with the Credits card highlighted. -->

## 檢視信用使用情況 {#view-credit-usage}

使用狀況檢視來監視組織和每個使用者的耗用量。 使用資料會在四小時內重新整理，因此最近的活動可能尚未顯示。

1. [開啟信用管理](#open-credit-management)。

   ![顯示合約使用量、選定期間使用量和使用量圖表的「積分」頁面。](./assets/credits-overview.png)

1. 按一下&#x200B;**[!UICONTROL 概觀]**。
1. 從第一個下拉式功能表Select句點型別，例如&#x200B;**[!UICONTROL 月]**。
1. 使用箭頭或第二個下拉式選單，在Select中指定句號。

   所有日期均採用UTC格式。 頁面會顯示資料執行的日期。

1. 檢閱&#x200B;**[!UICONTROL 合約使用量]**，顯示您在整個合約期間的使用量。

   * 進度列會顯示合約銷退折讓總計中所使用的銷退折讓，例如，已使用40,000個銷退折讓中的3,297個(8%)，以及剩餘的銷退折讓。
   * 狀態指標顯示您是否處於限制內，例如&#x200B;**[!UICONTROL 在限制內]**。
   * 資料來源（**[!UICONTROL 授權使用情況]**）以及上次更新的日期和時間會顯示在進度列下方。

1. 檢閱所選期間的摘要卡片。

   * **[!UICONTROL 合約積分]**&#x200B;顯示合約中包含的積分，以及合約期間的開始與結束日期。
   * **[!UICONTROL 已使用]**&#x200B;顯示所選期間使用的積分，並與上一個期間比較。
   * **[!UICONTROL 剩餘]**&#x200B;顯示合約中剩餘的積分，以及所選期間的每日平均使用量。

   在您的授權開始日期週年日重設的已耗用積分。 未使用的積分不會結轉。

1. 檢閱使用圖表。

   * **[!UICONTROL 累計使用量]**&#x200B;顯示所選期間使用的積分執行總數。
   * **[!UICONTROL 每日使用量]**&#x200B;顯示所選期間每天使用的積分。 虛線顯示每日平均值。
   * **[!UICONTROL 每月總計]**&#x200B;顯示合約期間每個月使用的積分。 Select每月進行檢視。 如果您的合約期間開始於第一個月，則第一個月只能涵蓋當月的一部分。

   <!-- FLAG: Confirm the other period types in the first dropdown menu, whether "Used" compares to the same days of the previous month, and whether the "Within limit" status refers to the contract limit or user limits. -->

1. 按一下&#x200B;**[!UICONTROL 信用使用量]**。
1. 檢閱使用者表格。

   此頁面會顯示使用量重設的日期，以及上次更新限制的日期和時間。 此表格包含下列資料欄。

   * **[!UICONTROL 使用者]**&#x200B;顯示每個使用者的名稱和電子郵件地址。 按一下欄標題來排序表格。
   * **[!UICONTROL 本月積分]**&#x200B;顯示使用者本月使用的積分。
   * **[!UICONTROL 每月限制]**&#x200B;顯示使用者的限制，如果使用者是劐免的，則為&#x200B;**[!UICONTROL 無限制]**。
   * 限制&#x200B;]**的**[!UICONTROL %顯示使用者已使用限制的百分比，並帶有進度列。
   * **[!UICONTROL 狀態]**&#x200B;顯示使用者是&#x200B;**[!UICONTROL 使用中]**、**[!UICONTROL 非使用中]**，還是已達到限制（**[!UICONTROL 已達到]**&#x200B;限制）。

   表格上方的計數器顯示列出的使用者數，例如126個中的50個。 若要尋找使用者，請在&#x200B;**[!UICONTROL 搜尋]**&#x200B;中輸入名稱或電子郵件地址。

   <!-- FLAG: Confirm whether the table can be filtered or exported as a CSV file (PRD V1), and whether the 50 of 126 counter means paging or a loaded subset. Groups aren't in the December release. -->

   <!-- TODO: Add screenshot of the usage view with data. A production-like environment is needed. -->

若要移至限制設定，請在&#x200B;**[!UICONTROL 總覽]**&#x200B;標籤上按一下&#x200B;**[!UICONTROL 管理限制]**。

<!-- FLAG: Confirm where Manage limits leads. -->

>[!NOTE]
>
>顯示在「同事」中的積分只計算「同事」積分。 在[!DNL Adobe Experience Platform]授權使用中的AI積分總計也包含來自其他代理程式的積分，例如[!DNL Adobe Experience Manager]中的積分。 由於這個原因，這兩個數字不盡相同。

## 設定每月信用額度 {#set-credit-limits}

設定每月信用額度，以控制每位使用者可花費的信用額度。 您可以為單一使用者、選定使用者或所有使用者設定限制。 限制在每個日曆月(UTC)的開始重設，不受合約期間影響。 **[!UICONTROL 信用使用量]**&#x200B;索引標籤會顯示下次重設的日期。

1. [開啟信用管理](#open-credit-management)。
1. 按一下&#x200B;**[!UICONTROL 信用使用量]**。

   ![信用使用量索引標籤，顯示具有每月限制的使用者表格和[設定所有使用者的限制]按鈕。](./assets/credit-usage.png)

   此表格列出可存取Co-worker的使用者和技術（服務）帳戶。 被同事封鎖的使用者不符合資格，且不會收到評分。

   <!-- FLAG: PRD says technical accounts are IMS users, are eligible, and get no special experience in Phase 1. -->

1. Select使用者，用以設定的限制。

   * 若要選取一位使用者，請按一下該使用者列中的編輯圖示。
   * 若要選取多位使用者，請選取每位使用者旁的核取方塊，然後按一下&#x200B;**[!UICONTROL 設定限制]**。 若要尋找使用者，請在&#x200B;**[!UICONTROL 搜尋]**&#x200B;中輸入名稱或電子郵件地址。
   * 若要選取所有使用者，請按一下&#x200B;**[!UICONTROL 設定所有使用者的限制]**。

   <!-- FLAG: The screenshot shows the row edit icon, the row checkboxes, and Set limit for all users, but not the dialog that opens or a Set limit button after you select rows. Confirm the labels and flow for each entry point. -->

1. 選擇下列其中一個選項。

   * **[!UICONTROL 建議的限制]：**&#x200B;同事會計算每個使用者的每月限制。 如需詳細資訊，請參閱[如何計算建議的限制](#suggested-limit)。
   * **[!UICONTROL 自訂限制]：**&#x200B;輸入選取的使用者每個月可以花費的積分數。 例如，輸入100，將每個月選取的50位使用者限製為100個銷退折讓。 輸入0可讓使用者開啟Co-worker，但封鎖他們提交提示。
   * **[!UICONTROL 沒有限制]：**&#x200B;將選取的使用者排除在限制之外。 系統仍會追蹤其使用情形。 此選項適用於需要探索Co-worker功能的使用者，例如主管或管理員。

   <!-- FLAG: The demo noted this interface is still being revised. Confirm the button and option labels. PRD describes a default rule for all users with an option "Overwrite existing custom limits" (custom limits are kept unless selected), and a 1x to 10x multiplier. Confirm whether these appear in the December UI. -->

1. 檢閱選取範圍的摘要。
1. 按一下&#x200B;**[!UICONTROL 套用]**。

   使用者清單現在會顯示每個選定使用者的每月限制。 新使用者會獲得其首次使用的預設限制（如果您設定）。

   <!-- TODO: Add screenshot of the limit options and review summary. -->

### 如何計算建議的限制 {#suggested-limit}

建議的限制會將您每個月可用的積分除以符合資格的使用者人數，並將結果四捨五入至最接近的100個積分。 每個月的可用信用額度是您目前合約期間的剩餘信用額度除以合約中剩餘的月份。 符合資格的使用者是有權存取「同事」的使用者，且不獲劐免。 當您的合約續約時，同事會重新計算建議。

<!-- FLAG: PRD: (Licensed - Consumed) / months left / eligible users, rounded to ~100. Confirm the UI shows the inputs and the result, and confirm the 1x to 10x multiplier if it ships in December. -->

## 瞭解警示和限制 {#alerts-and-enforcement}

當使用量接近每月限制時，同事會通知使用者和管理員，並在使用者達到限制時強制實施限制。 警示只有在您設定限制後才會開始。

| 使用方式 | 使用者看到的內容 | 管理員會收到 |
| --- | --- | --- |
| 限制的80%或90% | 每月每個臨界值顯示一次提示列上方的警告和通知。 | 當組織中的第一個使用者達到80%時，管理員會收到一個立即通知。 之後的使用者會出現在每週摘要中。 |
| 100%限制 | 已封鎖新提示。 提示列已停用，且訊息會顯示聯絡對象。 | 每週摘要會包含達到其限制的使用者。 |

請記住下列事項:

* 已啟動的提示一律會完成，即使使用者超過限制亦然。 Co-worker會在每次提示開始前檢查限制。
* 在使用者超過其限制後，區塊最多可在20分鐘內生效。
* 每週摘要會在星期一的09:00 UTC傳送。 它會顯示使用者人數達到其限制80%或以上，且數字為100%，沒有個人名稱。 您無法變更日期或時間。
* 通知會轉至每個人在其通知偏好設定中選取的頻道。 使用者和管理員不會收到專屬電子郵件。
* 組織層級的警示（例如，當整個組織達到其授權積分的80%時）尚未提供。

<!-- FLAG: PRD A4 and E1. Confirm the blocked-user message text (PRD: under review), and that the Monday 09:00 UTC default is customer-facing. -->

當使用者遭到封鎖時，他們可以開啟對話方塊，列出您組織的管理員及其姓名和電子郵件地址。 若要讓使用者繼續，[提高或移除其每月限制](#set-credit-limits)。

<!-- FLAG: Confirm that raising or removing the limit takes effect immediately (PRD notes up to 20 minutes of lead time for enforcement). -->

## 有關此主題的更多說明 {#more-help}

* [同事的存取控制](./access-control.md)
* [稽核同事事件](./audit.md)
