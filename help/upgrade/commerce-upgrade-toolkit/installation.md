---
title: 安裝及設定Commerce升級工具組
description: 瞭解如何安裝Commerce升級工具組，並設定您的Adobe Commerce專案，以使用GitHub Copilot或Claude Code進行AI輔助升級。
feature: Upgrade
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 2acc001f3a65ff45dc083b284e7089ee47344533
workflow-type: tm+mt
source-wordcount: '1960'
ht-degree: 0%
---

# 安裝及設定

設定Commerce升級工具組，使用GitHub Copilot或Claude Code評估、規劃及執行Adobe Commerce升級。 選擇您的主機終端機或現有的Linux開發容器以安裝工具組外掛程式，並設定您的程式碼代理程式使用的Commerce專案。

>[!NOTE]
>
>Commerce升級工具組目前提供測試版版本。 功能、命令和行為可能會在一般可用性之前變更。

Commerce Upgrade Toolkit會使用[升級相容性工具](../upgrade-compatibility-tool/overview.md) (UCT)來評估您的專案，然後引導您規劃和套用升級。

## 先決條件

下列要求適用於安裝。 您第一次評估的其他需求列於[在程式碼代理程式中開啟專案](#open-the-project-in-your-coding-agent)下。

| 需求 | 詳細資料 |
| --- | --- |
| 開發環境 | Node.js 22或更新版本以及npm，安裝在您的主機（macOS、Linux或透過WSL的Windows）上，或專案的Linux開發容器內。 不支援原生Windows安裝。 |
| Commerce專案 | 具有`composer.json`和`bin/magento`的現有本機或開發籤出，可由一般開發使用者寫入。 在主機設定中，專案路徑及其父目錄不得包含符號連結。 |
| 編碼代理程式 | GitHub Copilot或Claude程式碼，已安裝並驗證。 |

>[!NOTE]
>
>使用沒有生產存取權或認證的開發環境。 請勿以root身分執行安裝程式，或使用`sudo`安裝工具組。 開始升級之前，請備份您的本機資料庫和`app/etc/env.php`檔案。

## 設定功能

`aio commerce upgrade tools-setup`命令會從npm下載工具組，並在Commerce專案中安裝所選編碼代理程式的工作流程檔案。 它驗證已安裝版本和Managed檔案的完整性，然後將`upgrade-workflow.md`和`upgrade-runbook.md`複製到專案的`docs/`資料夾。 安裝程式會寫入工具組檔案，但不會安裝UCT或修改應用程式程式碼、專案npm相依性或專案npm鎖定檔案。

提示選取專案的代理程式工具組時，請選擇GitHub Copilot或Claude Code。 `@adobe/commerce-upgrade-toolkit`外掛程式提供安裝程式命令，是唯一的必要外掛程式。 請勿取代`aio commerce extensibility tools-setup`，這會針對Commerce擴充性設定不同的工具。

| 代理程式 | 已安裝的檔案 | 版本標籤 |
| --- | --- | --- |
| GitHub Copilot | `.github/`個指示、代理程式、技能和協助程式 | `.github/context/.commerce-upgrade-version` |
| 克勞德程式碼 | `.claude/`個工作流程與協助程式，加上`CLAUDE.md` | `.claude/context/.commerce-upgrade-version` |

只有在設定報告完成後才繼續。 僅下載的套件或版本標籤無法證明安裝程式成功。 在啟動工作流程之前解決報告的錯誤。

## 選擇執行設定的位置

選擇下列一個設定環境。 在任一環境中，安裝Adobe I/O CLI和工具套件外掛程式，然後執行安裝程式並選取[!UICONTROL GitHub Copilot]或[!UICONTROL Claude Code]。 這兩個選項都會將工作流程檔案複製到相同的Commerce專案。 您不需要同時在這兩個位置安裝工具組。

若為選項A、Node.js、Adobe I/O CLI和工具組外掛程式，則會在您的主機上執行。 您不需要將它們安裝在Commerce容器中。

- **選項A：主機終端機** — 透過WSL使用macOS、Linux或Windows。 如果您使用macOS或開發容器無法連線npm登入，請選擇此選項。
- **選項B： Linux開發容器** — 如果您偏好在容器內安裝CLI和外掛程式，請使用此選項。 容器必須具有Node.js 22或更新版本，並且可存取npm登入。

| 元件 | 執行位置 |
| --- | --- |
| Adobe I/O CLI、工具套件外掛程式及設定 | 在主機上選項A，或是在開發容器內選項B。 |
| 編碼代理程式 | 在主機上，存取相同的Commerce簽出和已安裝的工作流程檔案。 |
| Magento、Composer和UCT指令 | 在專案的現有開發環境中，透過工作流程偵測到的命令包裝函式，或直接在純Linux shell中。 |

完成選取的選項後，請繼續[在程式碼代理程式中開啟專案](#open-the-project-in-your-coding-agent)。

## 選項A：從主機終端機設定

在主機終端機中執行以下步驟。 在Windows上，請使用WSL而非原生Windows shell。 您的Commerce容器會維持原狀。

1. 檢查Node.js和npm：

   ```bash
   node --version
   npm --version
   ```

   在繼續之前，請確認Node.js的版本是22或更高版本。 如果Node.js遺失或早於22版，請安裝或更新。

1. 安裝Adobe I/O CLI並進行驗證：

   ```bash
   npm install --global @adobe/aio-cli
   aio --version
   ```

   如果已安裝`aio`，請略過安裝並執行`aio --version`。 如果npm報告`EACCES`，請使用[使用者首頁安裝步驟](#install-adobe-io-cli)，而非`sudo`。 這些步驟也可在主機上運作。

1. 安裝Toolkit外掛程式，並驗證安裝程式是否可用：

   ```bash
   aio plugins:install @adobe/commerce-upgrade-toolkit
   ```

   如果已安裝外掛程式，請使用`aio plugins:update`更新它，然後驗證安裝程式說明。 1.0.9之前的外掛程式版本會拒絕macOS主機。

1. 前往主機上的Commerce專案根目錄，然後執行安裝程式：

   ```bash
   cd /path/to/commerce/project
   ls composer.json bin/magento
   aio commerce upgrade tools-setup
   ```

   使用專案的主機路徑，其中或其父目錄中不含符號連結。 在執行安裝程式之前，請使用`cd -P /path/to/commerce/project`解析連結的路徑。 出現提示時選擇&#x200B;**[!UICONTROL GitHub Copilot]**&#x200B;或&#x200B;**[!UICONTROL Claude Code]**。 請參閱[範例安裝程式輸出](#example-setup-output)。

如果專案的檔案系統無法提供安裝程式所需的受保護寫入，請使用本機磁碟區或工具組的[臨時Linux容器備援](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container)。 在macOS上，某些網路或外部磁碟區不支援必要的以資訊節點為基礎的`/.vol`路徑。

確認安裝程式報告已完成，然後繼續[在程式碼代理程式中開啟專案](#open-the-project-in-your-coding-agent)。 您不需要完成選項B。

## 選項B：在Linux開發容器中設定

在專案的Linux開發殼層中執行以下步驟。 在主機上安裝或更新工具不會變更容器的執行階段。

### 進入Linux開發殼層

啟動您專案的現有開發環境。 從&#x200B;**主機終端機**，使用針對該環境記錄的命令輸入其Linux shell。

| 環境 | 殼層命令範例 |
| --- | --- |
| 典獄長 | `warden shell` |
| 適用於Commerce的Cloud Docker | `./bin/magento-docker bash` （若由專案提供）；否則`docker compose run --rm deploy bash`。 |
| Markshust Docker Magento | `bin/bash` |
| 其他Docker撰寫環境 | 識別具有`docker compose ps`的開發服務，然後執行`docker compose exec <service> bash`。 |
| 其他Docker環境 | 識別具有`docker ps`的開發容器，然後執行`docker exec -it <container> bash`。 |
| 不含Docker的Linux | 在Commerce專案根目錄下使用一般終端機。 |

將預留位置取代為您的實際服務或容器名稱。 選擇掛載Commerce來源的服務，而非資料庫或快取服務。 如果Bash無法使用，請使用`sh`，並在其Shell協助程式不同時，依照您環境的檔案操作。

在開發殼層內，驗證作業系統和執行階段：

```bash
uname -s
node --version
npm --version
```

僅當`uname -s`報告`Linux`且Node.js為22版或更新版本時才繼續。 在主機上安裝或更新Node.js不會變更容器執行階段。

>[!NOTE]
>
>`docker compose run --rm deploy bash`啟動暫存容器。 透過設定保持該Shell開啟。 使用您環境支援的設定來儲存開發使用者的首頁，或預期在重新建立容器後重新安裝CLI和外掛程式。

### 安裝Adobe I/O CLI

在Linux開發殼層中分別執行這些命令。

1. 將使用者擁有的安裝目錄新增至`PATH`：

   ```bash
   export PATH="$HOME/.local/bin:$PATH"
   ```

   在開發使用者的shell啟動檔案（例如`~/.bashrc`或`~/.zshrc`）中保留此行。

1. 安裝Adobe I/O CLI：

   ```bash
   npm install --global --prefix "$HOME/.local" @adobe/aio-cli
   ```

   如果已為此開發使用者安裝CLI，請略過安裝。

1. 驗證CLI：

   ```bash
   aio --version
   ```

### 安裝工具組外掛程式

在同一Linux殼層中，安裝外掛程式，並驗證其安裝指令是否可用：

```bash
aio plugins:install @adobe/commerce-upgrade-toolkit
aio commerce upgrade tools-setup --help
```

如果已安裝外掛程式，請使用`aio plugins:update`更新它，然後驗證安裝程式說明。

### 設定Commerce專案

從您的Commerce專案根目錄執行安裝程式，以安裝所選編碼代理程式的工作流程。

1. 移至Linux **內的Commerce專案根目錄**：

   ```bash
   cd /path/to/commerce/project/in/container
   ls composer.json bin/magento
   ```

   使用容器的專案路徑，而不是如`/Users/...`的主機路徑。 如果您已位於專案根目錄，請略過`cd`。

1. 執行安裝程式：

   ```bash
   aio commerce upgrade tools-setup
   ```

1. Select **[!UICONTROL GitHub Copilot]**&#x200B;或&#x200B;**[!UICONTROL Claude Code]**&#x200B;在提示時顯示。 若要明確選取代理程式，請執行下列動作：

   ```bash
   aio commerce upgrade tools-setup --agent "GitHub Copilot"
   ```

   對於Claude程式碼，請使用`--agent "Claude Code"`。 請參閱[範例安裝程式輸出](#example-setup-output)。

CLI和外掛程式會安裝在容器使用者的家中，與Commerce來源分開。 如果該本位目錄未持續存在，請在重新建立容器後重新安裝CLI和外掛程式。

確認安裝程式報告已完成，然後繼續[在程式碼代理程式中開啟專案](#open-the-project-in-your-coding-agent)。 您不需要完成選項A。

## 在程式碼代理程式中開啟專案

在GitHub Copilot或Claude Code中開啟相同的Commerce簽出，然後重新啟動或重新載入代理程式工作階段。

開始第一次評估前，請先檢閱這些需求。 安裝工具組不需要他們。

| 需求 | 詳細資料 |
| --- | --- |
| 備份 | 在您開始每個升級躍點之前，對您的本機資料庫和`app/etc/env.php` （包括加密金鑰）進行備份。 將備份儲存在專案存放庫之外。 |
| 檔案研究 | Python 3具有受信任的CA存放區和curl，編碼代理程式可在其中執行研究。 |
| 相容性評估 | 完整的評估需要運作中的UCT、成功的必要掃描以及支援的標準化。 如果缺少UCT，代理程式可以在您核準確切的命令後，將獨立副本安裝到專案中。 |

對於任一安裝選項，如果透過專案的繫結掛載或雙向同步在同一簽出中看到安裝的檔案，則代理程式可以在主機上執行。 重新載入前，請等待同步處理。

工作流程會偵測Warden、Cloud Docker、Markshust、其他Docker設定或一般Linux殼層，並透過適當的包裝函式（例如`warden shell --`）在該開發環境中執行Magento、Composer和UCT命令。 在主機上安裝工作流程檔案不會授予在核准的開發環境之外執行專案作業的許可權。

在&#x200B;**代理程式聊天中，而非終端機**，執行：

```text
/upgrade-hop
```

第一次執行會啟動評估階段，這是唯讀相容性評估。 代理程式會要求您提供版本和目標版本，或建議目標。 請針對每個下一個階段再次執行`/upgrade-hop`。 繼續使用[使用狀況並升級工作流程](usage.md)以取得完整工作流程，或隨時執行`/upgrade-help`以檢視下一個步驟。

您也可以用淺白語言說明您想要的內容，例如：「評估是否將此專案升級至Adobe Commerce 2.4.9。」 請參閱[自然語言提示](usage.md#use-natural-language-prompts)。

## 減少編輯器核准提示（選擇性）

您的編碼代理程式或編輯器可以單獨請求執行終端機命令的許可權。 若要減少這些提示，請使用您的代理程式或編輯器許可權設定，為完全的唯讀命令設定核准。

以下範例使用Claude程式碼安裝：

- `node .claude/scripts/assess_tools.mjs next-steps`
- `php -v`

對於GitHub Copilot，請在協助程式路徑中使用`.github/`而非`.claude/`。

保留`bin/magento --version`需每次執行核准，因為它從簽出及其相依性執行PHP。

如果命令在環境包裝函式中執行，請將該包裝函式納入其設定的模式。 例如，將`"/^php -v$/"`取代為`"/^warden shell -c 'php -v'$/"`以符合`warden shell -c 'php -v'`。 將直接在主機上執行的命令保留為未包裝狀態。

>[!NOTE]
>
>請勿廣泛核准命令或開啟允許全部選項。 保持核准僅限於完全的唯讀命令。 這些許可權不會取代工具組工作流程核准。

## 更新工具組

在安裝CLI外掛程式的相同位置（選項A的主機或選項B的容器）並以相同使用者的身分更新：

```bash
aio plugins:update
```

1.0.9之前的外掛程式版本會拒絕macOS主機，因此請在重新執行安裝程式之前更新外掛程式。

從相同環境中的Commerce專案根目錄中，重新執行設定並選取相同的代理程式：

```bash
aio commerce upgrade tools-setup
```

設定會保留專案擁有的指示和狀態、報告受管理檔案的變更，並拒絕降級。 外掛程式更新與更新專案安裝的工作流程不同。 更新外掛程式後重新執行專案設定，然後重新啟動或重新載入編碼代理程式。

在繼續保留的安裝之前，請停止現有的代理程式工作階段，並檢閱工具組的[existing-install修復指引](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md)。 更新Managed資產不會撤銷先前授與的主機許可權或移除所有舊版鉤點。

如果安裝或更新失敗，請參閱[疑難排解](troubleshooting.md)。

## 設定指令選項 {#setup-options}

使用這些選項搭配`aio commerce upgrade tools-setup`來選取編碼代理程式、專案目錄或工具組版本。

| 選項 | 用途 |
| --- | --- |
| `--agent`, `-a` | Select `GitHub Copilot`或`Claude Code`。 如果省略則提示。 |
| `--project`, `-p` | Select和現有的Commerce專案。 預設為目前目錄。 |
| `--tools-version`, `-v` | Select是確切的工具組版本或npm標籤。 預設為`latest`。 |

## 範例設定輸出

下列範例顯示安裝外掛程式後，GitHub Copilot和Claude Code的設定輸出。 專案路徑為預留位置；版本號碼、套件計數和時間會依安裝而有所差異。

### GitHub Copilot

此範例顯示已完成的GitHub Copilot安裝，包括複製的工作流程檔案和後續步驟。

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 2
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 1s
Downloaded toolkit v1.0.15 for GitHub Copilot
Installing toolkit in /path/to/commerce/project...

✅ Adobe Commerce Upgrade Toolkit (GitHub Copilot) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .github/commerce-upgrade-legal/LICENSE
     - .github/commerce-upgrade-legal/COPYRIGHT
     - .github/agents/
     - .github/skills/
     - .github/instructions/
     - .github/hooks/
     - .github/scripts/
     - .github/context/
     - .github/copilot-settings-notes.md
     - .github/copilot-instructions.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in VS Code with GitHub Copilot Chat enabled.
     2. Run the upgrade-hop skill. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Run upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Run the upgrade-help skill anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
     5. See .github/copilot-settings-notes.md for the Bash-permissions/hooks gaps Copilot cannot mechanically enforce.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (github-copilot)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: GitHub Copilot
Restart your coding agent, then run /upgrade-hop to begin.
```

### 克勞德程式碼

此範例使用已包含`CLAUDE.md`的專案。 安裝程式會保留現有的檔案。

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 1
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 3s
Downloaded toolkit v1.0.15 for Claude Code
Installing toolkit in /path/to/commerce/project...
  ℹ️  CLAUDE.md already exists — skipped (keeping existing).

✅ Adobe Commerce Upgrade Toolkit (Claude Code) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .claude/commerce-upgrade-legal/LICENSE
     - .claude/commerce-upgrade-legal/COPYRIGHT
     - .claude/commands/
     - .claude/agents/
     - .claude/skills/
     - .claude/guardrails/
     - .claude/hooks/
     - .claude/scripts/
     - .claude/context/
     - .claude/settings.json
     - .claude/settings.json
     - CLAUDE.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in your terminal and run: claude
     2. Type /upgrade-hop. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Type /upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Type /upgrade-help anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (claude-code)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: Claude Code
Restart your coding agent, then run /upgrade-hop to begin.
```
