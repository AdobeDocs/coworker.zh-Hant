---
title: Databricks Genie One外部聯結器
description: 瞭解如何使用每個人的OAuth登入和資料存取所需的範圍在CX Enterprise Coworker中設定Databricks Genie One外部聯結器。
role: Admin, User
level: Beginner
badgeBeta: label="Beta" type="Informative" tooltip="此聯結器為Beta版。"
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: CX Enterprise Coworker
hide: true
source-git-commit: 9c24cd8766626644c0f4bdd55935bef29f838878
workflow-type: tm+mt
source-wordcount: '1105'
ht-degree: 1%
---

# Databricks Genie One外部聯結器 {#databricks-genie}

使用[!DNL Databricks Genie One]外部聯結器以簡單語言在Adobe CX Enterprise Coworker中詢問有關[!DNL Databricks]資料的問題。 [!DNL Genie One]會撰寫SQL並在聊天中傳回答案。 聯結器會將同事連結至[!DNL Databricks]工作區中的[!DNL Genie One]模型內容通訊協定(MCP)伺服器。

>[!AVAILABILITY]
>
>[!DNL Databricks Genie One]外部聯結器為Beta版。 文件和功能可能會有所變更。

## 聯結器設定 {#connector-configuration}

聯結器組態程式有兩個獨立的部分：

* **組織設定：**&#x200B;管理員會將同事連線至[!DNL Databricks]工作區並設定OAuth應用程式連線。
* **成員存取：**&#x200B;每個成員都以自己的[!DNL Databricks]身分登入。 存取許可權會依該人員的許可權而定。

每個人都使用自己的帳戶登入。 聯結器使用OAuth使用者對電腦(U2M)授權。 不支援組織服務主體登入。

同事未授予其他[!DNL Databricks]許可權。 [!DNL Databricks]會使用登入者身分識別來強制每個請求上的[!DNL Unity Catalog]許可權。

## 先決條件 {#prerequisites}

此聯結器可與[!DNL Databricks Genie One]搭配使用。 它不支援舊版[!DNL Genie]空間MCP URL。 若要連線其他[!DNL Databricks] MCP伺服器（例如[!DNL Databricks SQL]伺服器），請將其個別新增為整合。

開始之前，請確定您具備下列條件：

* **對於組織設定：**&#x200B;具有在同事中管理組織聯結器的許可權的帳戶。
* **對於[!DNL Databricks]工作區：**&#x200B;可使用[!DNL Genie One]的工作區的主機名稱。 透過自訂或舊版地區URL連線時，您也需要工作區ID。
* **針對個人登入：** [!DNL Databricks] OAuth應用程式連線及其使用者端識別碼。 您還需要一位可以註冊Co-worker重新導向URL的[!DNL Databricks]管理員。
* **對於OAuth領域：**&#x200B;用於[!DNL Genie One]存取的`ai-gateway`領域和用於重新整理權杖的`offline_access`。
* **針對[!DNL Databricks]存取：** Workspace、[!DNL Genie]以及每個成員的資料許可權。 同事未授予這些許可權。

>[!IMPORTANT]
>
>切勿在熒幕擷圖、聊天或支援票證中分享使用者端秘密、存取權杖或其他認證。

如需指示，請參閱下列[!DNL Databricks]檔案：

* [Genie One MCP](https://docs.databricks.com/aws/en/agents/mcp-tools/genie-mcp){target="_blank"}
* [啟用或停用合作夥伴OAuth應用程式](https://docs.databricks.com/aws/en/integrations/enable-disable-oauth){target="_blank"}
* [使用OAuth授權使用者存取Databricks](https://docs.databricks.com/aws/en/dev-tools/auth/oauth-u2m){target="_blank"}

## 為您的組織設定聯結器 {#configure-organization}

管理員可讓組織中的所有人使用[!DNL Databricks Genie One]聯結器。 組織頁面上的變更會套用至組織中的所有使用者。 只有組織管理員可以新增此連線。 成員無法從&#x200B;**[!UICONTROL 使用者]**&#x200B;檢視設定它。

1. 開啟&#x200B;**[!UICONTROL 自訂]**，選取&#x200B;**[!UICONTROL 組織]**，然後選取&#x200B;**[!UICONTROL 外部聯結器]**。 在&#x200B;**[!UICONTROL Databricks Genie One]**&#x200B;卡片上，選取&#x200B;**[!UICONTROL 設定]**。

1. 在&#x200B;**[!UICONTROL 設定Genie One]**&#x200B;對話方塊中，完成&#x200B;**[!UICONTROL 連線設定]**：

   | 設定 | 說明 |
   | --- | --- |
   | **[!UICONTROL Workspace主機名稱]** | 必填。 您的工作區主機名稱，例如`<workspace>.cloud.databricks.com`、`<workspace>.gcp.databricks.com`或`<workspace>.azuredatabricks.net`。 |
   | **[!UICONTROL Workspace ID]** | 每個工作區的URL選填。 透過[!DNL Databricks]自訂或舊版地區URL連線時需要。 |

   Co-worker會自動從工作區設定填入&#x200B;**[!UICONTROL 伺服器URL]**。 請勿輸入舊版[!DNL Genie]空間MCP URL。

1. 在&#x200B;**[!UICONTROL 驗證]**&#x200B;下，輸入工作區OAuth應用程式的認證。 每個成員都使用自己的[!DNL Databricks]身分來授權應用程式。

   | 設定 | 說明 |
   | --- | --- |
   | **[!UICONTROL 使用者端識別碼]** | 必填。 建立應用程式連線後[!DNL Databricks]顯示的使用者端ID。 同事使用它來將每個人傳送到[!DNL Databricks]登入頁面。 |
   | **[!UICONTROL 使用者端密碼]** | 選填。 只有在您將應用程式連線建立為機密使用者端時，才輸入密碼。 若沒有使用者端密碼，應用程式會使用公開的使用者端設定。 |

   聯結器要求[!DNL Genie One]存取許可權的`ai-gateway`範圍以及重新整理權杖的`offline_access`。 範圍為`genie`的權杖會從[!DNL Genie One]傳回HTTP 403。 請勿使用`genie`來取代`ai-gateway`。

   如需註冊指示，請選取&#x200B;**[!UICONTROL Workspace OAuth應用程式設定]**。 依照您組織的核准程式，使用OAuth應用程式並存取其要求。

   ![使用自動產生的伺服器URL、工作區主機名稱與工作區ID欄位、每個人的OAuth使用者端認證、MCP通訊協定，以及300秒的讀取逾時設定Databricks Genie One對話方塊。](./assets/databricks-genie/databricks-genie-one-org.png){width="594" zoomable="yes"}

1. 檢閱&#x200B;**[!UICONTROL 連線詳細資料]**，然後選取&#x200B;**[!UICONTROL 儲存連線]**。 通訊協定為MCP，且讀取逾時為300秒。

1. 開啟儲存的連線設定以登入並測試其工具。

聯結器提供下列工具：

| 工具 | 說明 |
| --- | --- |
| `genie_ask` | 詢問[!DNL Genie]問題。 |
| `genie_poll_response` | 檢查仍在進行中的回應狀態。 |
| `genie_get_query_result` | 擷取查詢結果。 |
| `genie_cancel_response` | 取消回應。 |

成功的測試不會確認每個成員都有必要的[!DNL Databricks]許可權。

## 使用聯結器作為成員 {#use-as-member}

管理員設定聯結器後，從您自己的&#x200B;**[!UICONTROL 自訂]**&#x200B;檢視開啟它。 成員可以檢視及測試連線，但無法變更或移除連線。

1. 開啟&#x200B;**[!UICONTROL 自訂]**，選取&#x200B;**[!UICONTROL 使用者]**，然後選取&#x200B;**[!UICONTROL 外部聯結器]**。

1. 尋找&#x200B;**[!UICONTROL Databricks Genie One]**&#x200B;卡片。 如果您的組織尚未設定聯結器，卡片會顯示&#x200B;**[!UICONTROL 未設定]**&#x200B;和&#x200B;**[!UICONTROL 尚無法使用。 您的管理員需要設定此專案。]** 成員沒有&#x200B;**[!UICONTROL 設定]**&#x200B;按鈕，因此請要求您的管理員[設定聯結器](#configure-organization)。

1. 當卡片顯示&#x200B;**[!UICONTROL 需要登入]**&#x200B;時，請開啟聯結器，開始登入，然後使用預期的帳戶登入[!DNL Databricks]。 完成任何必要的單一登入(SSO)或多重驗證(MFA)步驟。

1. 回到同事之後，請確認聯結器顯示&#x200B;**[!UICONTROL 已連線]**。 檢閱管理員啟用的工具，並視需要選取&#x200B;**[!UICONTROL 測試連線]**。

   成功的測試顯示&#x200B;**[!UICONTROL 連線成功]**&#x200B;以及可用的工具數目。

成員檢視是唯讀的。 它會顯示連線狀態以及管理員啟用的工具。 您沒有輸入組織的OAuth使用者端密碼，或變更工具選擇。 如果連線失敗，聯結器詳細資料會顯示錯誤和技術詳細資訊。 複製技術詳細資料並與管理員共用。

連線狀態無法保證存取特定資料。 [!DNL Databricks]工作區、[!DNL Genie]和資料許可權仍適用。

## 疑難排解存取權 {#troubleshoot-access}

如果設定、登入或存取失敗，請向您的管理員檢查下列專案：

| 問題 | 檢查內容 |
| --- | --- |
| 未解析伺服器URL | 輸入正確的工作區主機名稱。 使用自訂或舊版地區URL時包含工作區ID。 Co-worker會從這些設定產生伺服器URL。 |
| OAuth登入失敗或重新導向URL不相符 | [!DNL Databricks] OAuth應用程式連線已針對預期的合作環境登入重新導向URL。 使用者端ID和使用者端密碼（若已使用）均正確。 |
| [!DNL Genie One]傳回HTTP 403 | OAuth權杖具有`ai-gateway`範圍，而非`genie`範圍。 聯結器也要求`offline_access`重新整理權杖。 |
| 登入成功，但[!DNL Genie]個要求失敗 | 登入成員具有必要的工作區[!DNL Genie]和資料許可權。 您的管理員可以檢閱技術詳細資料和啟用的工具。 |
| 成員無法看見或設定聯結器 | 管理員必須先在&#x200B;**[!UICONTROL 組織]**&#x200B;檢視中設定[!DNL Databricks Genie One]。 成員無法建立此連線。 |
