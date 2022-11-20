### Input Prompts

```
alert("Please acknowledge the message.");
console.log("The message has been acknowledged.");
const shouldProceed = confirm("Do you want to proceed?");
console.log("Should proceed?", shouldProceed);
const name = prompt("Please enter your name:");
console.log("Name:", name);
const age = prompt("Please enter your age:", "18");
console.log("Age:", age);
```

### 向 Linux PATH 變量添加路徑

在 Bash 中添加新路徑
[我們可以使用導出](https://linux.die.net/man/1/export)命令向PATH變量添加新路徑。

要添加一個新路徑，例如/some/new/path，我們在現有 PATH 變量（由$PATH表示）的開頭用我們的新路徑重新分配PATH變量：


```
export PATH=/some/new/path:$PATH
```

要附加新路徑，我們在末尾使用新路徑重新分配PATH：
```
export PATH=$PATH:/some/new/path
```

4. 在 Bash 中保持變化
當我們使用export命令並打開一個新的 shell 時，添加的路徑丟失了。

4.1. 在本地
為了為當前用戶保留我們的更改，我們將導出命令添加到~/.profile的末尾。如果~/.profile文件不存在，我們應該使用[touch](https://linux.die.net/man/1/touch)命令創建它：
```
touch ~/.profile
```

然後我們可以將導出命令添加到~/.profile。

此外，我們需要打開一個新的 shell，或獲取我們的~/.profile文件以反映更改。我們會執行：

```
. ~/.profile
```

或者如果我們使用 Bash，我們可以使用[source](https://linux.die.net/man/1/source)命令：
```
source ~/.profile
```
如果我們使用 Bash，我們也可以將導出命令附加到 ~/.bash_profile ，但我們的更改不會反映在其他 shell中，例如 Zsh。 

我們不應該將導出 命令添加到 ~/.bashrc因為只有[交互式 Bash](https://www.tldp.org/LDP/abs/html/intandnonint.html) shell 才能讀取此配置文件。如果我們打開非交互式 shell 或 Bash 以外的 shell，我們的PATH更改將不會反映出來。

4.2. 在全球範圍內
我們可以通過在 /etc/profile.d/中創建一個以.sh結尾的文件並將我們的 導出命令添加到該文件中來為類 Unix 系統上的所有用戶添加一個新路徑。

例如，我們可以創建一個新的腳本文件 /etc/profile.d/example.sh，並添加以下行以將/some/new/path附加到全局PATH：
```
export PATH=$PATH:/some/new/path
```

/etc/profile.d/中的所有腳本都將在新 shell 初始化時執行。因此，我們需要打開一個新的shell，讓我們的全局修改生效。

我們還可以將我們的新路徑直接添加到/etc/environment文件中的現有PATH中：
```
PATH=<existing_PATH>:/some/new/path
```

/ etc/environment文件不是腳本文件，它只包含簡單的變量賦值，而且不如腳本靈活。因此，不鼓勵在/etc/environment中更改PATH 。我們建議改為向/etc/profile.d添加一個新腳本 。

5. Zsh 中的$PATH
Zsh 越來越受歡迎，因為它提供了一組豐富的優秀功能。現在讓我們看看如何在 Zsh 中添加新路徑。

5.1. 在 Zsh 中添加新的路徑條目
到目前為止，我們已經了解了在 Bash 中添加新路徑的方法。首先，這些方法也適用於 Zsh。

如果我們的 shell 是 Zsh，我們可以以數組的方式向$PATH變量追加一個新路徑：
```
zsh% echo $PATH 
/usr/local/bin:/usr/bin:/bin

zsh% path+=/a/new/path

zsh% echo $PATH
/usr/local/bin:/usr/bin:/bin:/a/new/path
```

如上面的示例所示，我們使用path+=/a/new/path將新路徑附加到$PATH。請注意，我們使用了小寫的path+=…。

這是因為 路徑是一個數組。它還會影響其大寫合作夥伴等效的$PATH。Zsh 默認將這兩個綁定到[typeset builtin](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html)中。

同樣，我們也可以以數組的方式添加一個新路徑：
```
zsh% path=('/another/new/path' $path)

zsh% echo $PATH
/another/new/path:/usr/local/bin:/usr/bin:/bin:/a/new/path
```

但是，在將新條目添加到路徑數組後，我們不應該像在 Bash 中那樣忘記“ export $PATH, ” 。

5.2. 持續變化
為了兼容性，Zsh 首先獲取.profile，然後獲取zshenv和zshrc。也就是說，zshenv和zshrc中的設置可能會覆蓋 .profile中的配置。因此，對於 Zsh，最好將設置放在 Zsh 特定的配置文件中。

與bashrc文件類似，/etc/ zshrc或 ~/.zshrc 僅用於交互式 shell。所以它不是存儲$PATH的理想場所。

因此，如果我們希望所有 Zsh 用戶都擁有$PATH設置，有效地全局設置$PATH，我們可以將它放在/etc/zshenv中。值得一提的是，這個文件可能不存在，如果我們想全局設置一些東西，我們可以創建它



參考資料

[https://examples.deno.land/prompts](https://examples.deno.land/prompts)

[https://www.baeldung.com/linux/path-variable](https://www.baeldung.com/linux/path-variable)
