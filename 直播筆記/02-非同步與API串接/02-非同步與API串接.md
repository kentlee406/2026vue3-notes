[🏠 回到首頁](../../README.md)

# 02-非同步與 API 串接

> 本堂重點：從 **Callback** 一路學到 **Promise、async / await**，用 **Axios** 串接六角 API，認識 **Token 與身分驗證**，最後在 Vue 3 中用 `v-on`、`v-model`、`v-for` 把 API 資料**渲染到畫面**。

## 2.1 非同步處理：從 Callback 到 async / await

### 1. JavaScript 是一個同步語言

JavaScript 預設會依照程式碼的順序，**一步一步執行**。前面的工作做完，才會接著做下一件，這就是「同步」。

```js
console.log("開始計算");

const price = 50;
const quantity = 2;
const total = price * quantity;

console.log(`總金額是 ${total} 元`);
```

```
開始計算
總金額是 100 元
```

包進函式也一樣是同步執行：

```js
function calculateTotal() {
  const price = 50;
  const quantity = 2;

  return price * quantity;
}

function orderDrink() {
  console.log("開始點餐");

  const total = calculateTotal();

  console.log(`總金額是 ${total} 元`);
}

orderDrink();
```

```
開始點餐
總金額是 100 元
```

> 💡 **Call Stack（呼叫堆疊）**：函式被呼叫時會「放進」堆疊、執行完就「拿出來」，遵守 **LIFO（後進先出）**。`orderDrink()` 呼叫 `calculateTotal()` 時，`calculateTotal()` 疊在上面，必須先做完並回傳，`orderDrink()` 才能繼續往下。

### 2. 認識 Callback Function

呼叫函式時，可以傳入數字、字串或物件；而**函式本身也是一種物件，所以也能當作參數傳入**。

```js
function sayHello() {
  console.log("你好，小明");
}

function greet(callback) {
  callback();
}

greet(sayHello); // 你好，小明
```

像這樣**被當作參數傳入、交給另一個函式去呼叫**的函式，就叫做 **Callback Function（回呼函式）**。

**Callback 不一定是非同步**，要看接收它的函式怎麼安排呼叫：

| 類型            | 呼叫方式                                   | 執行順序                                    |
| --------------- | ------------------------------------------ | ------------------------------------------- |
| 同步 Callback   | 函式內直接呼叫 `callback()`                | callback 執行完，才繼續往下                 |
| 非同步 Callback | 交給 `setTimeout()` 等機制，**稍後**才呼叫 | 先繼續往下執行，時間到了再回頭執行 callback |

```js
// 同步：greet 直接呼叫 callback，等它做完才往下
function fn3(msg, callbackFn) {
  callbackFn();
  console.log("msg", msg);
}

fn3("Antonio", () => {
  console.log("哈囉");
});

console.log("繼續往下執行");
// 哈囉 → msg Antonio → 繼續往下執行
```

```js
// 非同步：改成 setTimeout 安排 callback
function fn3(msg, callbackFn) {
  setTimeout(callbackFn, 0);
  console.log("msg", msg);
}

fn3("Antonio", () => {
  console.log("哈囉");
});

console.log("繼續往下執行");
// msg Antonio → 繼續往下執行 → 哈囉
```

**`setTimeout()` 是什麼？**

`setTimeout()` 是**瀏覽器提供的 Web API**（不是 JavaScript 語言本身），可以設定一段等待時間，時間到了再**安排**執行指定的函式（callback）。等待期間，後面的程式碼可以繼續執行。

```js
console.log("開始點餐");

setTimeout(() => {
  console.log("飲料做好了");
}, 2000); // 2000 毫秒 = 2 秒

console.log("先去找座位");
// 開始點餐 → 先去找座位 → （2 秒後）飲料做好了
```

> 💡 比喻：點珍珠奶茶後不用站在櫃檯等，先去找座位，飲料好了店員再叫你。**外部決定「要做什麼」（callback），接收的函式決定「什麼時候呼叫」。**
>
> ⚠️ 即使 `setTimeout(fn, 0)`，callback 也一定會等**目前同步程式碼全部執行完**才輪到它。

### 3. 非同步操作，如何按照順序執行？

兩個 `setTimeout()` 分開寫，程式**不會**停下來等第一個結束：

```js
setTimeout(() => {
  console.log("第一個操作完成");
}, 2000);

setTimeout(() => {
  console.log("第二個操作完成");
}, 1000);

// 1 秒後：第二個操作完成
// 2 秒後：第一個操作完成
```

> ⚠️ **非同步操作寫在前面，不代表就會先完成。**

若希望第一個完成後才開始第二個，可以把第二個放進第一個的 callback：

```js
setTimeout(() => {
  console.log("第一個操作完成");

  setTimeout(() => {
    console.log("第二個操作完成");
  }, 1000);
}, 2000);
```

透過 callback，能在前一個操作完成後再啟動下一個。但步驟越來越多，callback 一層套一層，縮排像一座橫躺的金字塔，就會難以閱讀與維護，這種情況稱為 **Callback Hell（回呼地獄）／Pyramid of Doom**。

```js
setTimeout(() => {
  console.log("第一步完成");
  setTimeout(() => {
    console.log("第二步完成");
    setTimeout(() => {
      console.log("第三步完成"); // 每加一步，就又往內一層
    }, 1000);
  }, 1000);
}, 1000);
```

### 4. 使用 Promise 改善 Callback Hell

**Promise** 代表一個「**未來才會有結果**」的操作，用 `.then()` 把步驟**往下串接**（不再層層巢狀），用 `.catch()` **統一處理錯誤**。

**Promise 的三種狀態**

| 狀態        | 意義                 | 怎麼進入            |
| ----------- | -------------------- | ------------------- |
| `pending`   | 等待中，結果尚未確定 | 剛建立時            |
| `fulfilled` | 成功，取得成功的值   | 呼叫 `resolve(值)`  |
| `rejected`  | 失敗，取得失敗的原因 | 呼叫 `reject(原因)` |

> 💡 狀態一旦確定（成功或失敗，只能擇一），**就不會再改變**，不能從成功變失敗，也不能從失敗變成功。

建立一個 `wait()` 函式，接收「等待時間」與「是否成功」兩個參數：

```js
function wait(ms, isSuccess) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (isSuccess) {
        resolve("等待完成");
      } else {
        reject(new Error("操作失敗"));
      }
    }, ms);
  });
}
```

- 呼叫 `wait()` 會回傳一個 Promise，代表這次操作未來的結果。
- `resolve()` 表示成功，結果交給 `.then()`。
- `reject()` 表示失敗，錯誤交給 `.catch()`。

用 `.then()` 串接三個步驟：

```js
wait(1000, true)
  .then(() => {
    console.log("第一步完成");
    return wait(1000, true);
  })
  .then(() => {
    console.log("第二步完成");
    return wait(1000, true);
  })
  .then(() => {
    console.log("第三步完成");
  })
  .catch((error) => {
    console.log("發生錯誤：", error.message);
  });
```

大約每隔一秒依序印出「第一步完成 → 第二步完成 → 第三步完成」。

> ⚠️ **`return wait(1000, true)` 很重要。** 它把新的 Promise 回傳給這條流程，讓下一個 `.then()` 等這次操作成功後才執行；少了 `return`，下一步不會等待。

**模擬失敗**：把第二次 `wait()` 的參數改成 `false`：

```js
wait(1000, true)
  .then(() => {
    console.log("第一步完成");
    return wait(1000, false); // 模擬第二步失敗
  })
  .then(() => {
    console.log("第二步完成");
    return wait(1000, true);
  })
  .then(() => {
    console.log("第三步完成");
  })
  .catch((error) => {
    console.log("發生錯誤：", error.message);
  });
```

```
第一步完成
發生錯誤： 操作失敗
```

呼叫 `reject()` 後，後面的 `.then()` 成功 callback 會**被跳過**，交由 `.catch()` 處理，所以不會印出「第二步完成」和「第三步完成」。

> 💡 使用 Promise 後，每增加一個步驟，只需往下再接一個 `.then()`。我們仍然使用 callback，但可以**串接在同一層**，順序與錯誤處理都更容易閱讀。

### 5. Axios 初體驗：用 Promise 向伺服器取得資料

**Axios** 是以 **Promise** 為基礎的 HTTP 請求工具，可向伺服器取得或傳送資料，用 `.then()` 處理回應、`.catch()` 處理錯誤。

練習用的 **Fake API**（提供測試資料）：JSONPlaceholder。

**Step 1：載入 Axios CDN**

```html
<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
```

**Step 2：使用 Axios 取得資料**

```html
<script>
  axios
    .get("https://jsonplaceholder.typicode.com/posts/1")
    .then((res) => {
      console.log("res", res.data);
    })
    .catch((error) => {
      console.log("發生錯誤：", error.message);
    });
</script>
```

- `res.data` 是**伺服器回傳的資料**（`res` 本身是 Axios 包裝過的回應物件，還含有狀態碼、標頭等資訊）。
- 發出請求後，網頁仍可繼續操作，不會卡住。

> 💡 想知道 Axios 還提供哪些方法，可以在瀏覽器 Console 輸入 `axios`，展開物件查看（如 `get`、`post`、`put`、`delete`、`defaults` 等）。

### 6. async / await：Promise 語法糖與 try...catch

`async / await` 是 **Promise 的語法糖**，底層一樣是 Promise，但可以**由上而下**撰寫，讀起來更接近同步程式碼；搭配 `try...catch`，成功與失敗的流程也能寫在同一個結構裡。

| 語法          | 說明                                                         |
| ------------- | ------------------------------------------------------------ |
| `async`       | 寫在函式前面，這個函式會**回傳 Promise**                     |
| `await`       | 等待 Promise 完成，並取得 `resolve()` 的結果                 |
| `try...catch` | `try` 放可能失敗的程式，Promise 被 `reject()` 時跳到 `catch` |

把前面的 `wait()` 流程改寫（第二步一樣模擬失敗）：

```js
async function runSteps() {
  try {
    await wait(1000, true);
    console.log("第一步完成");

    await wait(1000, false); // 模擬第二步失敗
    console.log("第二步完成");

    await wait(1000, true);
    console.log("第三步完成");
  } catch (error) {
    console.log("發生錯誤：", error.message);
  }
}

runSteps();
```

```
第一步完成
發生錯誤： 操作失敗
```

第二次 `wait()` 被 `reject()` 後，`try` 裡後面的程式都不會執行，直接跳到 `catch`，結果與 `.then()` 版本相同。

改寫 Axios 範例：

```js
async function getPost() {
  try {
    const res = await axios.get("https://jsonplaceholder.typicode.com/posts/1");
    console.log("res", res.data);
  } catch (error) {
    console.log("發生錯誤：", error.message);
  }
}

getPost();
```

**`await` 只會暫停「所在的 async 函式」，外面的程式會繼續執行：**

```js
async function getPost() {
  console.log("開始取得資料");

  const res = await axios.get("https://jsonplaceholder.typicode.com/posts/1");
  console.log("取得資料", res.data.title);
}

getPost();
console.log("先處理其他事");
```

```
開始取得資料
先處理其他事
取得資料 sunt aut facere ...（資料回來後才印出）
```

**常見錯誤：忘了寫 `await`**，拿到的會是 Promise，不是回傳資料：

```js
async function getPost() {
  const res = axios.get("https://jsonplaceholder.typicode.com/posts/1"); // 少了 await
  console.log("res", res); // Promise
}

getPost();
```

**三種寫法比較**

| 寫法          | 結構                 | 錯誤處理        | 可讀性                   |
| ------------- | -------------------- | --------------- | ------------------------ |
| Callback      | 層層巢狀             | 每層各自處理    | 步驟多會變 Callback Hell |
| Promise       | `.then()` 往下串接   | `.catch()` 統一 | 平坦，但仍有 callback    |
| async / await | 由上而下，像同步程式 | `try...catch`   | 最直覺                   |

> 💡 這與第一堂 1.3 提到的 `forEach` 不會等待 `async` callback 是同一個概念：`await` 只能暫停「自己所在的那個 async 函式」。

> 另請參閱練習：[同步與非同步執行順序練習](同步與非同步執行順序練習.md)

## 2.2 使用六角 API，認識 Token 與身分驗證

### 1. 相關資源

| 資源                  | 用途                                                          |
| --------------------- | ------------------------------------------------------------- |
| 課程練習 API 申請網站 | 註冊帳號、取得個人專屬的 **API Path**（還沒申請的同學先完成） |
| 後端 API Swagger 文件 | 查看每支 API 的網址、Method、參數與回應格式                   |

```js
const baseUrl = "https://vue3-course-api.hexschool.io";
const version = "v2";
const apiPath = "你的 API Path";
```

> 💡 前端透過 **API** 與後端溝通：前端發出 HTTP 請求 → 後端 API 驗證身分、處理邏輯 → 資料庫查詢／寫入 → 逐層回傳結果。

**常見的 HTTP Method**

| Method   | 用途               | 商品範例         |
| -------- | ------------------ | ---------------- |
| `GET`    | 取得資料           | 查看商品列表     |
| `POST`   | 提交資料／建立資源 | 新增商品、登入   |
| `PUT`    | 完整更新資源       | 更新整份商品資料 |
| `PATCH`  | 局部更新資源       | 只修改商品價格   |
| `DELETE` | 刪除資源           | 刪除商品         |

> 實際用途與是否需要 Token，請以 **API 文件**為準。

**為什麼有些 API 需要驗證？**

部分 API 在提供資料或執行操作前，需要先確認使用者的**身分與權限**，才決定是否允許存取。

| 區域         | 例子                 | 是否通常需要 Token    |
| ------------ | -------------------- | --------------------- |
| 前台（瀏覽） | 瀏覽商品列表         | 通常不需要（公開）    |
| 後台（管理） | 新增、修改、刪除商品 | 需要 Token 與管理權限 |

> 💡 能看商品，不代表能修改商品。前台的個人訂單也需要驗證；是否驗證取決於**功能**。

### 2. Step 1：登入並認識 Token 的用途

登入 API：`POST /v2/admin/signin`，送出帳號密碼：

```js
const res = await axios.post(`${baseUrl}/${version}/admin/signin`, {
  username: "你的 Email",
  password: "你的密碼",
});
```

登入成功後 API 回傳的欄位：

| 欄位      | 意義                             |
| --------- | -------------------------------- |
| `success` | 登入是否成功（`true` / `false`） |
| `message` | 登入結果的說明                   |
| `uid`     | 使用者編號，識別使用者           |
| `token`   | **憑證**，存取受保護功能時使用   |
| `expired` | 憑證的有效期限（時間戳記）       |

> 💡 **Token 就像登入後領到的員工證**。需要驗證的功能，後端會先檢查證件是否有效、是否有權限，再決定是否允許操作。
>
> 流程：① 登入取得 Token → ② 請求時攜帶 Token → ③ 後端檢查後才允許操作（未通過則拒絕）。

### 3. Step 2：使用 Cookie 儲存 Token

如果只把 Token 放在 JavaScript 變數，**重新整理頁面就會消失**。因此把 Token 存進 **Cookie**，並設定**有效期限**，重新整理後仍能讀取，用來發送需要驗證的請求。

```js
const { token, expired } = res.data;

// 存入 Cookie：名稱=值; expires=到期時間; path=/
document.cookie = `hexToken=${token}; expires=${new Date(expired).toUTCString()}; path=/`;
```

讀取 Cookie 中的 Token：

```js
const savedToken = document.cookie
  .split("; ")
  .find((item) => item.startsWith("hexToken="))
  ?.slice("hexToken=".length);
```

| 程式碼                      | 說明                                                             |
| --------------------------- | ---------------------------------------------------------------- |
| `document.cookie = '...'`   | 寫入一筆 Cookie（不會覆蓋整個 Cookie，而是新增／更新該名稱）     |
| `expires=`                  | 到期時間，需為 UTC 字串，所以用 `toUTCString()`                  |
| `path=/`                    | 整個網站都能讀取這個 Cookie                                      |
| `.split('; ')`              | 把 `a=1; b=2` 切成陣列                                           |
| `.find(...startsWith(...))` | 找出名稱為 `hexToken=` 的那一筆                                  |
| `?.slice(...)`              | 取出等號後面的值；找不到時回傳 `undefined`，不會報錯（可選串連） |

> 💡 可用瀏覽器 DevTools →「Application」→「Cookies」查看儲存的 Cookie 完整資訊（名稱、值、到期時間）。
>
> ⚠️ Cookie 保存在瀏覽器中，**不會因重新整理就消失**；但過了有效期限就會失效。

### 4. Step 3：呼叫需要管理者權限的 API

取得全部商品：`GET /v2/api/{apiPath}/admin/products/all`。

要讓請求**帶上 Token**，設定 Axios 預設 Header：

```js
axios.defaults.headers.common["Authorization"] = token;
```

```js
const getProducts = async () => {
  try {
    const res = await axios.get(
      `${baseUrl}/${version}/api/${apiPath}/admin/products/all`,
    );
    console.log("商品回應", res.data);
  } catch (error) {
    console.log("取得商品錯誤", error.response?.data ?? error.message);
  }
};
```

| 重點                       | 說明                                                                |
| -------------------------- | ------------------------------------------------------------------- |
| Token 放在 **Header**      | 欄位名稱 `Authorization`，值為 `token`                              |
| **不是**自動送出 Cookie    | Cookie 只是用來「保存」Token，請求要自己把 Token 放進 Header        |
| 不在 Header 夾帶帳密       | 只送 Token，不送使用者名稱與密碼                                    |
| 本課 API **不加 `Bearer`** | 直接放 token，不用 `Bearer ` 前綴                                   |
| 有 Token 仍要經後端驗證    | 後端會檢查 Token 是否有效、是否具管理者權限；未通過會拒絕並回傳錯誤 |

> 💡 設定在 `axios.defaults.headers.common` 後，**之後的每次請求都會自動帶上**，不用每次重複設定。
>
> 💡 `error.response?.data ?? error.message`：`error.response` 存在（伺服器有回應）就取其 `data`；沒有（如網路斷線）就取 `error.message`。`?.` 避免 `response` 為 `undefined` 時報錯，`??` 在左邊是 `null` / `undefined` 時取右邊。
>
> 前端負責**帶上** Token；後端負責**驗證**，決定是否提供資料。

### 5. Step 4：呼叫 check API，確認 Token 是否仍然有效

**Cookie 裡有 Token，不代表它仍然有效**（可能已過期，或已被登出）。可以先讀取 Token，再透過 **check API**（Swagger 中的 `POST /v2/api/user/check`）交給後端驗證，像是出示員工證確認「這張證件還能不能用」。

```js
const checkLogin = async () => {
  try {
    const res = await axios.post(`${baseUrl}/${version}/api/user/check`);
    console.log("驗證結果", res.data);
  } catch (error) {
    console.log("驗證失敗，請重新登入", error.response?.data ?? error.message);
  }
};
```

| 步驟                   | 說明                                       |
| ---------------------- | ------------------------------------------ |
| ① 從 Cookie 取出 Token | 先確認有沒有保存                           |
| ② 交給 check API 驗證  | 請求需帶 `Authorization` Header            |
| ③ 查看驗證結果         | 有效 → 可繼續使用；無效或過期 → 請重新登入 |

> ⚠️ Cookie「有保存」≠ Token「仍有效」。另外，**連線失敗時不能直接判定 Token 過期**，要區分是網路問題還是驗證失敗。

## 2.3 從 API 到畫面：用 Vue 渲染商品資料

前面成功取得商品資料，但目前只能在 Console 看到。現在用 Vue 把商品列表**顯示在網頁上**——只要更新資料，Vue 就幫我們更新畫面。

流程：**① 點擊按鈕（`v-on`）→ ② Axios 向 API 取得商品資料 → ③ 存進響應式資料 `ref`（`products`）→ ④ Vue 自動更新畫面**。

登入表單和取得商品都寫在 `App.vue`，本節會用到四個指令：

| 指令      | 用途                                 |
| --------- | ------------------------------------ |
| `v-on`    | 綁定事件，按下按鈕時取得商品         |
| `v-bind`  | 綁定 HTML 屬性，顯示每個商品的圖片   |
| `v-for`   | 依照資料渲染商品列表                 |
| `v-model` | 綁定輸入框與資料，取得登入的帳號密碼 |

### 1. 用 Vue 建立應用程式：`setup()` 與 `ref`

先用 Vite 建立 Vue 專案，安裝 Axios，啟動開發伺服器：

```bash
npm create vite@latest vue-products -- --template vue
cd vue-products
npm install
npm install axios
npm run dev
```

Vite 預設專案的幾個重要部分：

| 檔案／元素             | 說明                                                            |
| ---------------------- | --------------------------------------------------------------- |
| `index.html`           | 網頁入口，透過 `<script type="module" src="/src/main.js">` 載入 |
| `main.js`              | Vue 應用程式的**進入點**，建立應用程式並掛載到 `#app`           |
| `<div id="app"></div>` | Vue **掛載的位置**，畫面會渲染在這個元素裡                      |
| `App.vue`              | **根元件**，接下來從這裡開始撰寫畫面                            |

**CDN 範例 vs. Vite 專案**

| 比較       | CDN 範例（`index.html`）   | Vite 專案（`App.vue`）                    |
| ---------- | -------------------------- | ----------------------------------------- |
| 寫法       | `setup()` 函式             | `<script setup>`                          |
| 提供給模板 | 要 `return { count, add }` | **不用 `return`**，頂層變數與函式可直接用 |
| 共通點     | 都使用 **Composition API** | 寫法不同，功能一樣                        |

```vue
<script setup>
import { ref } from "vue";

const count = ref(0);
const add = () => count.value++; // 不需要手動 return
</script>

<template>
  <button @click="add">{{ count }}</button>
</template>
```

- `<script setup>`：放資料和函式，這裡宣告的內容不用 `return`，`<template>` 就能直接使用。
- `ref()`：建立**會連動畫面的資料**，資料改變時，畫面跟著更新。

> ⚠️ `ref` 在 JavaScript 中要透過 **`.value`** 讀取或修改；在模板中可直接使用，例如 `{{ statusText }}`。

### 2. 用 `v-on` 觸發函式，取得商品資料

把登入表單搬到 `App.vue`，改用 Vue 的寫法，並新增「取得全部商品」按鈕。（原生寫法中的 `getProductsBtn` 與 `addEventListener` 不需要搬過來，改用 Vue 的事件綁定即可。）

```vue
<template>
  <form @submit="login">
    <div>
      <label for="email">帳號</label>
      <input
        id="email"
        v-model="user.username"
        type="email"
        placeholder="請輸入 Email"
        autocomplete="username"
        required
      />
    </div>
    <div>
      <label for="password">密碼</label>
      <input
        id="password"
        v-model="user.password"
        type="password"
        placeholder="請輸入密碼"
        autocomplete="current-password"
        required
      />
    </div>
    <button type="submit">登入</button>
  </form>

  <button type="button" @click="getProducts">取得全部商品</button>
</template>
```

| 語法      | 說明                                                                                                                                     |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `@click`  | `v-on:click` 的縮寫，按下按鈕時呼叫 `getProducts`                                                                                        |
| `@submit` | `v-on:submit` 的縮寫，送出表單時呼叫 `login`，並把**事件物件**傳入函式；函式中用 `event.preventDefault()` 避免表單提交後**重新整理頁面** |
| `v-model` | **雙向綁定**：輸入框內容與 `user` 中對應的資料保持同步                                                                                   |

對應的 `<script setup>`：

```vue
<script setup>
import { ref } from "vue";
import axios from "axios";

const baseUrl = "https://vue3-course-api.hexschool.io";
const version = "v2";
const apiPath = "你的 API Path";

const user = ref({ username: "", password: "" });

// 重新整理後，從 Cookie 讀取 Token 並設定預設 Header
const savedToken = document.cookie
  .split("; ")
  .find((item) => item.startsWith("hexToken="))
  ?.slice("hexToken=".length);

if (savedToken) {
  axios.defaults.headers.common["Authorization"] = savedToken;
}

const login = async (event) => {
  event.preventDefault(); // 避免表單送出後重新整理頁面

  try {
    const res = await axios.post(
      `${baseUrl}/${version}/admin/signin`,
      user.value,
    );

    if (res.data.success) {
      const { token, expired } = res.data;

      document.cookie = `hexToken=${token}; expires=${new Date(expired).toUTCString()}; path=/`;
      axios.defaults.headers.common["Authorization"] = token;
    }
  } catch (error) {
    console.log("登入錯誤", error.response?.data ?? error.message);
  }
};

const getProducts = async () => {
  try {
    const res = await axios.get(
      `${baseUrl}/${version}/api/${apiPath}/admin/products/all`,
    );
    console.log("商品回應", res.data);
  } catch (error) {
    console.log("取得商品錯誤", error.response?.data ?? error.message);
  }
};
</script>
```

> 💡 `user.value` 是 `{ username, password }`，剛好就是登入 API 需要的請求內容，所以可以直接當第二個參數傳給 `axios.post`。

### 3. 用 `v-for` 把商品渲染到畫面

這支 API 回傳的 `products` 是**物件**，每個屬性名稱都是商品 ID：

```json
{
  "-L9tH8jxVb2Ka_DYPwng": {
    "id": "-L9tH8jxVb2Ka_DYPwng",
    "title": "商品名稱",
    "price": 600
  }
}
```

`v-for` 要渲染的是**陣列**，所以用 `Object.values()` 取出每個商品、轉成陣列存進 `products`（第一堂已學過 `Object.keys / values / entries`）：

```js
const products = ref([]);
const statusText = ref("");

const getProducts = async () => {
  statusText.value = "取得商品中…";

  try {
    const res = await axios.get(
      `${baseUrl}/${version}/api/${apiPath}/admin/products/all`,
    );
    products.value = Object.values(res.data.products);
    statusText.value = `共 ${products.value.length} 項商品`;
  } catch (error) {
    console.log("取得商品錯誤", error.response?.data ?? error.message);
    statusText.value = "取得商品失敗，請確認 Token、API Path 或網路連線。";
  }
};
```

```vue
<template>
  <!-- 登入表單維持不變 -->
  <button type="button" @click="getProducts">取得全部商品</button>
  <p>{{ statusText }}</p>

  <ul>
    <li v-for="product in products" :key="product.id">
      <img :src="product.imageUrl" :alt="product.title" width="80" />
      {{ product.title }}：{{ product.price }} 元
    </li>
  </ul>
</template>
```

- `v-for`：依照 `products` 產生列表，每筆商品對應一個 `<li>`，`product` 代表目前這筆商品。
- `v-bind`（縮寫 `:`）：讓 HTML 屬性綁定資料，例如 `:src` 綁圖片網址、`:alt` 綁替代文字；`:key` 用商品 ID 協助 Vue 區分每一筆。

登入後按下按鈕，商品就會顯示在畫面上。整個過程**只修改 `products` 的資料，沒有自己操作 DOM**。

## 2.4 第二堂課主線任務與預習

- **主線任務**：RESTful API 串接（請至六角學院課程頁面查看說明並完成）。
- **下堂課預習**：完成「**指令**」的練習本，並觀看指令章節影片。

---

## 本章重點

1. JavaScript 預設**同步**執行；函式也能當**參數傳入**（Callback），Callback **不一定是非同步**，要看接收它的函式怎麼呼叫。
2. `setTimeout()` 是瀏覽器的 Web API，callback 會等**同步程式碼跑完**才執行；非同步操作寫在前面，**不代表先完成**。
3. 步驟一多，Callback 層層巢狀就是 **Callback Hell**；**Promise** 用 `.then()` 串接（記得 `return`）、`.catch()` 統一處理，狀態為 `pending → fulfilled / rejected`，**確定後不再改變**。
4. **Axios** 以 Promise 為基礎；`res.data` 是伺服器回傳的資料。
5. **async / await** 是 Promise 語法糖：`async` 函式回傳 Promise、`await` 等待結果並**只暫停所在函式**、`try...catch` 處理錯誤；**忘了 `await` 只會拿到 Promise**。
6. **Token 像員工證**：登入（`POST /admin/signin`）取得 `token` 與 `expired` → 存入 **Cookie**（重新整理不消失）→ 請求時放進 **`Authorization` Header**（本課不加 `Bearer`）→ 後端驗證後才給資料。
7. Cookie 裡有 Token **不代表仍有效**，可用 **check API** 驗證。
8. Vite 專案用 **`<script setup>`**（頂層變數不用 `return`）；`ref` 在 JS 中用 `.value`、模板中直接用。
9. 渲染 API 資料：`@click` / `@submit`（`v-on`）觸發函式、`v-model` 雙向綁定輸入框、`Object.values()` 把物件轉陣列、`v-for` + `:key` 渲染列表、`:src` / `:alt`（`v-bind`）綁定屬性。

---

## 📝 練習題

> 範圍：2.1 非同步處理、2.2 六角 API 與 Token、2.3 從 API 到畫面
> 建議做法：先自己作答，再展開「答案與詳解」對照。

---

### 一、選擇題（共 15 題）

#### Q1. 下列程式的輸出順序為何？

```js
console.log("A");

setTimeout(() => {
  console.log("B");
}, 0);

console.log("C");
```

- (A) `A` → `B` → `C`
- (B) `A` → `C` → `B`
- (C) `B` → `A` → `C`
- (D) `C` → `A` → `B`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

即使等待時間是 `0`，`setTimeout` 的 callback 也只是「被安排」，必須等**目前同步程式碼全部執行完**才會輪到它，所以 `C` 會先印出。

</details>

#### Q2. 下列程式的輸出順序為何？

```js
function greet(callback) {
  callback();
  console.log("greet 結束");
}

greet(() => {
  console.log("callback");
});

console.log("外部");
```

- (A) `callback` → `greet 結束` → `外部`
- (B) `greet 結束` → `callback` → `外部`
- (C) `greet 結束` → `外部` → `callback`
- (D) `外部` → `callback` → `greet 結束`

<details>
<summary>答案與詳解</summary>

**答案：(A)**

`greet()` 直接呼叫 `callback()`，沒有交給 `setTimeout` 等機制，所以這是**同步 callback**：callback 執行完，`greet` 才往下，最後才輪到外部的 `console.log`。Callback 不一定是非同步。

</details>

#### Q3. 下列程式會依什麼順序印出？

```js
setTimeout(() => {
  console.log("第一個操作完成");
}, 2000);

setTimeout(() => {
  console.log("第二個操作完成");
}, 1000);
```

- (A) 先印「第一個操作完成」，再印「第二個操作完成」
- (B) 先印「第二個操作完成」，再印「第一個操作完成」
- (C) 兩個同時印出
- (D) 第二個計時器會等第一個結束後才開始計時

<details>
<summary>答案與詳解</summary>

**答案：(B)**

程式不會停下來等第一個計時器，而是繼續往下啟動第二個計時器。1 秒後先印出「第二個」，2 秒時才印出「第一個」。**非同步操作寫在前面，不代表就會先完成。**

</details>

#### Q4. 關於 Callback Hell 的敘述，何者**正確**？

- (A) 指 callback 執行時一定會拋出錯誤
- (B) 指為了讓非同步操作依序執行，callback 一層套一層，導致程式難以閱讀與維護
- (C) 只要使用 `setTimeout` 就會發生
- (D) 使用 Promise 後，callback 就完全消失了

<details>
<summary>答案與詳解</summary>

**答案：(B)**

Callback Hell 是**巢狀層數過深**造成的可讀性問題，不是錯誤。Promise 的做法是把步驟用 `.then()` 串接在同一層，**我們仍然有使用 callback，只是不再層層巢狀**。

</details>

#### Q5. 下列程式的輸出為何？

```js
new Promise((resolve, reject) => {
  resolve("A");
  reject(new Error("B"));
  resolve("C");
})
  .then((value) => console.log(value))
  .catch((error) => console.log(error.message));
```

- (A) `A`
- (B) `B`
- (C) `C`
- (D) `A` 與 `B` 都會印出

<details>
<summary>答案與詳解</summary>

**答案：(A)**

Promise 的狀態一旦確定（fulfilled 或 rejected）就**不會再改變**。第一次 `resolve('A')` 已讓它成功，後面的 `reject` 與 `resolve` 都會被忽略。

</details>

#### Q6. `wait(ms, isSuccess)` 與課堂範例相同（成功時 `resolve`，失敗時 `reject(new Error('操作失敗'))`）。下列程式的輸出為何？

```js
wait(100, true)
  .then(() => {
    console.log(1);
    return wait(100, false);
  })
  .then(() => {
    console.log(2);
  })
  .catch((error) => {
    console.log(error.message);
  })
  .then(() => {
    console.log(3);
  });
```

- (A) `1` → `操作失敗`
- (B) `1` → `2` → `操作失敗` → `3`
- (C) `1` → `操作失敗` → `3`
- (D) `1` → `2` → `3`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

第二步 `reject` 後，後面的成功 callback（印 `2`）被跳過，交給 `.catch()` 印出錯誤訊息。`.catch()` 處理完錯誤後會回傳一個成功的 Promise，所以最後的 `.then()` **仍然會執行**，印出 `3`。

</details>

#### Q7. 下列程式的輸出順序為何？（`wait(100, true)` 會在 100 毫秒後成功）

```js
async function run() {
  console.log(1);
  await wait(100, true);
  console.log(2);
}

run();
console.log(3);
```

- (A) `1` → `2` → `3`
- (B) `1` → `3` → `2`
- (C) `3` → `1` → `2`
- (D) `3` → `2` → `1`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

`run()` 會先同步執行到第一個 `await` 之前（印 `1`），然後**只暫停 `run` 函式本身**，外面的 `console.log(3)` 繼續執行；等 Promise 完成後才回到 `run` 印出 `2`。

</details>

#### Q8. 下列程式中 `res` 是什麼？

```js
async function getPost() {
  const res = axios.get("https://jsonplaceholder.typicode.com/posts/1");
  console.log(res);
}

getPost();
```

- (A) 文章資料物件 `{ userId, id, title, body }`
- (B) 一個 Promise
- (C) `undefined`
- (D) 程式會直接拋出錯誤

<details>
<summary>答案與詳解</summary>

**答案：(B)**

少了 `await`，`axios.get()` 回傳的是 **Promise**，而不是回應資料。加上 `await` 後才會取得回應物件，再用 `res.data` 取得資料。

</details>

#### Q9. 下列程式的輸出為何？

```js
async function f() {
  try {
    await wait(100, false);
    console.log("A");
  } catch (error) {
    console.log(error.message);
  }

  console.log("C");
}

f();
```

- (A) `A` → `C`
- (B) `操作失敗` → `C`
- (C) `操作失敗`
- (D) `A` → `操作失敗` → `C`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

`wait(100, false)` 會 `reject`，`await` 因此拋出錯誤，`try` 裡後面的 `console.log('A')` 不會執行，直接跳到 `catch` 印出錯誤訊息。`try...catch` 結束後的 `console.log('C')` 仍會執行。

</details>

#### Q10. 要呼叫需要管理者權限的 API，哪一種帶上 Token 的方式**正確**（依本課 API）？

- (A) `axios.defaults.headers.common['Authorization'] = token;`
- (B) `axios.defaults.headers.common['Authorization'] = 'Bearer ' + token;`
- (C) 把帳號密碼放在每次請求的 Header
- (D) 只要 Cookie 裡有 Token，瀏覽器就會自動讓 API 通過驗證

<details>
<summary>答案與詳解</summary>

**答案：(A)**

本課 API 要求把 Token **直接**放進 `Authorization` Header，不加 `Bearer ` 前綴，也不需要在 Header 夾帶帳號密碼。Cookie 只是用來「保存」Token，**不會自動**變成驗證 Header，必須自己讀出後設定。

</details>

#### Q11. 關於 Token、Cookie 與 check API，何者**正確**？

- (A) Cookie 裡有 Token，就代表 Token 一定有效
- (B) 把 Token 只放在 JavaScript 變數，重新整理頁面後仍然會保留
- (C) 呼叫 check API 能讓後端驗證 Token 目前是否仍然有效
- (D) check API 連線失敗時，就能直接判定 Token 已過期

<details>
<summary>答案與詳解</summary>

**答案：(C)**

(A) Cookie「有保存」≠ Token「仍有效」，可能已過期。(B) 變數會在重新整理後消失，所以才要存進 Cookie。(D) 連線失敗可能是網路問題，**不能直接判定** Token 過期。

</details>

#### Q12. 下列 `App.vue` 的對應說明，何者**正確**？

```vue
<form @submit="login">
  <input v-model="user.username" type="email">
  <button type="submit">登入</button>
</form>

<img :src="product.imageUrl" :alt="product.title" />
```

- (A) `@submit` 是 `v-bind:submit` 的縮寫
- (B) `v-model` 讓輸入框內容與 `user.username` 保持同步
- (C) `:src` 是 `v-on:src` 的縮寫
- (D) `@submit` 送出表單時，頁面一定不會重新整理，不需要 `event.preventDefault()`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

`@` 是 `v-on` 的縮寫、`:` 是 `v-bind` 的縮寫，所以 (A)(C) 錯。表單預設送出會重新整理頁面，需要在 `login` 中呼叫 `event.preventDefault()`，所以 (D) 錯。

</details>

#### Q13. 在 `<script setup>` 中有 `const statusText = ref('');`，下列何者正確？

- (A) 在函式中寫 `statusText = '載入中'`，模板中寫 `{{ statusText.value }}`
- (B) 在函式中寫 `statusText.value = '載入中'`，模板中寫 `{{ statusText }}`
- (C) 在函式中寫 `statusText.value = '載入中'`，模板中寫 `{{ statusText.value }}`
- (D) 必須 `return { statusText }`，模板才能使用

<details>
<summary>答案與詳解</summary>

**答案：(B)**

`ref` 在 JavaScript 中要用 `.value` 讀寫；模板中會自動解開，直接寫 `{{ statusText }}`。(A) 對 `const` 重新賦值會報錯。`<script setup>` 頂層宣告的內容**不需要** `return`（那是 CDN 版 `setup()` 的寫法）。

</details>

#### Q14. 商品 API 回傳 `res.data.products` 是物件（屬性名稱為商品 ID）。要讓 `v-for` 渲染成列表，應該怎麼做？

- (A) `products.value = res.data.products;` 直接用 `v-for` 即可，不需要任何轉換
- (B) `products.value = Object.keys(res.data.products);` 這樣就能取得商品資料
- (C) `products.value = Object.values(res.data.products);`
- (D) `products.value = res.data.products.forEach(...)`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`Object.values()` 會取出每個商品物件並組成陣列。(B) `Object.keys()` 只會拿到商品 ID 字串；(D) 物件沒有 `forEach`，且 `forEach` 一律回傳 `undefined`。（`v-for` 其實也能遍歷物件，但本課為了列表處理與計算筆數，轉成陣列再渲染。）

</details>

#### Q15. 關於 `error.response?.data ?? error.message` 的說明，何者**正確**？

- (A) `error.response` 存在時取其 `data`；不存在時（例如網路斷線）取 `error.message`
- (B) 永遠只會取得 `error.message`
- (C) `?.` 的作用是讓 `catch` 不會被觸發
- (D) `??` 在左邊為任何 Falsy 值（如 `0`、`''`）時，都會取右邊的值

<details>
<summary>答案與詳解</summary>

**答案：(A)**

`?.`（可選串連）避免 `error.response` 是 `undefined` 時讀取 `.data` 報錯；`??` 只有在左邊是 `null` 或 `undefined` 時才取右邊，**不是**所有 Falsy 值（那是 `||` 的行為），所以 (D) 錯。

</details>

---

### 二、實作題（共 3 題）

#### 實作 1：Promise 與 async / await 改寫

準備一個 HTML 檔案，在 `<script>` 中完成：

1. 建立 `wait(ms, isSuccess)`：`isSuccess` 為 `true` 時 `resolve('等待完成')`，否則 `reject(new Error('操作失敗'))`。
2. 用 **`.then()` 串接**版本，依序執行三個步驟（每步間隔 1 秒），第二步模擬失敗，用 `.catch()` 印出錯誤訊息。
3. 用 **async / await + try...catch** 改寫相同流程，並在 `try...catch` 之後印出「流程結束」。
4. 兩個版本**不要同時執行**（先執行 `.then()` 版，再執行 async 版，例如用 `await` 等前一個結束）。

預期輸出：

```
[then 版] 第一步完成
[then 版] 發生錯誤： 操作失敗
[async 版] 第一步完成
[async 版] 發生錯誤： 操作失敗
[async 版] 流程結束
```

<details>
<summary>答案與詳解</summary>

```html
<!doctype html>
<html lang="zh-TW">
  <head>
    <meta charset="UTF-8" />
    <title>Promise 與 async / await</title>
  </head>
  <body>
    <script>
      function wait(ms, isSuccess) {
        return new Promise((resolve, reject) => {
          setTimeout(() => {
            if (isSuccess) {
              resolve("等待完成");
            } else {
              reject(new Error("操作失敗"));
            }
          }, ms);
        });
      }

      // then 版：記得 return，讓下一個 then 等待
      function runWithThen() {
        return wait(1000, true)
          .then(() => {
            console.log("[then 版] 第一步完成");
            return wait(1000, false); // 模擬第二步失敗
          })
          .then(() => {
            console.log("[then 版] 第二步完成");
            return wait(1000, true);
          })
          .then(() => {
            console.log("[then 版] 第三步完成");
          })
          .catch((error) => {
            console.log("[then 版] 發生錯誤：", error.message);
          });
      }

      // async 版
      async function runWithAsync() {
        try {
          await wait(1000, true);
          console.log("[async 版] 第一步完成");

          await wait(1000, false); // 模擬第二步失敗
          console.log("[async 版] 第二步完成");

          await wait(1000, true);
          console.log("[async 版] 第三步完成");
        } catch (error) {
          console.log("[async 版] 發生錯誤：", error.message);
        }

        console.log("[async 版] 流程結束");
      }

      async function main() {
        await runWithThen(); // 等 then 版全部結束
        await runWithAsync();
      }

      main();
    </script>
  </body>
</html>
```

**詳解：**

1. `runWithThen()` 要 **`return` 整條 Promise 鏈**，`main()` 裡的 `await` 才能等它結束；少了 `return`，兩個版本會同時開始，輸出會交錯。
2. `.then()` 版中每個步驟要 `return wait(...)`，下一個 `.then()` 才會等待。
3. 第二步 `reject` 後，後面的步驟都被跳過；`.catch()` 處理完錯誤後，Promise 鏈會正常結束。
4. async 版中 `try...catch` **之後**的程式（「流程結束」）無論成功或失敗都會執行。

</details>

#### 實作 2：Vue 3（CDN）文章載入器

用 CDN 版 Vue 3 與 Axios 製作單一 HTML 檔案，使用 JSONPlaceholder：

1. 用 `ref()` 建立 `post`（預設 `null`）與 `statusText`。
2. 有「載入文章 1」按鈕：用 `async / await` 呼叫 `https://jsonplaceholder.typicode.com/posts/1`，成功後把資料存進 `post`，`statusText` 顯示「載入成功」。
3. 有「載入不存在的文章」按鈕：呼叫 `https://jsonplaceholder.typicode.com/posts/99999`（會回傳 404），用 `try...catch` 處理，`statusText` 顯示「載入失敗：」加上 `error.message`，並把 `post` 清成 `null`。
4. 載入前先把 `statusText` 設為「載入中…」。
5. 畫面用 `v-if` / `v-else` 顯示：有文章時顯示標題與內文，沒有時顯示「目前沒有文章」。

<details>
<summary>答案與詳解</summary>

```html
<!doctype html>
<html lang="zh-TW">
  <head>
    <meta charset="UTF-8" />
    <title>Vue 3 文章載入器</title>
  </head>
  <body>
    <div id="app">
      <button @click="getPost(1)">載入文章 1</button>
      <button @click="getPost(99999)">載入不存在的文章</button>

      <p>{{ statusText }}</p>

      <article v-if="post">
        <h2>{{ post.title }}</h2>
        <p>{{ post.body }}</p>
      </article>
      <p v-else>目前沒有文章</p>
    </div>

    <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>

    <script>
      const { createApp, ref } = Vue;

      createApp({
        setup() {
          const post = ref(null);
          const statusText = ref("");

          async function getPost(id) {
            statusText.value = "載入中…";

            try {
              const res = await axios.get(
                `https://jsonplaceholder.typicode.com/posts/${id}`,
              );
              post.value = res.data;
              statusText.value = "載入成功";
            } catch (error) {
              post.value = null;
              statusText.value = `載入失敗：${error.message}`;
            }
          }

          return { post, statusText, getPost };
        },
      }).mount("#app");
    </script>
  </body>
</html>
```

**詳解：**

1. `await axios.get(...)` 才會拿到回應物件；資料在 `res.data`。
2. 讀寫 `ref` 在函式中要加 `.value`；模板直接寫 `post`、`statusText`。
3. `/posts/99999` 會回傳 404，Axios 會把非 2xx 的回應視為錯誤並 `reject`，所以進入 `catch`，`error.message` 為 `Request failed with status code 404`。
4. 用一個 `getPost(id)` 函式重複使用，`@click="getPost(1)"` 可以在模板中直接傳入參數。
5. 模板用到的函式（`getPost`）也必須 `return`（CDN 版 `setup()` 寫法）。

</details>

#### 實作 3：Vite 專案——登入、驗證並顯示商品列表

使用 Vite 建立 Vue 專案（安裝 `axios`），在 `App.vue` 使用 `<script setup>`，串接六角 API，要求：

1. 登入表單：帳號、密碼用 `v-model` 綁定 `user`，`@submit` 觸發 `login`（需阻止頁面重新整理）。
2. 登入成功後，把 `token` 存進 **Cookie**（名稱 `hexToken`，含到期時間與 `path=/`），並設定 `axios.defaults.headers.common['Authorization']`。
3. 重新整理頁面後，要能從 Cookie 讀回 Token 並設定預設 Header。
4. 有「檢查登入狀態」按鈕：呼叫 check API（`POST /v2/api/user/check`），`statusText` 顯示「Token 有效」或「Token 無效，請重新登入」。
5. 有「取得全部商品」按鈕：呼叫 `admin/products/all`，用 `Object.values()` 轉成陣列存進 `products`，`statusText` 顯示「共 X 項商品」；失敗時顯示錯誤提示。
6. 用 `v-for` + `:key` 渲染商品列表，用 `:src`、`:alt` 顯示圖片，並顯示名稱與價格。

<details>
<summary>答案與詳解</summary>

```vue
<script setup>
import { ref } from "vue";
import axios from "axios";

const baseUrl = "https://vue3-course-api.hexschool.io";
const version = "v2";
const apiPath = "你的 API Path";

const user = ref({ username: "", password: "" });
const products = ref([]);
const statusText = ref("");

// 重新整理後，從 Cookie 讀回 Token 並設定預設 Header
const savedToken = document.cookie
  .split("; ")
  .find((item) => item.startsWith("hexToken="))
  ?.slice("hexToken=".length);

if (savedToken) {
  axios.defaults.headers.common["Authorization"] = savedToken;
}

const login = async (event) => {
  event.preventDefault(); // 避免表單送出後重新整理頁面
  statusText.value = "登入中…";

  try {
    const res = await axios.post(
      `${baseUrl}/${version}/admin/signin`,
      user.value,
    );

    if (res.data.success) {
      const { token, expired } = res.data;

      document.cookie = `hexToken=${token}; expires=${new Date(expired).toUTCString()}; path=/`;
      axios.defaults.headers.common["Authorization"] = token;
      statusText.value = "登入成功";
    } else {
      statusText.value = `登入失敗：${res.data.message}`;
    }
  } catch (error) {
    console.log("登入錯誤", error.response?.data ?? error.message);
    statusText.value = "登入失敗，請確認帳號密碼。";
  }
};

const checkLogin = async () => {
  try {
    await axios.post(`${baseUrl}/${version}/api/user/check`);
    statusText.value = "Token 有效";
  } catch (error) {
    console.log("驗證失敗", error.response?.data ?? error.message);
    statusText.value = "Token 無效，請重新登入";
  }
};

const getProducts = async () => {
  statusText.value = "取得商品中…";

  try {
    const res = await axios.get(
      `${baseUrl}/${version}/api/${apiPath}/admin/products/all`,
    );
    products.value = Object.values(res.data.products);
    statusText.value = `共 ${products.value.length} 項商品`;
  } catch (error) {
    console.log("取得商品錯誤", error.response?.data ?? error.message);
    statusText.value = "取得商品失敗，請確認 Token、API Path 或網路連線。";
  }
};
</script>

<template>
  <form @submit="login">
    <div>
      <label for="email">帳號</label>
      <input
        id="email"
        v-model="user.username"
        type="email"
        placeholder="請輸入 Email"
        autocomplete="username"
        required
      />
    </div>
    <div>
      <label for="password">密碼</label>
      <input
        id="password"
        v-model="user.password"
        type="password"
        placeholder="請輸入密碼"
        autocomplete="current-password"
        required
      />
    </div>
    <button type="submit">登入</button>
  </form>

  <button type="button" @click="checkLogin">檢查登入狀態</button>
  <button type="button" @click="getProducts">取得全部商品</button>

  <p>{{ statusText }}</p>

  <ul>
    <li v-for="product in products" :key="product.id">
      <img :src="product.imageUrl" :alt="product.title" width="80" />
      {{ product.title }}：{{ product.price }} 元
    </li>
  </ul>
</template>
```

**詳解：**

1. `<script setup>` 頂層的變數與函式**不需要 `return`**，模板可直接使用。
2. Token 存進 Cookie 時要設定 `expires`（需轉成 UTC 字串）與 `path=/`；讀取時用 `split('; ')` 切開、`find` 找到 `hexToken=`、再 `slice` 取值。
3. Token 要放在 `Authorization` Header，本課 API **不加 `Bearer`**；設在 `axios.defaults.headers.common` 後，之後的請求都會自動帶上。
4. Cookie 有 Token 不代表仍有效，所以提供 check API 讓後端驗證；失敗時提示重新登入。
5. 商品 API 回傳的 `products` 是**物件**，用 `Object.values()` 轉陣列後，`v-for` 才能渲染；`:key` 用 `product.id`。
6. 整個過程只修改 `products`、`statusText` 等資料，**沒有手動操作 DOM**，畫面由 Vue 自動更新。

</details>
