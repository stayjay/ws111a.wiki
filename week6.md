# 使用 NPM 安裝 EJS 很容易。
```
$ npm install ejs
```
## 利用
向 EJS 傳遞一個模板字符串和一些數據。BOOM，你有一些 HTML。
```
let ejs = require('ejs');
let people = ['geddy', 'neil', 'alex'];
let html = ejs.render('<%= people.join(", "); %>', {people: people});
```
## 命令行界面
給它一個模板文件和一個數據文件，並指定一個輸出文件。
```
ejs ./template_file.ejs -f data_file.json -o ./output.html
```
## 瀏覽器支持
[從最新版本](https://github.com/mde/ejs/releases/latest)下載瀏覽器構建，並在腳本標籤中使用它。
```
<script src="ejs.js"></script>
<script>
  let people = ['geddy', 'neil', 'alex'];
  let html = ejs.render('<%= people.join(", "); %>', {people: people});
</script>
```
## 文檔
例子
```
<% if (user) { %>
  <h2><%= user.name %></h2>
<% } %>
```
## 用法
```
let template = ejs.compile(str, options);
template(data);
// => Rendered HTML string

ejs.render(str, data, options);
// => Rendered HTML string

ejs.renderFile(filename, data, options, function(err, str){
    // str => Rendered HTML string
});
```
## 選項
cache編譯的函數被緩存，需要filename
filename用於cache鍵緩存，用於包含
root使用絕對路徑（例如，/file.ejs）為包含設置項目根目錄。可以是數組以嘗試解析來自多個目錄的包含。
views解析包含相對路徑時要使用的路徑數組。
context函數執行上下文
compileDebugfalse未編譯調試工具時
client返回獨立編譯的函數
delimiter用於內部分隔符的字符，默認為 '%'
openDelimiter用於打開分隔符的字符，默認為 '<'
closeDelimiter用於關閉分隔符的字符，默認為 '>'
debug輸出生成的函數體
strict當設置為 `true` 時，生成的函數處於嚴格模式
_with是否使用with() {}構造。如果false那麼當地人將被存儲在對locals像中。（暗示`--strict`）
localsName不使用with默認值時用於存儲局部變量的對象的名稱locals
rmWhitespace刪除所有可安全刪除的空格，包括前導和尾隨空格。它還-%>為所有 scriptlet 標記啟用了更安全的行 slurping 版本（它不會在行中間去除新的標記行）。
escape<%=與構造一起使用的轉義函數。它用於渲染並.toString()在客戶端函數的生成中被編輯。（默認轉義 XML）。
outputFunctionName設置為一個字符串（例如，'echo'或'print'），用於在 scriptlet 標記內打印輸出的函數。
async時true，EJS 將使用異步函數進行渲染。（取決於 JS 運行時中的 async/await 支持。
## 標籤
<%'Scriptlet' 標籤，用於控制流，無輸出
<%_'Whitespace Slurping' Scriptlet 標籤，去掉它之前的所有空格
<%=將值輸出到模板中（HTML 轉義）
<%-將未轉義的值輸出到模板中
<%#註釋標籤，不執行，不輸出
<%%輸出文字 '<%'
%>普通的結束標籤
-%>修剪模式（'newline slurp'）標籤，在換行符之後修剪
_%>'Whitespace Slurping' 結束標籤，刪除其後的所有空格
## 包括
包含與include調用的模板相關。（這需要 'filename' 選項。）例如，如果您有“./views/users.ejs”和“./views/user/show.ejs”，您將使用<%- include('user/show'); %>.

您可能希望將原始輸出標記 ( <%-) 與包含一起使用，以避免對 HTML 輸出進行雙重轉義。
```
<ul>
  <% users.forEach(function(user){ %>
    <%- include('user/show', {user: user}); %>
  <% }); %>
</ul>
```
## 命令行界面
EJS 附帶一個功能齊全的命令行界面。選項類似於 JavaScript 代碼中使用的選項：

cache編譯的函數被緩存，需要filename
-o / --output-file FILE 將渲染輸出寫入 FILE 而不是標準輸出。
-f / --data-file FILE 必須是 JSON 格式。使用來自 FILE 的解析輸入作為渲染數據。
-i / --data-input STRING 必須採用 JSON 格式和 URI 編碼。使用來自 STRING 的解析輸入作為渲染數據。
-m / --delimiter CHARACTER 使用帶尖括號的 CHARACTER 打開/關閉（默認為 %）。
-p / --open-delimiter CHARACTER 使用 CHARACTER 而不是左尖括號打開。
-c / --close-delimiter CHARACTER 使用 CHARACTER 而不是直角括號來關閉。
-s / --strict 當設置為 `true` 時，生成的函數處於嚴格模式
-n / --no-with 對 vars 使用 'locals' 對象，而不是使用 `with`（暗示 --strict）。
-l / --locals-name 不使用 `with` 時用於存儲局部變量的對象的名稱。
-w / --rm-whitespace 刪除所有可安全刪除的空格，包括前導和尾隨空格。
-d / --debug 輸出生成的函數體
-h / --help 顯示此幫助消息。
-V/v / --version 顯示 EJS 版本。
一些使用示例：
```
$ ejs -p [ -c ] ./template_file.ejs -o ./output.html
$ ejs ./test/fixtures/user.ejs name=Lerxst
$ ejs -n -l _ ./some_template.ejs -f ./data_file.json
```
## 自定義分隔符
自定義分隔符可以基於每個模板應用，也可以全局應用：
```
let ejs = require('ejs'),
    users = ['geddy', 'neil', 'alex'];

// Just one template
ejs.render('<?= users.join(" | "); ?>', {users: users},
    {delimiter: '?'});
// => 'geddy | neil | alex'

// Or globally
ejs.delimiter = '$';
ejs.render('<$= users.join(" | "); $>', {users: users});
// => 'geddy | neil | alex'
```
## 緩存
EJS 附帶一個基本的進程內緩存，用於緩存用於呈現模板的中間 JavaScript 函數。使用 Node 的 `lru-cache` 庫很容易插入 LRU 緩存：
```
let ejs = require('ejs'),
    LRU = require('lru-cache');
ejs.cache = LRU(100); // LRU cache with 100-item limit
```
如果要清除 EJS 緩存，請調用ejs.clearCache. 如果您正在使用 LRU 緩存並且需要不同的限制，只需將 `ejs.cache` 重置為 LRU 的新實例。

## 自定義文件加載器
默認的文件加載器是fs.readFileSync，如果你想自定義它，你可以設置ejs.fileLoader.
```
let ejs = require('ejs');
let myFileLoader = function (filePath) {
  return 'myFileLoader: ' + fs.readFileSync(filePath);
};

ejs.fileLoader = myFileLoader;
```
使用此功能，您可以在閱讀模板之前對其進行預處理。

## 佈局
EJS 並不特別支持塊，但可以通過包含頁眉和頁腳來實現佈局，如下所示：
```
<%- include('header'); -%>
<h1>
  Title
</h1>
<p>
  My page
</p>
<%- include('footer'); -%>
```
客戶端支持
轉到[最新版本](https://github.com/mde/ejs/releases/latest)，下載 ./ejs.js或./ejs.min.js. 或者，您可以通過克隆存儲庫並運行jake build（或者$(npm bin)/jake build如果未全局安裝 jake）自己編譯它。

在您的頁面上包含這些文件之一，並且ejs應該在全球範圍內可用

例子
```
<div id="output"></div>
<script src="ejs.min.js"></script>
<script>
  let people = ['geddy', 'neil', 'alex'],
      html = ejs.render('<%= people.join(", "); %>', {people: people});
  // With jQuery:
  $('#output').html(html);
  // Vanilla JS:
  document.getElementById('output').innerHTML = html;
</script>
```
## 注意事項
大多數 EJS 將按預期工作；但是，有幾點需要注意：

顯然，由於您無權訪問文件系統，`ejs.renderFile` 將無法工作。
出於同樣的原因，除非您使用包含回調，否則包含不起作用。這是一個例子：
```
let str = "Hello <%= include('file', {person: 'John'}); %>",
      fn = ejs.compile(str, {client: true});

fn(data, null, function(path, d){ // include callback
  // path -> 'file'
  // d -> {person: 'John'}
  // Put your code here
  // Return the contents of file as a string
}); // returns rendered string
```



參考資料

[https://ejs.co/#install](https://ejs.co/#install)