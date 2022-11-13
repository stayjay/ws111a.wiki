### 通過[SuperDeno](https://github.com/cmorten/superdeno)輕鬆實現 Deno 的 Oak Web 框架的 HTTP 斷言。

該模塊旨在為在 Deno 的 Oak Web 框架中測試 HTTP 提供高級抽象。[這是圍繞SuperDeno](https://github.com/cmorten/superdeno)的包裝器兼容性層， 以減少設置 Oak 集成 + 功能測試所需的一些樣板。

安裝
這是一個[Deno](https://deno.land/)模塊，可直接從此 repo 和通過[Deno Registry](https://deno.land/x)導入。

在導入之前，[請下載並安裝 Deno](https://deno.land/#installation)。

然後，您可以將 SuperOak 直接導入到您的項目中：

 從“https://deno.land/x/superoak/mod.ts”導入{ superoak } ； 

SuperOak 也可以在[nest.land](https://nest.land/package/superoak)上找到，它是區塊鏈上 Deno的包註冊表。

注意：本 README 中的所有示例都使用未版本化的導入 URL 形式。在生產中，您應該始終使用版本化的導入表單，例如https://deno.land/x/superoak@4.7.0/mod.ts.

例子

您可以傳遞一個 url 字符串（對於已經運行的 Oak 服務器）或 Oak Application對象superoak()- 當傳遞一個 Oak 時Application，SuperOak 將自動處理服務器的創建，綁定到一個空閒的臨時端口並在調用時關閉服務器到.end().

SuperOak 適用於任何 Deno 測試框架。這是 Deno 內置測試框架的示例。

 從“https://deno.land/x/oak@v10.4.0/mod.ts”導入{ 應用程序， 路由器 } ；從“https://deno.land/x/superoak@4.7.0
```
import { Application, Router } from "https://deno.land/x/oak@v10.4.0/mod.ts";
import { superoak } from "https://deno.land/x/superoak@4.7.0/mod.ts";

const router = new Router();
router.get("/", (ctx) => {
  ctx.response.body = "Hello Deno!";
});
router.post("/user", (ctx) => {
  ctx.response.body = "Post!";
});

const app = new Application();
app.use(router.routes());
app.use(router.allowedMethods());

// Send simple GET request
Deno.test("it should support the Oak framework", async () => {
  const request = await superoak(app);
  await request.get("/").expect("Hello Deno!");
});

// Custom requests can be built with the superagent API
// https://visionmedia.github.io/superagent/#post--put-requests.
Deno.test("it should allow post requests", async () => {
  const request = await superoak(app);
  await request.post("/user")
    .set("Content-Type", "application/json")
    .send('{"name":"superoak"}')
    .expect(200);
});
```
將以上內容保存到文件demo.test.ts並使用 deno test --allow-net demo.test.ts.





### 參考資料

[https://deno.land/x/superoak@4.7.0](https://deno.land/x/superoak@4.7.0)

