---
title: 管理同事的積分
description: 瞭解如何檢視信用使用情況、設定使用者的每月信用限制，以及瞭解Adobe CX Enterprise Coworker中的警報。 監控組織的耗用並控制支出。
last-substantial-update: '2026-12-02T00:00:00.000Z'
level: Beginner
role: Admin
hide: true
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 08b78e73c4ae2442996a0c20f9b9ea628ece287f
workflow-type: tm+mt
source-wordcount: '1131'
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
1. 開啟設定檔功能表並選取&#x200B;**[!UICONTROL 管理員設定]**。
1. Select **[!UICONTROL 積分]**。

   <!-- TODO: Add screenshot of Admin settings with the Credits card highlighted. -->

<!-- FLAG: The PRD uses "Admin Settings > Credits > Credit usage". The demo used "Credit management". Confirm the card, page, and tab names. -->

## 檢視信用使用情況 {#view-credit-usage}

使用狀況檢視來監視組織和每個使用者的耗用量。 使用資料會在四小時內重新整理，因此最近的活動可能尚未顯示。

1. 開啟信用管理。 如需指示，請參閱[開啟信用管理](#open-credit-management)。
1. 檢閱組織摘要，其中顯示：

   * **[!UICONTROL 已授權]：**&#x200B;合約中包含的積分。
   * **[!UICONTROL 已使用]：**&#x200B;貴組織已使用的同事信用額度。
   * **[!UICONTROL 可用]：**&#x200B;剩餘的積分（授權減去）。
   * **[!UICONTROL 使用狀況%]：**&#x200B;您已使用的授權積分份額。
   * **合約期間：**&#x200B;合約的開始與結束日期。

   在您的授權開始日期週年日重設的已耗用積分。 未使用的積分不會結轉。

   <!-- FLAG: Confirm exact UI labels (PRD: Licensed, Consumed, Available, Usage %, contract start/end). Demo used "total license credits", "credits used", "remaining credits". -->

1. 檢閱一段時間內的信用使用情況。 在每月和累計檢視之間切換，並選擇3、6或12個月的期間或自訂範圍。 累積檢視會顯示授權積分明細行，以便您檢視合約是否順利完成。

   <!-- FLAG: PRD V4 is marked Done and describes the monthly/cumulative toggle and periods. Confirm default view. The demo also mentioned daily usage. -->

1. 檢閱使用者表格，瞭解每位使用者本月已使用的信用數、其限制，以及已使用限制的百分比。 您可以搜尋、排序和篩選表格，並將其匯出為CSV檔案。 此表格顯示上次更新資料的時間。

   <!-- FLAG: PRD V1 lists columns user, credits this month, limit, % of limit. Confirm final columns and filters (PRD says filter by group, status, date, but groups aren't in the December release). -->

   <!-- TODO: Add screenshot of the usage view with data. A production-like environment is needed. -->

>[!NOTE]
>
>顯示在「同事」中的積分只計算「同事」積分。 在[!DNL Adobe Experience Platform]授權使用中的AI積分總計也包含來自其他代理程式的積分，例如[!DNL Adobe Experience Manager]中的積分。 由於這個原因，這兩個數字不盡相同。

## 設定每月信用額度 {#set-credit-limits}

設定每月信用額度，以控制每位使用者可花費的信用額度。 您可以為單一使用者、選定使用者或列出的所有人設定限制。 限制在每個日曆月(UTC)的開始重設，不受合約期間影響。

1. 開啟信用管理。 如需指示，請參閱[開啟信用管理](#open-credit-management)。
1. 開啟使用者清單。

   此清單包括有權存取Co-worker的使用者和技術（服務）帳戶。 被同事封鎖的使用者不符合資格，且不會收到評分。

   <!-- FLAG: Confirm the name of the control or tab for limits. PRD says technical accounts are IMS users, are eligible, and get no special experience in Phase 1. -->

1. Select一或多個使用者。 如果您的組織有許多使用者，請使用搜尋或篩選器來尋找他們。
1. Select **[!UICONTROL 設定limit]**，然後選擇下列其中一個選項：

   * **[!UICONTROL 建議的限制]：**&#x200B;同事會計算每個使用者的每月限制。 如需詳細資訊，請參閱[如何計算建議的限制](#suggested-limit)。
   * **[!UICONTROL 自訂限制]：**&#x200B;輸入選取的使用者每個月可以花費的積分數。 例如，輸入100，將每個月選取的50位使用者限製為100個銷退折讓。 輸入0可讓使用者開啟Co-worker，但封鎖他們提交提示。
   * **[!UICONTROL 沒有限制]：**&#x200B;將選取的使用者排除在限制之外。 系統仍會追蹤其使用情形。 此選項適用於需要探索Co-worker功能的使用者，例如主管或管理員。

   <!-- FLAG: The demo noted this interface is still being revised. Confirm the button and option labels. PRD describes a default rule for all users with an option "Overwrite existing custom limits" (custom limits are kept unless selected), and a 1x to 10x multiplier. Confirm whether these appear in the December UI. -->

1. 檢閱選取範圍的摘要。
1. 選取&#x200B;**[!UICONTROL 「套用」]**。

   使用者清單會顯示每個選定使用者的每月限制。 新使用者會獲得其首次使用的預設限制（如果您設定）。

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
