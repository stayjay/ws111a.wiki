# Deno 安裝

## Windows 安裝

在 windows 中，請先用《系統管理員身分》進行下列指令。
(用 vscode 也請按滑鼠右鍵啟動 vscode 之後才做這件事)

```
PS D:\ccc> choco install deno
Chocolatey v0.10.11
Installing the following packages:
deno
By installing you accept licenses for the packages.
Progress: Downloading deno 1.0.0... 100%

deno v1.0.0 [Approved]
deno package files install completed. Performing other installation steps.
The package deno wants to run 'chocolateyinstall.ps1'.
Note: If you don't run this script, the installation will fail.
Note: To confirm automatically next time, use '-y' or consider:
choco feature enable -n allowGlobalConfirmation
Do you want to run the script?([Y]es/[N]o/[P]rint): y

Downloading deno 64 bit
  from 'https://github.com/denoland/deno/releases/download/v1.0.0/deno-x86_64-pc-windows-msvc.zip'
Progress: 100% - Completed download of C:\Users\user\AppData\Local\Temp\chocolatey\deno\1.0.0\deno-x86_64-pc-windows-msvc.zip (14.22 MB).
Download of deno-x86_64-pc-windows-msvc.zip (14.22 MB) completed.
Hashes match.
Extracting C:\Users\user\AppData\Local\Temp\chocolatey\deno\1.0.0\deno-x86_64-pc-windows-msvc.zip to C:\ProgramData\chocolatey\lib\deno...
C:\ProgramData\chocolatey\lib\deno
Run 'deno --help' to get started
 ShimGen has successfully created a shim for deno.exe
 The install of deno was successful.
  Software installed to 'C:\ProgramData\chocolatey\lib\deno'

Chocolatey installed 1/1 packages.
 See the log for details (C:\ProgramData\chocolatey\logs\chocolatey.log).

Enjoy using Chocolatey? Explore more amazing features to take your
experience to the next level at
 https://chocolatey.org/compare
```

## 更新版本

```
$ deno upgrade
Checking for latest version
Version has been found
Deno is upgrading to version 1.2.0
downloading https://github.com/denoland/deno/releases/download/v1.2.0/deno-x86_64-pc-windows-msvc.zip
downloading https://github-production-release-asset-2e65be.s3.amazonaws.com/133442384/53992600-c52c-11ea-8396-03c783bc0114?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20200716%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20200716T104513Z&X-Amz-Expires=300&X-Amz-Signature=355f5518e47c7f05e6ddcdf37be02bb5edd4561c3508eac28d6b7bae1abb0786&X-Amz-SignedHeaders=host&actor_id=0&repo_id=133442384&response-content-disposition=attachment%3B%20filename%3Ddeno-x86_64-pc-windows-msvc.zip&response-content-type=application%2Foctet-stream
Upgrade done successfully
```

## 簡單的 HTTP Web 服務器

### 概念

使用 Deno 的集成 HTTP 服務器來運行您自己的 Web 服務器。

### 概述

只需幾行代碼，您就可以運行自己的 HTTP Web 服務器，並控制響應狀態、請求標頭等。

示例網絡服務器
在這個例子中，客戶端的用戶代理返回給客戶端：

網絡服務器.ts：

```
// 開始監聽 localhost 的 8080 端口。
常量服務器=  Deno 。聽（{端口： 8080  } ）；
控制台。log ( ` HTTP webserver running。訪問它：http://localhost:8080/ ` ) ; 

// 與服務器的連接將作為異步迭代產生。
for  await  ( const conn of server )  { 
  // 為了不阻塞，我們需要單獨處理每個連接
  // 不等待函數
  serveHttp (連接) ; 
} 

async  function  serveHttp ( conn :  Deno . Conn )  { 
  // 這會將網絡連接“升級”為 HTTP 連接。
  常量httpConn =  Deno 。serveHttp (連接) ; 
  // 通過 HTTP 連接發送的每個請求都將作為
  來自 HTTP 連接的異步迭代器產生。
  for  await  ( httpConn的const requestEvent ) { 
    // 原生 HTTP 服務器使用 Web 標準的 `Request` 和 `Response` 
    // 對象。
    const body =  `您的用戶代理是：\n\n ${ 
      requestEvent 。請求。標頭。得到（“用戶代理” ） ？？ “未知” 
    } ` ; 
    // requestEvent 的 `.respondWith()` 方法是我們將響應發送
    回客戶端的方式。
    請求事件。響應（
      新 響應（正文， {
        狀態： 200 ，
      } ) , 
    ) ; 
  } 
}
```
然後運行它：
```
deno 運行 --allow-net webserver.ts
```
然後http://localhost:8080/在瀏覽器中導航到。









參考資料

[https://deno.land/manual@v1.25.4/examples/http_server](https://deno.land/manual@v1.25.4/examples/http_server)

