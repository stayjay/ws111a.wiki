## Fetch API

Fetch API 提供了一個能獲取包含跨網路資源在的資源介面。它有點像我們所熟悉的 [XMLHttpRequest](https://developer.mozilla.org/zh-TW/docs/Web/API/XMLHttpRequest) ，但這個新的 API 提供了更強更彈性的功能。
[概念與應用](https://developer.mozilla.org/zh-TW/docs/Web/API/Fetch_API#%E6%A6%82%E5%BF%B5%E8%88%87%E6%87%89%E7%94%A8)
Fetch 提供了 [Request (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/Request) 與 [Response](https://developer.mozilla.org/zh-TW/docs/Web/API/Response) 物件，還有其他牽涉網路請求的通用定義。這能讓他們在需要的時候被使用到，不管是 service worker、Cache API、還是其他處理或更動請求回應的相類事物、或是任何需要產生有序化產生回應的用例（use case）。

它也提供了諸如 CORS 與 HTTP origin 標頭語意的分散定義，能取代分散的定義。

要發動請求並取得資源的話，請使用 [GlobalFetch.fetch (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/fetch) 方法。他實作了數種介面，並指定了 [Window](https://developer.mozilla.org/zh-TW/docs/Web/API/Window) 與 [WorkerGlobalScope (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WorkerGlobalScope)，使它可以在任何想獲取資源的環境中使用。

fetch() 方法有一個強制性的參數，就是要取得資源的網址。該方法會回傳一個不論請求成敗，都會 resolve 的 promise [回應](https://developer.mozilla.org/zh-TW/docs/Web/API/Response)。你也能選擇性地使用第二個稱為 init 的物件參數（請參見 [Request (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/Request)）。

當 [Response](https://developer.mozilla.org/zh-TW/docs/Web/API/Response) 檢索後，在請求體裡面會定義一些請求體為何，還有要如何處理的方法（請參見 Body）。

你也可以直接用 [Request() (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request) 與 [Response() (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/Response/Response) 建構子來建立請求與回應，不過你不太可能直接使用他，反而更可能是以其他 API 行動的結果為形式存在。（例如來自 service worker 的 [FetchEvent.respondWith (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/FetchEvent/respondWith)）

[中斷一次 Fetch](https://developer.mozilla.org/zh-TW/docs/Web/API/Fetch_API#%E4%B8%AD%E6%96%B7%E4%B8%80%E6%AC%A1_fetch)
各家瀏覽器已經開始加入 [AbortController](https://developer.mozilla.org/zh-TW/docs/Web/API/AbortController) 與 [AbortSignal (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) 介面（也就是 Abort API）的實驗性支援，讓 Fetch 和 XHR 這類的操作在完成前可以被中斷。詳情請參閱相關介面的文件。

[Fetch 介面](https://developer.mozilla.org/zh-TW/docs/Web/API/Fetch_API#fetch_%E4%BB%8B%E9%9D%A2)
[fetch() (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/fetch)
用於取得資源的 fetch() 方法。

[Headers (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/Headers)
代表請求/回應標頭，讓你能 query 並針對結果不同，採取不同行動。

[Request (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/Request)
代表資源請求。

[Response](https://developer.mozilla.org/zh-TW/docs/Web/API/Response)
代表資源請求的回應。

[Fetch mixin](https://developer.mozilla.org/zh-TW/docs/Web/API/Fetch_API#fetch_mixin)
Body
提供請求/回應訊息體的相關方法，能宣告內容的類別為何，以及該如何處理。


## 使用 WSL 在 Windows 上安裝 Linux

開發人員可以在 Windows 電腦上同時存取 Windows 和 Linux 的功能。 Windows 子系統 Linux 版 (WSL) 可讓開發人員直接在 Windows 上安裝 Linux 散發套件 (，例如 Ubuntu、OpenSUSE、Type、Debian、Arch Linux 等) 並使用 Linux 應用程式、公用程式和 Bash 命令列工具，不需要傳統虛擬機器或雙佈設定的額外負荷。

必要條件
您必須Windows 10版本 2004 和更新版本執行， (組建 19041 和更新版本) 或Windows 11。 [檢查更新](ms-settings:windowsupdate)。

安裝 WSL 命令
您現在可以安裝使用單一命令執行 WSL 所需的所有專案。 以滑鼠右鍵按一下並選取 [以系統管理員身分執行]，在 系統管理員 模式中開啟 PowerShell 或 Windows 命令提示字元，輸入 wsl --install 命令，然後重新開機電腦。

PowerShell

複製
wsl --install
此命令會啟用執行 WSL 並安裝 Linux 的 Ubuntu 發行版本所需的功能。 ([此預設散發可以變更](https://learn.microsoft.com/zh-tw/windows/wsl/basic-commands#install-a-specific-linux-distribution)) 。

如果您執行較舊的組建，或只是不想使用 install 命令，而且想要逐步指示，請參閱 [舊版的 WSL 手動安裝步驟](https://learn.microsoft.com/zh-tw/windows/wsl/install-manual)。

第一次啟動新安裝的 Linux 發行版本時，主控台視窗隨即開啟，系統會要求您等候檔案解壓縮並儲存在您的電腦上。 未來的所有啟動時間都應該會低於一秒。

 注意

上述命令僅適用于 WSL 完全未安裝時，如果您執行 wsl --install 並看到 WSL 解說文字，請嘗試執行 wsl --list --online 以查看可用的散發版本清單並執行 wsl --install -d <DistroName> 以安裝散發版本。 若要卸載 [WSL，請參閱卸載舊版 WSL](https://learn.microsoft.com/zh-tw/windows/wsl/troubleshooting#uninstall-legacy-version-of-wsl) 或 [取消註冊或卸載 Linux 發行版本](https://learn.microsoft.com/zh-tw/windows/wsl/basic-commands#unregister-or-uninstall-a-linux-distribution)。

變更已安裝的預設 Linux 發行版本
根據預設，已安裝的 Linux 散發套件會是 Ubuntu。 這可以使用 旗標來變更 -d 。

若要變更已安裝的散發套件，請輸入： wsl --install -d <Distribution Name> 。 以您想要安裝的散發套件名稱取代 <Distribution Name> 。
若要查看可透過線上商店下載的可用 Linux 發行版本清單，請輸入： wsl --list --online 或 wsl -l -o 。
若要在初始安裝之後安裝其他 Linux 發行版本，您也可以使用 命令： wsl --install -d <Distribution Name> 。
 提示

如果您想要在 Linux/Bash 命令列內安裝其他發行版本，而不是從 PowerShell 或命令提示字元 () 安裝其他發行版本，您必須在命令中使用.exe：或列出可用的發行版本： wsl.exe --install -d <Distribution Name>wsl.exe -l -o 。

如果您在安裝程式期間遇到問題，請檢查 [疑難排解指南的安裝區段](https://learn.microsoft.com/zh-tw/windows/wsl/troubleshooting#installation-issues)。

若要安裝未列為可用的 Linux 發行版本，您可以使用 TAR 檔案 [匯入任何 Linux 發行版本](https://learn.microsoft.com/zh-tw/windows/wsl/use-custom-distro) 。 或者在某些情況下， [如同 Arch Linux](https://wsldl-pg.github.io/ArchW-docs/How-to-Setup/)，您可以使用檔案進行安裝 .appx 。 您也可以建立自己的 [自訂 Linux 發行版本](https://learn.microsoft.com/zh-tw/windows/wsl/build-custom-distro) ，以搭配 WSL 使用。

設定 Linux 使用者資訊
安裝 WSL 之後，您必須為新安裝的 Linux 發行版本建立使用者帳戶和密碼。 若要深入瞭解，請參閱設定 [WSL 開發環境指南的最佳做法](https://learn.microsoft.com/zh-tw/windows/wsl/setup/environment#set-up-your-linux-username-and-password) 。

設定和最佳做法
建議您遵循設定[WSL 開發環境指南的最佳做法](https://learn.microsoft.com/zh-tw/windows/wsl/setup/environment)，逐步解說如何使用 VS Code 遠端伺服器設定已安裝 Linux 發行版本的使用者名稱和密碼， (s) 、使用基本 WSL 命令、安裝和自訂Windows 終端機、設定 Git 版本控制、程式碼編輯和偵錯， 檔案儲存體、設定資料庫、掛接外部磁片磁碟機、設定 GPU 加速等的最佳做法。

檢查您正在執行的 WSL 版本
您可以列出已安裝的 Linux 發行版本，並在 PowerShell 或 Windows 命令提示字元中輸入命令 wsl -l -v ，檢查每個發行版本的 WSL 版本。

若要在安裝新的 Linux 發行版本時，將預設版本設定為 WSL 1 或 WSL 2，請使用 命令： wsl --set-default-version <Version#> ，將 取代 <Version#> 為 1 或 2。

若要設定與 命令搭配 wsl 使用的預設 Linux 發行版本，請輸入： wsl -s <DistributionName> 或 wsl --setdefault <DistributionName> ，以您想要使用的 Linux 發行版本名稱取代 <DistributionName> 。 例如，從 PowerShell/CMD 輸入： wsl -s Debian 將預設散發設定為 Debian。 現在從 Powershell 執行 wsl npm init 將會在 Debian 中執行 npm init 命令。

若要從 PowerShell 或 Windows 命令提示字元內執行特定的 wsl 散發套件，而不需變更預設散發套件，請使用命令： wsl -d <DistributionName> ，將 取代 <DistributionName> 為您要使用的散發套件名稱。

如需詳細資訊，請參閱 [WSL 基本命令](https://learn.microsoft.com/zh-tw/windows/wsl/basic-commands)指南。

從 WSL 1 升級至 WSL 2 的版本
使用 wsl --install 命令安裝的新 Linux 安裝預設會設定為 WSL 2。

wsl --set-version命令可用來從 WSL 2 降級至 WSL 1，或將先前安裝的 Linux 發行版本從 WSL 1 降級至 WSL 2。

若要查看 Linux 發行版本是否設定為 WSL 1 或 WSL 2，請使用 命令： wsl -l -v 。

若要變更版本，請使用 命令： wsl --set-version <distro name> 2 以您要更新的 Linux 發行版本名稱取代 <distro name> 。 例如， wsl --set-version Ubuntu-20.04 2 會將您的 Ubuntu 20.04 發行版本設定為使用 WSL 2。

如果您在可用的命令之前 wsl --install 手動安裝 WSL，您可能也需要啟用 WSL 2 所使用的 [虛擬機器選擇性元件](https://learn.microsoft.com/zh-tw/windows/wsl/install-manual#step-3---enable-virtual-machine-feature) ，並在尚未這麼做時 [安裝核心套件](https://learn.microsoft.com/zh-tw/windows/wsl/install-manual#step-4---download-the-linux-kernel-update-package) 。

若要深入瞭解，請參閱 [WSL 的命令參考，以取得 WSL](https://learn.microsoft.com/zh-tw/windows/wsl/basic-commands) 命令清單、 [比較 WSL 1 和 WSL 2](https://learn.microsoft.com/zh-tw/windows/wsl/compare-versions) 的指引，以取得用於工作案例的指引，或設定 [WSL 開發環境的最佳做法](https://learn.microsoft.com/zh-tw/windows/wsl/setup/environment) ，以取得使用 WSL 設定良好開發工作流程的一般指引。

使用 WSL 執行多個 Linux 發行版本的方式
WSL 支援以您想要安裝的方式執行許多不同的 Linux 發行版本。 這包括從 [Microsoft Store](https://aka.ms/wslstore)選擇散發套件、 [匯入自訂散發](https://learn.microsoft.com/zh-tw/windows/wsl/use-custom-distro)套件，或 [建置您自己的自訂散發套件](https://learn.microsoft.com/zh-tw/windows/wsl/build-custom-distro)。

安裝之後，有數種方式可以執行 Linux 發行版本：

[安裝Windows 終端機](https://learn.microsoft.com/zh-tw/windows/terminal/get-started) (建議) 使用Windows 終端機支援您想要安裝的許多命令列，並可讓您在多個索引標籤或視窗窗格中開啟它們，並在多個 Linux 散發套件或其他命令列之間快速切換， (PowerShell、命令提示字元、PowerShell、Azure CLI 等) 。 您可以使用獨特的色彩配置、字型樣式、大小、背景影像和自訂鍵盤快速鍵，完全自訂終端機。 [深入了解。](https://learn.microsoft.com/zh-tw/windows/terminal)
您可以流覽 Windows [開始] 功能表並輸入已安裝發行版本的名稱，直接開啟 Linux 發行版本。 例如：「Ubuntu」。 這會在自己的主控台視窗中開啟 Ubuntu。
從 Windows 命令提示字元或 PowerShell，您可以輸入已安裝發行版本的名稱。 例如： ubuntu
從 Windows 命令提示字元或 PowerShell，您可以輸入：，在目前的命令列內開啟預設 Linux 發行版本。 wsl.exe
從 Windows 命令提示字元或 PowerShell，您可以輸入： wsl [command] ，在目前的命令列內使用預設 Linux 發行版本，而不需輸入新的發行版本。 以 [command] WSL 命令取代 ，例如： wsl -l -v 列出已安裝的散發套件，或 wsl pwd 查看目前目錄路徑在 wsl 中掛接的位置。 從 PowerShell，命令 get-date 會提供 Windows 檔案系統的日期，並提供 wsl date 來自 Linux 檔案系統的日期。
您選取的方法應該取決於您執行的動作。 如果您已在 Windows 提示字元或 PowerShell 視窗中開啟 WSL 命令列並想要結束，請輸入命令： exit 。


## FormData

該FormData接口提供了一種輕鬆構建一組表示表單字段及其值的鍵/值對的方法，然後可以使用[fetch()](https://developer.mozilla.org/en-US/docs/Web/API/fetch)or[XMLHttpRequest.send()](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/send)方法輕鬆發送這些鍵/值對。如果編碼類型設置為 ，它使用的格式與表單將使用的格式相同"multipart/form-data"。

如果您想以使用簡單提交[URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)的方式生成查詢參數，也可以將其直接傳遞給構造函數。[<form>](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form)GET

一個對象實現FormData可以直接在[for...of](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...of)結構中使用，而不是[entries()](https://developer.mozilla.org/en-US/docs/Web/API/FormData/entries):for (const p of myFormData)等同於for (const p of myFormData.entries()).

注意：此功能在[Web Workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API)中可用。

[構造器](https://developer.mozilla.org/en-US/docs/Web/API/FormData#constructor)
[FormData()](https://developer.mozilla.org/en-US/docs/Web/API/FormData/FormData)
創建一個新FormData對象。

[實例方法](https://developer.mozilla.org/en-US/docs/Web/API/FormData#instance_methods)
[FormData.append()](https://developer.mozilla.org/en-US/docs/Web/API/FormData/append)
將新值附加到對象內的現有鍵上FormData，或者如果鍵不存在則添加該鍵。

[FormData.delete()](https://developer.mozilla.org/en-US/docs/Web/API/FormData/delete)
從對像中刪除鍵/值對FormData。

[FormData.entries()](https://developer.mozilla.org/en-US/docs/Web/API/FormData/entries)
返回[迭代器](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols)迭代包含在FormData.

[FormData.get()](https://developer.mozilla.org/en-US/docs/Web/API/FormData/get)
從對像中返回與給定鍵關聯的第一個值FormData。

[FormData.getAll()](https://developer.mozilla.org/en-US/docs/Web/API/FormData/getAll)
從 中返回與給定鍵關聯的所有值的數組FormData。

[FormData.has()](https://developer.mozilla.org/en-US/docs/Web/API/FormData/has)
返回對FormData像是否包含某個鍵。

[FormData.keys()](https://developer.mozilla.org/en-US/docs/Web/API/FormData/keys)
返回一個[迭代器](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols)，該迭代器遍歷 中包含的鍵/值對的所有鍵FormData。

[FormData.set()](https://developer.mozilla.org/en-US/docs/Web/API/FormData/set)
為對象內的現有鍵設置新值FormData，或者添加鍵/值（如果尚不存在）。

[FormData.values()](https://developer.mozilla.org/en-US/docs/Web/API/FormData/values)
返回一個[迭代器](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols)，該迭代器迭代 中包含的所有值FormData。

### 參考資料

[https://developer.mozilla.org/zh-TW/docs/Web/API/Fetch_API](https://developer.mozilla.org/zh-TW/docs/Web/API/Fetch_API)

[https://learn.microsoft.com/zh-tw/windows/wsl/install](https://learn.microsoft.com/zh-tw/windows/wsl/install)

[https://developer.mozilla.org/en-US/docs/Web/API/FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData)

