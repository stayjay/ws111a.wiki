### JavaScript Generator 的使用

```
/**
 * Generator Function 可以透過 '*' 來宣告
 * 執行 Generator 後會回傳 Iterator。
 **/

function* g() {
  // some code ...
  let valueInNext = yield '<someValueInNext>';
  console.log('valueInNext', valueInNext);
  // some code ...
  return 'ending'; // 會是最後一個 iterator 得到的 value
}

let iterator = g();

/**
 * 當我們的 Iterator 第一次使用 next() 時，
 * 函式會從頭執行到 function 中的第一個 yield。
 **/

console.log(iterator.next()); // {value: '<someValueInNext>', done: false}

/**
 * next('<value'>) 裡面代入參數時，會把回傳給 iterator 中的 yield
 **/
console.log(iterator.next('valuePassToYield')); // { value: 'ending', done: true }
```

### callback、Promise 和 async/await

 JavaScript 是一門有點 FP（Functional Progrmming）的語言，而 FP 把函式當成 first class（一等公民），所有的 function 都可以當成一種物件、當成一種參數來傳遞。像是你可以寫出這樣子的程式碼：
```
const onSuccess = (res) => {
    if (res.result === 0) {
        console.log('登入成功');
    } else {
        console.log('登入失敗');
    }
};

login('username', 'password', onSuccess);
}
```
但你可能會比較習慣 callback 的形式，直接把那個 function 放在參數裡面，不另行宣告：
```
login('username', 'password', (res) => {
    if (res.result === 0) {
        console.log('登入成功');
    } else {
        console.log('登入失敗');
    }
});
```
callback 是個很棒的寫法，可以很容易地看出哪個 function 執行完之後要做什麼事情。不過 callback 一多，縮排就會很醜：
```
login('username', 'password', (res) => {
    if (res.result === 0) {
        getPosts(res.uid, (posts) => {
            if (posts && posts.length) {
                console.log('你的文章有 ' + posts.length + ' 篇');
            } else {
                console.log('沒有文章');
            }
        });
    } else {
        console.log('登入失敗');
    }
});
```
然後再多幾個 callback 就會變成龜派氣功了。這就是俗稱的 Callback Hell。

[這裡（callbackhell.com）](http://callbackhell.com/) 有幾個做法教你如何避免 Callback Hell，像是宣告好函式然後拆開使用之類的。不過接下來要講的 Promise，才是 JS 試圖解決 Callback Hell 的方法。

### Promise

有了 Promise 以後，你就可以把剛剛那段 code 改寫成這樣：
```
loginAsync('username', 'password')
.then((res) => {
    if (res.result === 0) 
        return getPostAsync(res.uid);
    return console.log('登入錯誤');
})
.then((posts) => {
    if (posts && posts.length) {
        console.log('你的文章有 ' + posts.length + ' 篇');
    } else {
        console.log('沒有文章');
    }
});
```
可以像發動遊戲王卡的陷阱卡一樣一步一步串（chain）起來，只要用一個 Promise 把原先的動作包起來就好了。

而寫一個簡單的 Promise 可以這樣做：
```
const logAsync = (message, time) => {
    return new Promise((resolve, reject) => {
        if (message && time) {
            setTimeout(() => {
                console.log(message);
                resolve()
            }, time);
        } else {
            reject();
        }
    });
};
```
主要是回傳一個 Promise，Promise 裡面放著要執行的 function，然後成功的話呼叫 resolve 方法、失敗的話呼叫 reject 方法。這樣就可以把方法 chain 起來：
```
logAsync('這個訊息過一秒才會出現', 1000)
.then(() => {
  return logAsync('這個訊息再過 1.5 秒才會出現', 1500);
})
.then(() => {
  return logAsync('這個訊息再過 2 秒才會出現', 2000);
});
```

原本就存在的 function 可以以類似的方法用 Promise 包起來，這樣就能用 then 的方式連續呼叫多個方法了。

Promise 其實還有不少用法，之後有機會再開番外篇來介紹。這篇提 Promise 主要是為了後面的 async/await 鋪路，這才是 JS 非同步潮的地方。

### Async/await

```
async function 是不管怎樣都會回傳 Promise 的函式。例如：

const foo = async () => {
    return 1;
}

foo().then((res) => {
    console.log(res);
});
```
雖然我們的 foo 回傳的不是一個 Promise，但因為它是 async function 的關係，JS 會自動把它包成 Promise，所以可以使用 then，結果會得到 1。

而 await 則是可以等 Promise 執行完再執行下一行：
```
const demo = async () => {
    await logAsync('1 秒後會出現這句', 1000);
    await logAsync('再 1.5 秒後會出現這句', 1500);
    await logAsync('再 2 秒後會出現這句', 2000);
};

demo();
```

不過 await 必須在 async function 裡面才能使用。


而且 await 也能夠把 Promise 回傳的值接起來，通常我們在呼叫 API（例如執行 fetch、axios）的時候就很好用：
```
(async () => {
  const res = await fetch('API_URL');
  const data = await res.text();
  
  console.log(data);
})();
```
搭配 axios 更可以這樣使用：
```
((async () => {
    const { data } = await axios.get('API_URL');
    
    console.log(data);
})();
```

### Promise API

假設我們希望並行執行許多承諾並等待所有承諾就緒。

例如，並行下載多個 URL 並在完成後處理內容。

這就是Promise.all目的。

語法是：
```
let promise = Promise.all(iterable);
```
Promise.all接受一個可迭代對象（通常是一個 promise 數組）並返回一個新的 promise。

當所有列出的承諾都得到解決時，新的承諾就會解決，並且它們的結果數組成為它的結果。

例如，Promise.all下面的代碼在 3 秒後穩定下來，然後它的結果是一個數組[1, 2, 3]：
```
Promise.all([
  new Promise(resolve => setTimeout(() => resolve(1), 3000)), // 1
  new Promise(resolve => setTimeout(() => resolve(2), 2000)), // 2
  new Promise(resolve => setTimeout(() => resolve(3), 1000))  // 3
]).then(alert); // 1,2,3 when promises are ready: each promise contributes an array member
```
請注意，結果數組成員的順序與其源承諾中的順序相同。儘管第一個承諾需要最長的時間來解決，但它仍然是結果數組中的第一個。

一個常見的技巧是將一組工作數據映射到一組承諾中，然後將其包裝到Promise.all.

例如，如果我們有一個 URL 數組，我們可以像這樣獲取它們：
```
let urls = [
  'https://api.github.com/users/iliakan',
  'https://api.github.com/users/remy',
  'https://api.github.com/users/jeresig'
];

// map every url to the promise of the fetch
let requests = urls.map(url => fetch(url));

// Promise.all waits until all jobs are resolved
Promise.all(requests)
  .then(responses => responses.forEach(
    response => alert(`${response.url}: ${response.status}`)
  ));
```
一個更大的例子，通過他們的名字獲取一組 GitHub 用戶的用戶信息（我們可以通過他們的 id 獲取一組商品，邏輯是相同的）：
```
let names = ['iliakan', 'remy', 'jeresig'];

let requests = names.map(name => fetch(`https://api.github.com/users/${name}`));

Promise.all(requests)
  .then(responses => {
    // all responses are resolved successfully
    for(let response of responses) {
      alert(`${response.url}: ${response.status}`); // shows 200 for every url
    }

    return responses;
  })
  // map array of responses into an array of response.json() to read their content
  .then(responses => Promise.all(responses.map(r => r.json())))
  // all JSON answers are parsed: "users" is the array of them
  .then(users => users.forEach(user => alert(user.name)));
```
如果任何承諾被拒絕，則返回的承諾會Promise.all立即拒絕並顯示該錯誤。

例如：
```
Promise.all([
  new Promise((resolve, reject) => setTimeout(() => resolve(1), 1000)),
  new Promise((resolve, reject) => setTimeout(() => reject(new Error("Whoops!")), 2000)),
  new Promise((resolve, reject) => setTimeout(() => resolve(3), 3000))
]).catch(alert); // Error: Whoops!
```
這裡第二個承諾在兩秒鐘內被拒絕。這導致立即拒絕Promise.all，因此.catch執行：拒絕錯誤成為整個Promise.all.


### 參考資料

[https://pjchender.dev/javascript/js-generator/](https://pjchender.dev/javascript/js-generator/)

[https://noob.tw/js-async/](https://noob.tw/js-async/)

[https://javascript.info/promise-api](https://javascript.info/promise-api)
