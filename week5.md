
[文檔](https://cython.org/#documentation)
[下載](https://cython.org/#download)
[人們](https://cython.org/#community)
[有用的鏈接](https://cython.org/#development)
關於賽通
Cython是[Python](http://www.python.org/about/)編程語言和擴展 Cython 編程語言（基於Pyrex）的優化靜態編譯器。 它使得為 Python 編寫 C 擴展就像 Python 本身一樣容易。

Cython 為您提供 Python 和 C 的組合功能，讓您

編寫 Python 代碼，在任何時候本地[來回調用](http://docs.cython.org/src/tutorial/external.html)C 或 C++ 代碼。
[通過添加靜態類型聲明](http://docs.cython.org/src/quickstart/cythonize.html)（也[採用 Python 語法](http://docs.cython.org/en/latest/src/tutorial/pure.html#static-typing)）輕鬆地將可讀的 Python 代碼調整為純 C 性能 。
使用[組合的源代碼級調試](http://docs.cython.org/src/userguide/debugging.html) 來查找 Python、Cython 和 C 代碼中的錯誤。
[與大型數據集有效交互](http://docs.cython.org/src/userguide/memoryviews.html)，例如使用多維[NumPy 數組](http://docs.cython.org/en/latest/src/userguide/numpy_tutorial.html)。
在龐大、成熟且廣泛使用的 [CPython 生態系統](http://www.python.org/about/)中快速構建您的應用程序。
與來自遺留、低級或高性能庫和應用程序的現有代碼和數據進行本地集成。
Cython 語言是Python語言的超集，它還支持調用C 函數以及在變量和類屬性上聲明 C 類型。這允許編譯器從 Cython 代碼生成非常高效的 C代碼。C 代碼生成一次，然後使用[CPython](http://python.org/) 2.6、2.7（2.4+ 和 Cython 0.20.x）以及 3.3 和所有更高版本中的所有主要 C/C++ 編譯器進行編譯。我們定期針對所有受支持的 CPython 版本及其最新的開發中分支運行集成測試，以確保生成的代碼保持廣泛兼容並很好地適應每個版本。 [派皮](http://pypy.org/)支持正在進行中（雙方）， 自 Cython 0.17 以來被認為[大部分可用。](http://docs.cython.org/src/userguide/pypy.html)這裡總是推薦最新的 PyPy 版本。

所有這些使 Cython 成為包裝 外部 C 庫、將 CPython嵌入現有應用程序以及用於加速 Python 代碼執行的 快速 C 模塊的理想語言。



Deno 提供deno install了輕鬆安裝和分發可執行代碼的功能。

deno install [OPTIONS...] [URL] [SCRIPT_ARGS...]將安裝在URL名稱下可用的腳本EXE_NAME。

此命令創建一個精簡的可執行 shell 腳本，該腳本deno使用指定的 CLI 標誌和主模塊進行調用。它位於安裝根 bin目錄中。

例子：
```
$ deno install --allow-net --allow-read https://deno.land/std@0.159.0/http/file_server.ts
[1/1] Compiling https://deno.land/std@0.159.0/http/file_server.ts

```

要更改可執行文件名稱，請使用-n/ --name：
```
deno install --allow-net --allow-read -n serve https://deno.land/std@0.159.0/http/file_server.ts
```
默認情況下推斷可執行名稱：

嘗試獲取 URL 路徑的文件主幹。上面的例子會變成'file_server'。
如果文件主幹是通用的，例如“main”、“mod”、“index”或“cli”，並且路徑沒有父路徑，則取父路徑的文件名。否則以通用名稱解決。
如果生成的名稱具有“@...”後綴，請將其剝離。
要更改安裝根目錄，請使用--root：
```
deno install --allow-net --allow-read --root /usr/local https://deno.land/std@0.159.0/http/file_server.ts
```
安裝根目錄按優先順序確定：

--root選項
DENO_INSTALL_ROOT環境變量
$HOME/.deno
如果需要，這些必須手動添加到路徑中。
```
echo  'export PATH="$HOME/.deno/bin:$PATH"'  >> ~/.bashrc
```
您必須指定將用於在安裝時運行腳本的權限。
```
deno install --allow-net --allow-read https://deno.land/std@0.159.0/http/file_server.ts -p 8080
```
上面的命令創建了一個可執行文件file_server，它以網絡和讀取權限運行並綁定到端口 8080。

為了獲得良好的實踐，請使用該[import.meta.main](https://deno.land/manual@v1.26.1/examples/module_metadata) 習慣用法來指定可執行腳本中的入口點。

例子：
```

// https://example.com/awesome/cli.ts async  function  myAwesomeCli ( ) :  Promise < void >  { 
  // -- snip 
-- } 

if  ( import.meta.main ) { myAwesomeCli ( ) ; } 
```
  
創建可執行腳本時，請確保通過將示例安裝命令添加到存儲庫來讓用戶知道：

# 使用 deno install 安裝
```
$ deno install -n awesome_cli https://example.com/awesome/cli.ts
```
卸載
deno uninstall您可以使用命令卸載腳本。
```
$ deno uninstall file_server
```
已刪除 /Users/deno/.deno/bin/file_server 
✅ 成功卸載 file_server

輸入 .\serve


參考資料

[https://deno.land/manual@v1.26.1/tools/script_installer](https://deno.land/manual@v1.26.1/tools/script_installer)

[https://cython.org/](https://cython.org/)