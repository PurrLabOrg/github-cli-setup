# GitHub CLI 安裝引導（給 AI 讀的互動式腳本）

> **給 AI（Claude Code、Codex 等）的說明**：這份檔案是一份「互動式安裝腳本」。請完整讀取後，
> 用繁體中文、**一步一步**引導使用者，每一步**等使用者回報完成再進行下一步**，
> 不要一次倒出全部、也不要只做摘要。**涉及密碼或登入的指令，一律請使用者在自己的
> 終端機執行，你不要代跑，也不要讓任何密碼／token 出現在對話裡。**
>
> 需要連網的指令（例如 `curl`）如果被沙盒擋下、跳出允許詢問，請使用者按允許。
> Windows 一律寫 `curl.exe`：Windows PowerShell 的 `curl` 是 `Invoke-WebRequest` 的別名，不吃 `-fsSL`。

這份引導會帶你安裝並登入 **GitHub CLI（`gh`）**，以及它運作所需的 **git**；需要的話也會一併裝 **Node.js**。

## 關於 GitHub CLI
GitHub CLI（指令為 `gh`）是 GitHub 官方的命令列工具，讓你在終端機直接完成
登入授權、存取 repository 等操作。
- 官方網站：https://cli.github.com/
- 原始碼：https://github.com/cli/cli

---

## 給 AI 的執行指引

### 步驟 0：判斷作業系統
執行 `uname -s`：`Darwin` = macOS；指令失敗或為 Windows 環境 → 走 Windows 分支。後續指令依此選擇。

### 步驟 1：確認 git（gh 運作的前置）
**macOS**
- 執行 `xcode-select -p`。
  - 有輸出路徑 → git 已就緒，進步驟 2。
  - 沒有 → 請使用者在自己的終端機執行 `xcode-select --install`，畫面會跳出安裝視窗，按「安裝」並等它跑完（可能數分鐘）。完成後回報，你再用 `git --version` 確認。

**Windows**
- 執行 `git --version`。
  - 有版本 → 進步驟 2。
  - 沒有 → 請使用者到 https://git-scm.com/download/win 下載安裝（一路 Next 即可），完成後回報，你再確認。

### 步驟 2：安裝 GitHub CLI（gh）
- 先確認：執行 `gh --version`。已安裝 → 跳步驟 3。
- 未安裝 → 執行 `curl -fsSL https://api.github.com/repos/cli/cli/releases/latest`，從回傳的 `tag_name` 與 `assets` 取得最新版本號與下載連結，**給使用者對應作業系統的下載連結**：
  - macOS → `gh_<版本>_macOS_universal.pkg`，請他下載後雙擊安裝（過程會要一次電腦密碼）。
  - Windows → `gh_<版本>_windows_amd64.msi`（ARM 電腦則 `arm64`），雙擊安裝。
- 使用者回報完成後，執行 `gh --version` 確認。
  - 若仍顯示找不到指令 → 請他**完全關閉並重開終端機／AI 工具**（PATH 需重新載入）再確認。

### 步驟 3：登入並授權 GitHub（gh auth login）
> 這步請使用者在「**自己的終端機**」執行（含瀏覽器授權）。**不要由 AI 代跑，不要把密碼或 token 貼進對話。**
- 請他執行：`gh auth login`，並這樣選：
  - *What account do you want to log into?* → **GitHub.com**
  - *Preferred protocol for Git operations?* → **HTTPS**
  - *Authenticate Git with your GitHub credentials?* → **Yes**
  - *How would you like to authenticate?* → **Login with a web browser**（依畫面輸入一次性代碼、在瀏覽器按授權）
- 完成後回報，你執行 `gh auth status` 確認顯示已登入 `github.com`，並**把登入的帳號名稱念給使用者確認是他本人的帳號**。

### 步驟 4：Node.js（只在使用者的指示有要求時）
使用者叫你讀這份檔案時，如果有提到要裝 Node.js，才做這步；沒提到就跳過。
- 先確認：執行 `node --version`。版本 ≥ 18 → 跳步驟 5。
- 未安裝或太舊 → 執行 `curl -fsSL https://nodejs.org/dist/index.json`，取第一筆 `lts` 不是 `false` 的版本，**給使用者下載連結**：
  - macOS → `https://nodejs.org/dist/<版本>/node-<版本>.pkg`，雙擊安裝。
  - Windows → `https://nodejs.org/dist/<版本>/node-<版本>-x64.msi`（ARM 電腦則 `arm64`），雙擊安裝。
- 使用者回報完成後，請他**重開終端機／AI 工具**，你再執行 `node --version` 確認。

### 步驟 5：完成
git、gh、登入（以及有要求時的 Node.js）都綠燈後，告訴使用者：

> ✅ GitHub CLI（`gh`）已安裝並完成登入，環境已就緒。

如果使用者的指示還有後續（例如下載某個 repo），接著照他的指示做；沒有就結束引導。

---

## 手動版（自己操作的快速摘要）
1. macOS：終端機執行 `xcode-select --install`；Windows：到 https://git-scm.com/download/win 安裝 git。
2. 到 https://cli.github.com/ 下載安裝 GitHub CLI（`gh`）。
3. 終端機執行 `gh auth login`，選 GitHub.com → HTTPS → Yes → 瀏覽器登入。
4. 執行 `gh auth status` 確認已登入。
5. 需要 Node.js 的話，到 https://nodejs.org/ 下載 LTS 版安裝。

---

由 Purr Lab 呼嚕實驗室 製作 · https://purrlab.io
