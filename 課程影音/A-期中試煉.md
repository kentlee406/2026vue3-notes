[🏠 回到首頁](../README.md)

# A-期中試煉 (第1~8單元重點整理+電商網站實作)

> 建議做法：先用第一部分快速複習，再照第二部分的題目自己做一次，卡住時才展開第三部分的參考解答。

- [第一部分：第 1~8 單元重點整理](#第一部分第-18-單元重點整理)
  - [50題單選題測驗](#50題單選題測驗)
- [第二部分：實作題（電商網站）](#第二部分實作題電商網站)
- [第三部分：參考解答](#第三部分參考解答)

---

## 第一部分：第 1~8 單元重點整理

### 01 [JavaScript 必備基礎與程式設計觀念](<01-JavaScript 必備基礎與程式設計觀念/01-JavaScript 必備基礎與程式設計觀念.md>)

| 重點                 | 一句話記憶                                                 |
| -------------------- | ---------------------------------------------------------- |
| 基本型別 vs 物件型別 | 基本型別複製「值」，物件型別複製「參考（位址）」           |
| 淺層 / 深層複製      | `{ ...obj }` 只複製第一層；`structuredClone(obj)` 完全獨立 |
| 修改 vs 重新賦值     | 改內容會影響所有持有同一參考的變數；重新賦值只影響自己     |
| `const`              | 鎖住的是參考，不是物件內容                                 |
| 關注點分離           | 資料、畫面、事件分開思考                                   |
| 命令式 vs 宣告式     | 原生 JS 手動更新畫面；Vue 只改資料，`畫面 = f(資料)`       |

### 02 [JavaScript 非同步處理與模組化](<02-JavaScript 非同步處理與模組化/02-JavaScript 非同步處理與模組化.md>)

| 重點                            | 一句話記憶                                                          |
| ------------------------------- | ------------------------------------------------------------------- |
| Event Loop                      | 同步程式做完，才輪到佇列中的回呼                                    |
| Promise                         | Pending → Fulfilled（`resolve`）或 Rejected（`reject`），狀態不可逆 |
| `.then` / `.catch` / `.finally` | 成功 / 失敗 / 一定執行                                              |
| `async` / `await`               | Promise 的語法糖，用 `try...catch` 處理錯誤                         |
| Axios                           | 回傳 Promise，資料在 `response.data`                                |
| ES Module                       | 具名匯出要 `{}`；預設匯出只能一個；`import * as ns` 是命名空間匯入  |

### 03 [Vue.js 核心架構與資料綁定](<03-Vue.js 核心架構與資料綁定/03-Vue.js 核心架構與資料綁定.md>)

| 重點                | 一句話記憶                                          |
| ------------------- | --------------------------------------------------- |
| MVVM                | Model（資料）⇄ ViewModel（橋樑）⇄ View（畫面）      |
| 元件三部分          | 資料、功能、生命週期                                |
| `{{ }}` / `v-model` | 單向顯示 / 雙向綁定                                 |
| 單筆 / 多筆資料     | 單一值用 `ref`，清單用 `ref([])` + `v-for` + `:key` |

### 04 [Vue.js 模板指令與互動應用](<04-Vue.js 模板指令與互動應用/04-Vue.js 模板指令與互動應用.md>)

| 重點              | 一句話記憶                                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------------ |
| `v-html`          | 會解析 HTML，只能用在可信任內容（XSS 風險）                                                            |
| `v-bind`（`:`）   | 綁定屬性；`class`、`style` 可傳物件或陣列                                                              |
| `v-for`           | 陣列 `(item, index)`、物件 `(value, key, index)`、數字從 1 開始                                        |
| `v-if` / `v-show` | 移除 DOM / 只切換 `display`                                                                            |
| `v-model` 修飾符  | `.lazy`、`.number`、`.trim`                                                                            |
| 事件修飾符        | `.prevent`、`.stop`、`.self`、`.capture`、`.once`、`.passive`                                          |
| 按鍵與滑鼠修飾符  | `.enter`、`.esc`、`.ctrl`、`.exact`、`.left`、`.right`、`.middle`；`.tab`、`.space`、`.delete`、方向鍵 |

### 05 [API 串接與 Vite 專案 GitHub Pages 部署](<05-API 串接與 Vite 專案 GitHub Pages 部署/05-API 串接與 Vite 專案 GitHub Pages 部署.md>)

| 重點           | 一句話記憶                                                                  |
| -------------- | --------------------------------------------------------------------------- |
| API            | 前端發 Request，後端回 Response（常見格式 JSON）                            |
| 環境變數       | `.env` 通用；`.env.development`、`.env.production` 依環境載入；`VITE_` 開頭 |
| CI/CD          | CI/CD 是觀念 → GitHub Actions 是工具 → Workflow 是流程設定                  |
| 部署           | `base` 設為 `/Repo名稱/`；GitHub Actions 或 `gh-pages` 套件                 |
| `npm run lint` | 用 ESLint 檢查語法錯誤與不合規範的寫法                                      |

### 06 [Composition API 基礎](<06-Composition API 基礎/06-Composition API 基礎.md>)

| 重點             | 一句話記憶                                |
| ---------------- | ----------------------------------------- |
| `<script setup>` | 頂層宣告自動給模板使用，不用 `return`     |
| 需不需要響應式   | 改變後畫面要更新才用 `ref` / `reactive`   |
| `ref`            | 任何型別，JS 要 `.value`，可整包替換      |
| `reactive`       | 只限物件，不可整包替換，解構要用 `toRefs` |
| Method           | 就是一般函式，不需要 `this`               |

### 07 [Composition API 進階](<07-Composition API 進階/07-Composition API 進階.md>)

| 重點            | 一句話記憶                                                                 |
| --------------- | -------------------------------------------------------------------------- |
| `computed`      | 要「值」用它；有快取；可寫 `get` / `set`                                   |
| `watch`         | 要「動作」用它；可取新舊值；`immediate`、`deep`、多來源                    |
| `watchEffect`   | 自動追蹤依賴，載入時立即執行                                               |
| 清除副作用      | `onCleanup` 清除上一次工作；`watch` 回傳停止函式                           |
| `flush: "post"` | 讓監聽的回呼在 DOM 更新後才執行                                            |
| 生命週期        | `onMounted` 呼叫 API；`onUnmounted` 清除計時器與事件                       |
| `<KeepAlive>`   | 快取元件；搭配 `onActivated`、`onDeactivated`、`include`、`exclude`、`max` |

### 08 [Vite 開發環境與套件整合](<08-Vite 開發環境與套件整合/08-Vite 開發環境與套件整合.md>)

| 重點             | 一句話記憶                                                                |
| ---------------- | ------------------------------------------------------------------------- |
| Vite             | 開發時快（即時轉換、HMR），上線時打包壓縮到 `dist/`                       |
| 專案結構         | `public/` 原封不動複製；`src/assets/` 會被處理                            |
| Axios 整合       | `axios.create({ baseURL })` 集中放在 `src/api/`                           |
| `vite.config.ts` | `plugins`、`base`、`resolve.alias`、`server`、`build`、`proxy`、`loadEnv` |

### 50題單選題測驗

> 建議做法：每題先自己作答，再展開「答案與詳解」。每題 2 分，滿分 100 分。

| 單元                            | 題號    | 題數 |
| ------------------------------- | ------- | ---- |
| 01 JavaScript 必備基礎          | Q1～Q5  | 5    |
| 02 非同步處理與模組化           | Q6～Q12 | 7    |
| 03 Vue.js 核心架構與資料綁定    | Q13～Q17 | 5   |
| 04 模板指令與互動應用           | Q18～Q26 | 9   |
| 05 API 串接與 GitHub Pages 部署 | Q27～Q31 | 5   |
| 06 Composition API 基礎         | Q32～Q37 | 6   |
| 07 Composition API 進階         | Q38～Q45 | 8   |
| 08 Vite 開發環境與套件整合      | Q46～Q50 | 5   |

#### 單元 01：JavaScript 必備基礎與程式設計觀念

##### Q1. 執行下列程式後，輸出為何？

```js
const a = [1, 2];
const b = a;
b.push(3);
console.log(a.length, a === b);
```

- (A) `2 false`
- (B) `3 true`
- (C) `2 true`
- (D) `3 false`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

陣列是物件型別，`const b = a` 複製的是「參考（位址）」，兩個變數指向同一個陣列。`push` 修改了陣列內容，所以 `a.length` 也變成 3；`===` 比較的是位址，結果為 `true`。

</details>

##### Q2. 下列哪一行程式**會**報錯？

```js
const user = { name: "Kent", tags: [] };
```

- (A) `user.name = "Amy";`
- (B) `user.tags.push("vue");`
- (C) `user.age = 18;`
- (D) `user = { name: "Amy" };`

<details>
<summary>答案與詳解</summary>

**答案：(D)**

`const` 鎖住的是變數裡的參考，不能重新賦值，因此 (D) 會拋出 `TypeError`。(A)(B)(C) 都是修改**同一個物件的內容**（改屬性、改巢狀陣列、新增屬性），`const` 不會阻止。

</details>

##### Q3. 執行下列程式後，輸出為何？

```js
const origin = { price: 100, info: { stock: 5 } };
const copy = { ...origin };
copy.price = 200;
copy.info.stock = 0;
console.log(origin.price, origin.info.stock);
```

- (A) `100 0`
- (B) `200 0`
- (C) `100 5`
- (D) `200 5`

<details>
<summary>答案與詳解</summary>

**答案：(A)**

展開運算子是**淺層複製**。第一層的 `price` 是基本型別，複製出獨立的值，所以原物件仍是 `100`；`info` 是物件，複製的只是參考，兩邊共用，所以 `origin.info.stock` 被改成 `0`。若要完全獨立，應使用 `structuredClone(origin)`。

</details>

##### Q4. 執行下列程式後，輸出為何？

```js
function update(list) {
  list.push("B");
  list = ["C"];
  list.push("D");
}

const items = ["A"];
update(items);
console.log(items);
```

- (A) `["A"]`
- (B) `["C", "D"]`
- (C) `["A", "B"]`
- (D) `["A", "B", "D"]`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

1. `list.push("B")`：`list` 與 `items` 指向同一個陣列，**修改內容**，外面看得到。
2. `list = ["C"]`：**重新賦值**，只有函式內的 `list` 改指向新陣列。
3. `list.push("D")`：改的是新陣列，與 `items` 無關。

口訣：「改內容」會影響大家；「換位址」只影響自己。

</details>

##### Q5. 關於命令式與宣告式寫法，下列敘述何者正確？

- (A) 原生 JavaScript 操作 DOM 屬於宣告式，Vue 屬於命令式
- (B) Vue 是宣告式：開發者描述畫面和資料的關係，資料改變後畫面自動更新
- (C) Vue 中資料改變後，必須自行呼叫 `render()` 才會更新畫面
- (D) 宣告式寫法代表資料、畫面、事件都要混寫在一起

<details>
<summary>答案與詳解</summary>

**答案：(B)**

Vue 的核心概念是 `畫面 = f(資料)`，開發者專注在資料與事件，DOM 的同步由框架處理。原生 JavaScript 要一步步指示「找元素、改內容」，是**命令式**，所以 (A) 相反；(C) 是原生寫法的做法；(D) 違反關注點分離。

</details>

#### 單元 02：JavaScript 非同步處理與模組化

##### Q6. 下列程式的輸出順序為何？

```js
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");
```

- (A) `1 2 3 4`
- (B) `1 4 2 3`
- (C) `1 4 3 2`
- (D) `1 3 4 2`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

同步程式一定最先執行，所以先印 `1`、`4`。接著才處理佇列中的回呼，其中 Promise 的 `.then` 屬於**微任務（microtask）**，會優先於 `setTimeout` 的**宏任務（macrotask）**，所以先 `3` 後 `2`。

> 💡 微任務與宏任務是筆記「Queue」觀念的延伸：佇列其實有優先順序之分。

</details>

##### Q7. 關於 Promise 的狀態，執行下列程式後會印出什麼？

```js
new Promise((resolve, reject) => {
  resolve("OK");
  reject(new Error("NG"));
})
  .then((v) => console.log(v))
  .catch((e) => console.log(e.message));
```

- (A) 只印出 `OK`
- (B) 只印出 `NG`
- (C) 先印 `OK`，再印 `NG`
- (D) 什麼都不印

<details>
<summary>答案與詳解</summary>

**答案：(A)**

Promise 的狀態一旦從 Pending 變成 Fulfilled 或 Rejected 就**不可逆**。先呼叫了 `resolve`，狀態已是 Fulfilled，之後的 `reject` 會被忽略，因此只走 `.then()`。

</details>

##### Q8. 呼叫下列函式 `getValue()`，直接 `console.log(getValue())` 會看到什麼？

```js
async function getValue() {
  return 10;
}
```

- (A) 數字 `10`
- (B) `undefined`
- (C) 報錯，因為裡面沒有 `await`
- (D) 一個 Promise 物件

<details>
<summary>答案與詳解</summary>

**答案：(D)**

`async` 函式**一定回傳 Promise**，即使 `return` 的是一般值，也會被包成已完成的 Promise。要取得 `10`，需寫 `await getValue()` 或 `getValue().then(...)`。`async` 函式裡沒有 `await` 是合法的。

</details>

##### Q9. 用 `async` / `await` 呼叫 API 時，要在「不論成功或失敗」都關閉載入中狀態，應寫在哪裡？

- (A) `try` 區塊的最後一行
- (B) `finally` 區塊
- (C) `catch` 區塊
- (D) `await` 的前一行

<details>
<summary>答案與詳解</summary>

**答案：(B)**

`finally` 不論成功或失敗都會執行，對應 Promise 的 `.finally()`。寫在 `try` 最後（A），請求失敗時會跳到 `catch` 而略過；寫在 `catch`（C）只有失敗時執行；寫在 `await` 之前（D）則請求還沒完成就關閉了。

</details>

##### Q10. 使用 Axios 發送 GET 請求成功後，伺服器回傳的資料主要放在哪裡？

```js
const response = await axios.get(url);
```

- (A) `response.data`
- (B) `response.body`
- (C) `response.json()`
- (D) `response.result`

<details>
<summary>答案與詳解</summary>

**答案：(A)**

Axios 回傳的是回應物件，伺服器資料放在 `response.data`（例如課程 API 的商品清單在 `response.data.products`）。`response.json()` 是原生 `fetch` 的用法，Axios 會自動解析 JSON，不需要呼叫。

</details>

##### Q11. 已知 `tool.js` 內容如下，哪一個匯入寫法**正確**？

```js
export const TAX = 0.05;
export default function format(price) {
  return `NT$ ${price}`;
}
```

- (A) `import { format, TAX } from "./tool.js";`
- (B) `import format, TAX from "./tool.js";`
- (C) `import money, { TAX } from "./tool.js";`
- (D) `import { default, TAX } from "./tool.js";`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`format` 是**預設匯出**：不用 `{}`，名稱可自訂（所以取名 `money` 也可以）。`TAX` 是**具名匯出**：要用 `{}` 且名稱相同。(A) 把預設匯出當具名匯入；(B) 具名匯入漏了 `{}`；(D) `default` 是保留字，必須用 `default as 名稱` 才能寫在 `{}` 裡。

</details>

##### Q12. 關於 `import * as utils from "./utils.js"`，下列敘述何者正確？

- (A) 只會匯入該模組的預設匯出
- (B) 匯入後直接寫 `formatPrice()` 即可呼叫
- (C) 一個檔案中只能出現一次 `export`，才能這樣匯入
- (D) 這是命名空間匯入，要用 `utils.formatPrice()` 的方式存取具名匯出

<details>
<summary>答案與詳解</summary>

**答案：(D)**

命名空間匯入會把模組的匯出包成一個物件，透過 `名稱.成員` 存取，可避免名稱衝突。(A) 錯，它主要用來取得全部具名匯出（若有預設匯出，會放在 `utils.default`）；(B) 缺少 `utils.` 前綴；(C) 沒有這種限制。

</details>

#### 單元 03：Vue.js 核心架構與資料綁定

##### Q13. 在 MVVM 架構中，使用者在 `v-model` 輸入框打字到畫面更新的流程，何者正確？

- (A) Model 直接修改 View，不需要 ViewModel
- (B) View 的輸入經 ViewModel 更新 Model，Model 改變後再經 ViewModel 更新 View
- (C) View 直接修改 DOM，Model 完全不變
- (D) ViewModel 負責長期儲存資料到資料庫

<details>
<summary>答案與詳解</summary>

**答案：(B)**

View（畫面）與 Model（資料）不直接溝通，由 ViewModel 當橋樑自動同步：輸入 → 更新資料 → Vue 偵測變化 → 更新畫面。ViewModel 不負責資料庫儲存。

</details>

##### Q14. Vue 元件在本課程中可拆成哪三個部分？

- (A) HTML、CSS、圖片
- (B) 路由、狀態管理、API
- (C) Model、Controller、Service
- (D) 資料、功能、生命週期

<details>
<summary>答案與詳解</summary>

**答案：(D)**

- **資料**：畫面需要什麼（`ref`、`reactive`）
- **功能**：使用者操作時做什麼（函式）
- **生命週期**：元件不同階段做什麼（`onMounted` 等）

</details>

##### Q15. 輸入框寫成 `<input :value="dessert">`（沒有其他事件處理），使用者打字後會如何？

- (A) 輸入框文字改變，但 `dessert` 的值不會跟著更新
- (B) `dessert` 會即時更新
- (C) 輸入框完全無法打字
- (D) Vue 會自動把 `:value` 轉成 `v-model`

<details>
<summary>答案與詳解</summary>

**答案：(A)**

`:value` 是**單向**綁定（資料 → 畫面）。使用者輸入不會回寫到資料，需要雙向綁定時應使用 `v-model="dessert"`。

</details>

##### Q16. 使用 CDN 版 Vue，畫面直接顯示出 `{{ count }}` 這串原文，最可能的原因是？

- (A) `count` 的值是 `0`
- (B) 忘了在 `<script>` 中寫 `.value`
- (C) Vue 沒有成功載入，或 `mount()` 指定的元素找不到
- (D) 沒有加上 `:key`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

出現 `{{ }}` 原文代表 Vue 根本沒有接管這塊 HTML，應檢查 CDN 網址與 `mount("#app")` 的目標。(A) 會顯示 `0`；(B) 通常是按了按鈕沒反應；(D) 只與 `v-for` 有關。

</details>

##### Q17. 已知下列程式，在 `<script>` 中取得第一筆甜點名稱的正確寫法是？

```js
const desserts = ref([{ id: 1, name: "布丁" }]);
```

- (A) `desserts[0].name`
- (B) `desserts.name`
- (C) `desserts[0].value.name`
- (D) `desserts.value[0].name`

<details>
<summary>答案與詳解</summary>

**答案：(D)**

陣列包在 `ref` 裡，在 `<script>` 中要先用 `.value` 取出陣列，再用索引取得元素。陣列中的元素不需要再加 `.value`。模板中則可以直接寫 `desserts[0].name`。

</details>

#### 單元 04：Vue.js 模板指令與互動應用

##### Q18. 下列哪一種情況**不適合**使用 `v-html`？

- (A) 顯示訪客在留言板輸入的內容
- (B) 顯示自家後台編輯、可信任的商品說明 HTML
- (C) 顯示程式中寫死的固定 HTML 字串
- (D) 需要把字串中的 `<b>` 解析成粗體

<details>
<summary>答案與詳解</summary>

**答案：(A)**

`v-html` 相當於 `innerHTML`，拿來渲染使用者輸入會有 **XSS（跨站腳本攻擊）** 風險。一般使用者輸入應使用 `{{ }}`，內容會當成純文字顯示。

</details>

##### Q19. 下列 `v-for` 遍歷物件時，畫面顯示什麼？

```js
const user = { name: "Kent" };
```

```html
<p v-for="(a, b, c) in user" :key="b">{{ a }}-{{ b }}-{{ c }}</p>
```

- (A) `name-Kent-0`
- (B) `0-name-Kent`
- (C) `Kent-name-0`
- (D) `name-0-Kent`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

遍歷物件的參數順序固定為 **（值, 鍵, 索引）**，與變數取什麼名字無關。所以 `a` 是值 `Kent`、`b` 是鍵 `name`、`c` 是索引 `0`。

</details>

##### Q20. 清單項目會新增、刪除、排序，`:key` 最適合使用什麼？

- (A) `v-for` 的 `index`
- (B) 資料中唯一且穩定的 `id`
- (C) 整個資料物件
- (D) `Math.random()` 產生的亂數

<details>
<summary>答案與詳解</summary>

**答案：(B)**

`key` 讓 Vue 辨識「每個元素是誰」。`index` 在增刪排序後會改變（A），可能造成內容錯亂；物件不能當 key（C）；亂數每次渲染都不同（D），會導致元素一直被重建。

</details>

##### Q21. 下列寫法把 `v-if` 與 `v-for` 用在同一元素上，較好的修正方式是什麼？

```html
<li v-for="p in products" v-if="p.stock > 0" :key="p.id">{{ p.name }}</li>
```

- (A) 沒有問題，`v-for` 會先執行
- (B) 把 `v-if` 改成 `v-else`
- (C) 把 `:key` 拿掉即可
- (D) 先用 `computed` 過濾出有庫存的商品，再對結果使用 `v-for`

<details>
<summary>答案與詳解</summary>

**答案：(D)**

Vue 3 中同一元素上 `v-if` 的優先權**高於** `v-for`，執行 `v-if` 時還拿不到變數 `p`。建議用 `computed` 先過濾，或在外層用 `<template v-for>` 包住內層的 `v-if`。

</details>

##### Q22. 三個核取方塊都綁定 `v-model="fruits"` 並各自設定 `value`，`fruits` 應如何宣告？

- (A) `const fruits = ref([]);`
- (B) `const fruits = ref("");`
- (C) `const fruits = ref(false);`
- (D) `const fruits = ref(0);`

<details>
<summary>答案與詳解</summary>

**答案：(A)**

多個核取方塊要用**陣列**，存放被勾選的 `value`。宣告成布林或字串時，只會得到 `true` / `false`。**單一**核取方塊（如「同意條款」）才使用布林值。

</details>

##### Q23. 希望使用者離開輸入框（或按 Enter）時才同步資料，並自動去除前後空白，應寫成？

- (A) `v-model.once.trim="msg"`
- (B) `v-model.number.trim="msg"`
- (C) `v-model.lazy.trim="msg"`
- (D) `v-model.passive.trim="msg"`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`.lazy` 將同步時機改為 `change` 事件；`.trim` 去除前後空白。`v-model` 內建修飾符為 `.lazy`、`.number`、`.trim`；`.once`、`.passive` 是**事件**修飾符。

</details>

##### Q24. 彈窗要做到「點背景遮罩才關閉，點彈窗內容不關閉」，遮罩元素最適合使用？

```html
<div class="mask" ___="show = false">
  <div class="modal">彈窗內容</div>
</div>
```

- (A) `@click.stop`
- (B) `@click.self`
- (C) `@click.once`
- (D) `@click.capture`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

`.self` 表示只有事件目標是**元素本身**時才執行，點到內部子元素冒泡上來的事件不算。`.stop` 只阻止事件繼續往外冒泡，點內容時遮罩仍會收到；`.once` 是只觸發一次；`.capture` 是改在捕獲階段監聽。

</details>

##### Q25. 輸入框寫了 `@keydown.delete="remove"`，按下哪些按鍵會觸發 `remove`？

- (A) 只有 Delete
- (B) 只有 Backspace
- (C) Delete 與 Esc
- (D) Delete 與 Backspace

<details>
<summary>答案與詳解</summary>

**答案：(D)**

Vue 的 `.delete` 修飾符同時對應 **Delete 與 Backspace** 兩個按鍵。Esc 使用 `.esc`。

</details>

##### Q26. 關於 `@click.ctrl.exact="remove"`，下列何種操作會觸發？

- (A) 只按住 Ctrl 再點擊
- (B) 同時按住 Ctrl 與 Shift 再點擊
- (C) 不按任何按鍵直接點擊
- (D) 只按住 Alt 再點擊

<details>
<summary>答案與詳解</summary>

**答案：(A)**

`.ctrl` 要求按住 Ctrl，`.exact` 要求**不能有其他系統修飾鍵**（Alt、Shift、Meta）一起按下。若拿掉 `.exact`，(B) 也會觸發。

</details>

#### 單元 05：API 串接與 GitHub Pages 部署

##### Q27. 關於 API 的請求與回應流程，下列敘述何者正確？

- (A) 前端直接連到資料庫查詢資料
- (B) 後端發出 Request，前端回傳 Response
- (C) 前端發出 Request，後端處理（可能查詢資料庫）後回傳 Response，常見格式為 JSON
- (D) API 就是儲存商品資料的資料庫

<details>
<summary>答案與詳解</summary>

**答案：(C)**

API 是前後端交換資料的**介面**，不是資料庫。前端不會直接操作資料庫，而是透過後端提供的 API。

</details>

##### Q28. 專案有下列檔案，執行 `npm run build` 後，程式讀到的 `import.meta.env.VITE_API_URL` 為何？

```bash
# .env.development
VITE_API_URL=https://dev.example.com

# .env.production
VITE_API_URL=https://prod.example.com
```

- (A) `https://dev.example.com`
- (B) `https://prod.example.com`
- (C) 兩者都會載入，組成陣列
- (D) `undefined`，因為沒有 `.env`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

`npm run build` 預設 `mode` 為 `production`，會載入 `.env` 與 `.env.production`；`npm run dev` 才載入 `.env.development`。沒有通用的 `.env` 檔也不影響。

</details>

##### Q29. `npm run lint` 的主要用途是什麼？

- (A) 啟動開發伺服器
- (B) 打包正式版到 `dist/`
- (C) 預覽打包後的結果
- (D) 用 ESLint 檢查語法錯誤與不符合規範的寫法

<details>
<summary>答案與詳解</summary>

**答案：(D)**

`lint` 用來做程式碼檢查（專案需安裝 ESLint 並在 `scripts` 設定）。(A) 是 `npm run dev`、(B) 是 `npm run build`、(C) 是 `npm run preview`。

</details>

##### Q30. `package.json` 設定如下，執行 `npm run deploy` 時的順序為何？

```json
"scripts": {
  "build": "vite build",
  "predeploy": "npm run build",
  "deploy": "gh-pages -d dist"
}
```

- (A) 先自動執行 `predeploy`（打包），再執行 `deploy`（推送 `dist`）
- (B) 先執行 `deploy`，再執行 `predeploy`
- (C) 只執行 `deploy`，`predeploy` 需手動執行
- (D) 兩個同時執行

<details>
<summary>答案與詳解</summary>

**答案：(A)**

npm 會在執行某個 script 前，自動執行同名加上 `pre` 前綴的 script。若 `predeploy` 失敗（例如打包錯誤），`deploy` 就不會執行。

</details>

##### Q31. 關於 CI/CD、GitHub Actions 與 Workflow，下列對應何者正確？

- (A) CI/CD 是工具、GitHub Actions 是觀念、Workflow 是網站
- (B) CI/CD 是 YAML 檔、GitHub Actions 是分支、Workflow 是套件
- (C) CI/CD 是觀念、GitHub Actions 是工具、Workflow 是以 YAML 描述的流程設定
- (D) 三者是同一個東西的不同名稱

<details>
<summary>答案與詳解</summary>

**答案：(C)**

CI（持續整合）與 CD（持續交付／部署）是開發**觀念**；GitHub Actions 是實現它的**工具**；Workflow 是放在 `.github/workflows/` 下的實際**流程設定**。

</details>

#### 單元 06：Composition API 基礎

##### Q32. 下列程式中，點擊按鈕後（沒有其他響應式資料改變）畫面會如何？

```vue
<script setup>
let count = 0;
const add = () => count++;
</script>

<template>
  <button @click="add">{{ count }}</button>
</template>
```

- (A) 畫面數字加 1
- (B) 變數有增加，但畫面仍顯示 `0`
- (C) 報錯，`<script setup>` 不能使用 `let`
- (D) 變數沒有增加

<details>
<summary>答案與詳解</summary>

**答案：(B)**

`count` 是一般變數，值確實增加了，但 Vue 不知道它改變，不會重新渲染。需要畫面跟著更新時，應改為 `const count = ref(0)` 並寫 `count.value++`。

</details>

##### Q33. `reactive` 的響應式功能主要依靠什麼機制？

- (A) `setInterval` 定時比對資料
- (B) 每秒重新整理整個頁面
- (C) `localStorage` 事件
- (D) ES6 的 `Proxy`，攔截讀取與寫入

<details>
<summary>答案與詳解</summary>

**答案：(D)**

`Proxy` 攔截 getter（讀取時追蹤依賴）與 setter（寫入時通知更新）。也因此 `reactive` 只能處理物件型別。

</details>

##### Q34. 下列哪一種操作**會**讓 `reactive` 失去與畫面的響應式連結？

```js
let state = reactive({ list: [], total: 0 });
```

- (A) `state = { list: [1], total: 1 };`
- (B) `state.list = [1];`
- (C) `state.total++;`
- (D) `Object.assign(state, { list: [1], total: 1 });`

<details>
<summary>答案與詳解</summary>

**答案：(A)**

(A) 是整個重新賦值，變數改指向一個普通物件，模板仍綁著舊的 Proxy。(B)(C)(D) 都是修改**原 Proxy 的屬性**，響應式仍然有效。需要整包替換時，改用 `ref`。

</details>

##### Q35. 下列程式執行後，輸出為何？

```js
const user = reactive({ name: "小明" });
const { name } = toRefs(user);
name.value = "小華";
console.log(user.name);
```

- (A) `小明`
- (B) `undefined`
- (C) `小華`
- (D) 報錯

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`toRefs` 會為每個屬性建立與原物件**保持連結**的 ref，修改 `name.value` 就是修改 `user.name`。若直接寫 `const { name } = user`，取得的只是字串副本，就沒有連結了。

</details>

##### Q36. 下列程式的輸出為何？

```js
const score = ref(60);
const student = reactive({ score });
student.score += 10;
console.log(score.value, student.score);
```

- (A) `60 70`
- (B) `70 70`
- (C) `70 undefined`
- (D) 報錯，必須寫 `student.score.value`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

把 `ref` 放進 `reactive` 物件的屬性時，存取會**自動解開**，不需要 `.value`；而且兩者保持連結，修改 `student.score` 也會同步改到原本的 `score`。

</details>

##### Q37. 在模板中需要把 `item.id` 與原生事件物件一起傳給函式，正確寫法是？

- (A) `@click="remove(item.id, this)"`
- (B) `@click="remove(item.id, event.value)"`
- (C) `@click="remove"`
- (D) `@click="remove(item.id, $event)"`

<details>
<summary>答案與詳解</summary>

**答案：(D)**

需要自訂參數又要事件物件時，使用 `$event`。(C) 只寫函式名稱時，只會自動傳入事件物件，沒辦法傳 `item.id`。Composition API 也不使用 `this`。

</details>

#### 單元 07：Composition API 進階

##### Q38. 模板中同一個值出現三次，依賴資料沒有改變時，`computed` 與一般函式的差異為何？

```html
<p>{{ total }} {{ total }} {{ total }}</p>
<p>{{ getTotal() }} {{ getTotal() }} {{ getTotal() }}</p>
```

- (A) `total` 因快取只需計算一次；`getTotal` 每次呼叫都執行
- (B) 兩者都只執行一次
- (C) 兩者都執行三次
- (D) `total` 執行三次；`getTotal` 只執行一次

<details>
<summary>答案與詳解</summary>

**答案：(A)**

`computed` 有**快取**，依賴沒變就直接回傳上次結果；一般函式（method）沒有快取，模板中呼叫幾次就執行幾次。

</details>

##### Q39. 下列程式執行後，`firstName.value` 為何？

```js
const firstName = ref("John");
const lastName = ref("Wang");
const fullName = computed({
  get: () => `${firstName.value} ${lastName.value}`,
  set: (value) => {
    const [first, last] = value.split(" ");
    firstName.value = first;
    lastName.value = last;
  },
});

fullName.value = "Mary Chen";
```

- (A) `John`
- (B) `Mary Chen`
- (C) `Mary`
- (D) `Chen`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

對可寫的 `computed` 賦值會呼叫 `set`，把 `"Mary Chen"` 拆開後更新兩個來源資料，所以 `firstName` 是 `Mary`、`lastName` 是 `Chen`。

</details>

##### Q40. `const count = ref(0)`，下列哪一個監聽寫法**正確**？

- (A) `watch(count.value, fn)`
- (B) `watch("count", fn)`
- (C) `watch(count(), fn)`
- (D) `watch(count, fn)`

<details>
<summary>答案與詳解</summary>

**答案：(D)**

監聽 `ref` 要直接傳 ref 本身。`count.value` 只是數字，Vue 無法追蹤；`count` 不是函式，(C) 會報錯。監聽 `reactive` 的單一屬性則用 getter：`watch(() => user.age, fn)`。

</details>

##### Q41. `watch` 同時設定 `deep: true` 監聽 `ref` 物件，只修改內部屬性 `user.value.age++` 時，回呼中的 `newValue` 與 `oldValue` 有何特性？

```js
watch(user, (newValue, oldValue) => {}, { deep: true });
```

- (A) `oldValue` 是修改前的完整副本
- (B) 兩者指向同一個物件，拿不到修改前的舊值
- (C) `oldValue` 一定是 `undefined`
- (D) 回呼不會被觸發

<details>
<summary>答案與詳解</summary>

**答案：(B)**

只改內部屬性時物件沒有被換掉，`newValue` 與 `oldValue` 是**同一個參考**（呼應單元 01）。需要舊值時，用 getter 監聽特定屬性：`watch(() => user.value.age, (n, o) => {})`。

</details>

##### Q42. 下列程式實現什麼效果？

```js
watch(keyword, (value, oldValue, onCleanup) => {
  const timer = setTimeout(() => search(value), 300);
  onCleanup(() => clearTimeout(timer));
});
```

- (A) 停止輸入 0.3 秒後才搜尋（防抖）
- (B) 每 0.3 秒自動搜尋一次
- (C) 每打一個字就立即搜尋
- (D) 只會搜尋第一次輸入

<details>
<summary>答案與詳解</summary>

**答案：(A)**

`keyword` 每次改變前，`onCleanup` 會清掉上一次的計時器，所以只有最後一次輸入後經過 300 毫秒沒有新變化，`search` 才會執行。`setTimeout` 只執行一次，不會週期性重複（B）。

</details>

##### Q43. 若要在監聽回呼中讀取**更新後**的 DOM（例如清單實際渲染的項目數），應加上哪個選項？

- (A) `{ immediate: true }`
- (B) `{ deep: true }`
- (C) `{ flush: "post" }`
- (D) `{ once: true }`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

監聽回呼預設在畫面更新**之前**執行，`flush: "post"` 會延到 DOM 更新後。`immediate` 是載入時先執行一次；`deep` 是深層監聽；`once` 是只觸發一次。

</details>

##### Q44. 關於生命週期，下列敘述何者正確？

- (A) `onBeforeMount` 時已經可以取得模板 `ref` 的 DOM 元素
- (B) 父子元件中，子元件的 `onMounted` 會先於父元件的 `onMounted`
- (C) `setInterval` 會隨元件移除自動停止
- (D) 建議在 `onUpdated` 中修改響應式資料

<details>
<summary>答案與詳解</summary>

**答案：(B)**

子元件先掛載完成，父元件才算完成掛載。(A) 此時 DOM 尚未建立，模板 `ref` 是 `null`；(C) 計時器必須在 `onUnmounted` 用 `clearInterval` 清除；(D) 可能造成「更新 → 修改 → 再更新」的無限迴圈。

</details>

##### Q45. 元件被 `<KeepAlive>` 快取後，從頁籤 A 切到 B，**再切回 A** 時，A 會觸發什麼？

- (A) 只有 `onMounted`
- (B) `onMounted` 後接著 `onActivated`
- (C) `onUnmounted` 後接著 `onMounted`
- (D) 只有 `onActivated`

<details>
<summary>答案與詳解</summary>

**答案：(D)**

快取中的元件沒有被移除，切回來不會重新掛載，只觸發 `onActivated`。(B) 是**首次**顯示時的順序。因此每次顯示都要更新的資料，應寫在 `onActivated`。

</details>

#### 單元 08：Vite 開發環境與套件整合

##### Q46. 關於 Vite 的 HMR（Hot Module Replacement），下列敘述何者正確？

- (A) 它是正式環境用來壓縮程式碼的功能
- (B) 每次存檔都重新打包整個專案到 `dist/`
- (C) 存檔後只更新有變動的模組，不必重新整理整頁
- (D) 它用來把網站部署到 GitHub Pages

<details>
<summary>答案與詳解</summary>

**答案：(C)**

HMR 是**開發階段**的即時更新功能，只替換有變動的模組，通常能保留目前畫面狀態。壓縮與輸出 `dist/` 是 `npm run build` 的工作。

</details>

##### Q47. 圖片放在 `public/logo.png`，且 `base` 為 `/`，在 `index.html` 或模板中應如何引用？

- (A) `/logo.png`
- (B) `/public/logo.png`
- (C) `@/public/logo.png`
- (D) `/src/assets/logo.png`

<details>
<summary>答案與詳解</summary>

**答案：(A)**

`public/` 的檔案會原封不動複製到 `dist/` **根目錄**，所以用 `/檔名` 引用，路徑中不含 `public`。`@` 通常是 `src` 的別名，指不到 `public/`。

</details>

##### Q48. `.env` 內容如下，前端程式中 `import.meta.env` 的讀取結果何者正確？（`envPrefix` 使用預設值）

```bash
VITE_API_URL=https://example.com
SECRET_KEY=abc123
```

- (A) 兩個都讀得到
- (B) 兩個都讀不到
- (C) 只讀得到 `SECRET_KEY`
- (D) 只讀得到 `VITE_API_URL`

<details>
<summary>答案與詳解</summary>

**答案：(D)**

只有 `VITE_` 開頭的變數會暴露給前端，避免意外洩漏。反過來說，`VITE_` 變數會被打包進前端程式，**任何人都看得到**，不能放密碼或金鑰。

</details>

##### Q49. 設定如下，程式中寫 `import { APIGetUsers } from "@/api/axios.js"`，`@` 代表什麼？

```js
resolve: {
  alias: { "@": fileURLToPath(new URL("./src", import.meta.url)) },
},
```

- (A) 專案根目錄
- (B) `src/` 資料夾
- (C) `public/` 資料夾
- (D) `node_modules/` 資料夾

<details>
<summary>答案與詳解</summary>

**答案：(B)**

`resolve.alias` 把 `@` 指向 `./src`，所以實際匯入的是 `src/api/axios.js`，可避免多層 `../../../` 的相對路徑。

</details>

##### Q50. 關於 `server.proxy`，下列敘述何者正確？

- (A) 部署到 GitHub Pages 後仍會持續代理請求
- (B) 用來指定開發伺服器的埠號
- (C) 只在開發階段有效，正式環境需由後端設定 CORS 或使用反向代理
- (D) 用來設定打包輸出資料夾

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`proxy` 由 Vite **開發伺服器**轉發請求，避開瀏覽器的跨域限制。部署後只剩靜態檔案，沒有開發伺服器。埠號是 `server.port`，輸出資料夾是 `build.outDir`。

</details>

#### 答案速查表

<details>
<summary>展開全部答案</summary>

| 題號    | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  |
| ------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Q1～10  | B   | D   | A   | C   | B   | C   | A   | D   | B   | A   |
| Q11～20 | C   | D   | B   | D   | A   | C   | D   | A   | C   | B   |
| Q21～30 | D   | A   | C   | B   | D   | A   | C   | B   | D   | A   |
| Q31～40 | C   | B   | D   | A   | C   | B   | D   | A   | C   | D   |
| Q41～50 | B   | A   | C   | B   | D   | C   | A   | D   | B   | C   |

</details>

---

## 第二部分：實作題（電商網站）

### 情境與參考資料

先完成 [Vue 課前試煉](https://github.com/kentlee406/2026vue3-preview?tab=readme-ov-file) 的產品清單（基礎題），再用同一組 API 把它擴充成有購物車與結帳流程的電子商務網站（進階題）。

| 參考資料                             | 連結                                                                          |
| ------------------------------------ | ----------------------------------------------------------------------------- |
| 題目與答案 Repo（每一題各有 commit） | [kentlee406/2026vue3-preview](https://github.com/kentlee406/2026vue3-preview) |
| 基礎題完成畫面                       | [GitHub Pages](https://kentlee406.github.io/2026vue3-preview/)                |
| API 文件                             | [Swagger](https://hexschool.github.io/hexschoolliveswagger/)                  |

### 會用到的 API

網址前綴：`https://livejs-api.hexschool.io/api/livejs/v1/customer/{api_path}`

| 功能         | 方法與路徑           | Request body                                                 | 用在   |
| ------------ | -------------------- | ------------------------------------------------------------ | ------ |
| 產品列表     | `GET /products`      | 無                                                           | 基礎題 |
| 取得購物車   | `GET /carts`         | 無                                                           | 進階題 |
| 加入購物車   | `POST /carts`        | `{ data: { productId, quantity } }`                          | 進階題 |
| 修改數量     | `PATCH /carts`       | `{ data: { id, quantity } }`                                 | 進階題 |
| 刪除單一品項 | `DELETE /carts/{id}` | 無                                                           | 進階題 |
| 清空購物車   | `DELETE /carts`      | 無                                                           | 進階題 |
| 送出訂單     | `POST /orders`       | `{ data: { user: { name, tel, email, address, payment } } }` | 進階題 |

- 產品欄位：`id`、`title`、`category`、`description`、`images`、`origin_price`、`price`。
- 購物車回應：`carts`（每筆為 `{ id, quantity, product }`）、`total`、`finalTotal`。
- `POST /carts` 重複加入同一商品時，數量會被**本次的 `quantity` 覆蓋**，不是累加。
- `PATCH`、`DELETE` 的 `id` 是**購物車品項 id**，不是產品 id。
- `api_path` 要先向課程平台申請。同一個 `api_path` 的購物車是**所有訪客共用**的，僅適合練習。
- Swagger 的 `admin` 訂單 API 需要金鑰，**不可以寫進前端**，本題不使用。

### 基礎題（對應 README 第一～五題）

| 題號 | 題目                                                                                                      | 主要單元   |
| ---- | --------------------------------------------------------------------------------------------------------- | ---------- |
| 一   | 建立 Vite 專案（Vue 3 + JavaScript），專案名稱 `2026vue3-preview`，並清空範本內容                         | 08         |
| 二   | 建立串接 API 的環境變數；在 `src/api/axios.js` 集中建立 axios 實例與 API 函式，串接「客戶購物 - 產品」API | 02、05、08 |
| 三   | 在 `App.vue` 以 `li` 印出每個產品，折扣率 = 特價 ÷ 原價 × 100%（取小數點一位）                            | 03、04     |
| 四   | 新增下拉選單：全部、床架、收納、窗簾，預設全部，選擇後篩選該類別                                          | 04、07     |
| 五   | 部署至 GitHub Pages                                                                                       | 05         |

第三題的輸出格式：

> 產品類別：xxx，產品名稱：xxx，特價：???，折扣率：??.?%

### 進階題（電商網站擴充）

**限制：** 只使用第 1~8 單元的內容。頁籤切換用 `<component :is>`，不需要 Vue Router；跨元件共用資料用 ES Module 匯出 `ref` / `reactive`，不需要 `props`、`emit` 或 Pinia。第三題的輸出格式與第四題的下拉選單要保留。

#### 階段 1：專案整理（第 5、8 單元）

1. 安裝 `sass-embedded`，設定 `@` 別名、`server.port`、SCSS 全域變數、`loadEnv`。
2. 建立 `.env.development`、`.env.production`。
3. 安裝並設定 ESLint，讓 `npm run lint` 可以檢查 `.js` 與 `.vue`。

#### 階段 2：API 與共用資料（第 1、2、6、8 單元）

1. 在 `src/api/axios.js` 補上購物車與訂單的 API 函式。
2. 用 `async` / `await` + `try...catch...finally` 呼叫，要有「載入中」「失敗重試」狀態，並顯示 API 回傳的錯誤訊息。
3. 格式化函式放在 `utils/format.js`，同時練習**具名、預設、命名空間**三種匯入。
4. 在同一個檔案用 `new Promise` 寫一個 `wait(ms)`。

#### 階段 3：商品頁（第 3、4、6、7 單元）

1. 關鍵字搜尋（防抖 0.3 秒、按 Esc 清除）、價格排序；篩選區可收合。
2. 點商品開啟彈窗：圖片、描述、價格表、數量下拉；點背景或按 Esc 關閉。
3. 按「加入購物車」不可同時打開彈窗；按右鍵可收藏；按滑鼠中鍵可快速加入。收藏存到 `localStorage`。
4. 切到別的頁籤再回來，搜尋條件要保留，且游標回到搜尋框。
5. 鍵盤操作：搜尋框按 `Tab` 立即套用、`Shift + Esc` 重設條件；商品可聚焦，用 `↑` `↓` 移動、`←` `→` 切換類別、`空白鍵` / `Enter` 開啟彈窗、`Delete` 取消收藏。
6. 顯示「畫面上實際渲染的項目數」，必須在 DOM 更新後讀取。

#### 階段 4：購物車與結帳（第 2、4、6、7 單元）

1. 列出購物車、修改數量（至少 1）、刪除單筆、清空。
2. 重複加入同一商品時，數量要累加。
3. 顯示 API 回傳的 `total` 與 `finalTotal`。
4. 結帳表單：姓名、電話、Email、縣市（下拉）、地址、付款方式（單選）、同意條款（核取方塊）。
5. 必填未完成時送出鈕停用；送出用 `.then().catch().finally()`，成功後清空表單並重新取得購物車。

#### 階段 5：生命週期與版面（第 7 單元）

1. 活動橫幅有倒數計時，可開關；移除時清除計時器。
2. 在 Console 觀察橫幅的生命週期順序。
3. 「關於」頁顯示目前環境與視窗寬度，離開時移除 `resize` 監聽。
4. 網頁標題顯示購物車件數。
5. `<KeepAlive>` 用 `include` 快取商品頁與購物車，並用 `exclude` 排除「關於」頁。

#### 階段 6：部署（第 5 單元）

1. 部署前自動執行 `npm run lint` 與 `npm run build`，lint 沒通過就不部署。
2. 用 `npm run preview` 確認後，再用 `npm run deploy` 發布。

### 重點檢核表

| 單元   | 重點                                                      | 解答中的位置                                              |
| ------ | --------------------------------------------------------- | --------------------------------------------------------- |
| 01     | 參考與複製、`structuredClone`                             | `CartView.vue`                                            |
| 01     | 關注點分離                                                | `api/`（請求）、`stores/`（資料）、`views/`（畫面與事件） |
| 02     | 自訂 Promise、`.then/.catch/.finally`                     | `utils/format.js`、`CartView.vue`                         |
| 02     | `async/await`、`try...catch`                              | `stores/`                                                 |
| 02     | 具名 / 預設 / 命名空間匯入                                | `ShopView.vue`、`CartView.vue`                            |
| 03、06 | `ref`、`reactive`、一般變數、`toRefs`                     | `App.vue`、`CartView.vue`                                 |
| 04     | `{{ }}`、`v-html`、`v-bind`、`:class`、`:style`           | `ShopView.vue`、`CartView.vue`                            |
| 04     | `v-for`（陣列、物件、數字）、`v-if`、`v-show`             | `ShopView.vue`                                            |
| 04     | `v-model` 表單與修飾符                                    | `CartView.vue`                                            |
| 04     | 事件、鍵盤、滑鼠修飾符                                    | `ShopView.vue`、`CartView.vue`、`PromoBanner.vue`         |
| 05、08 | 環境變數、Axios 實例                                      | `.env*`、`api/axios.js`                                   |
| 05     | `npm run lint`、GitHub Pages 部署                         | `eslint.config.js`、`package.json`                        |
| 07     | `computed`（含 getter / setter）                          | `ShopView.vue`、`CartView.vue`                            |
| 07     | `watch`（多來源、`immediate`、`deep`、停止、`onCleanup`） | `ShopView.vue`、`CartView.vue`                            |
| 07     | `watchEffect`、`flush: "post"`                            | `App.vue`、`ShopView.vue`                                 |
| 07     | 生命週期、`<KeepAlive>`                                   | `PromoBanner.vue`、`App.vue`、`ShopView.vue`              |
| 08     | `vite.config.js`、SCSS                                    | `vite.config.js`、`assets/scss/`                          |

### 思考題

1. 這個網站中，哪些部分分別是 MVVM 的 Model、View、ViewModel？
2. `console.log("A"); wait(0).then(() => console.log("B")); console.log("C");` 的輸出順序是什麼？為什麼？
3. 購物車已有 2 件床邊桌，直接呼叫 `POST /carts` 帶 `quantity: 1` 會怎樣？
4. 為什麼 `products` 用 `ref`，結帳表單用 `reactive`？
5. 為什麼篩選結果用 `computed`，而寫入 `localStorage` 用 `watch`？
6. `.env` 沒有 commit 到 GitHub，部署後使用者就看不到 API Path 嗎？

---

## 第三部分：參考解答

> 參考解答不是唯一寫法。基礎題與進階題是同一個專案的兩個階段，進階題會覆蓋基礎題的 `App.vue`。

### A. 基礎題解答

<details>
<summary>展開第一題：建立專案</summary>

```bash
npm create vite@latest 2026vue3-preview   # 選 Vue → JavaScript
cd 2026vue3-preview
npm install
npm install axios
npm run dev
```

清空範本：刪除 `src/components/HelloWorld.vue`、`src/style.css`、`src/assets/` 內的圖片，`App.vue` 清空，`main.js` 改為：

```js
import { createApp } from "vue";
import App from "./App.vue";

createApp(App).mount("#app");
```

</details>

<details>
<summary>展開第二題：環境變數與 API</summary>

在專案根目錄建立 `.env`，並把 `.env` 加進 `.gitignore`：

```bash
VITE_API_URL=https://livejs-api.hexschool.io/api/livejs/v1/customer
VITE_API_PATH=你申請的API路徑
```

`src/api/axios.js`：

```js
import axios from "axios";

const { VITE_API_URL, VITE_API_PATH } = import.meta.env;

// 集中建立 axios 實例
const api = axios.create({
  baseURL: `${VITE_API_URL}/${VITE_API_PATH}`,
  timeout: 10000,
});

export const APIGetProducts = async () => {
  const response = await api.get("/products");
  return response.data.products;
};
```

> 💡 修改 `.env` 後要重新執行 `npm run dev`。
>
> 💡 錯誤交給呼叫端處理。若在 API 函式裡 `catch` 後只 `console.error`，函式會回傳 `undefined`，畫面上的 `products.filter` 就會出錯。

</details>

<details>
<summary>展開第三、四題：產品清單與類別篩選</summary>

`src/App.vue`：

```vue
<script setup>
import { computed, onMounted, ref } from "vue";
import { APIGetProducts } from "./api/axios.js";

const products = ref([]);
const selectedCategory = ref(""); // 空字串代表「全部」
const errorMessage = ref("");

onMounted(async () => {
  try {
    products.value = await APIGetProducts();
  } catch (error) {
    errorMessage.value = `商品載入失敗：${error.message}`;
  }
});

const filteredProducts = computed(() =>
  selectedCategory.value === ""
    ? products.value
    : products.value.filter(
        (product) => product.category === selectedCategory.value,
      ),
);

// 折扣率 = 特價 ÷ 原價 × 100%，取小數點一位
const discountRate = (product) =>
  ((product.price / product.origin_price) * 100).toFixed(1);
</script>

<template>
  <h1>產品資料</h1>
  <p v-if="errorMessage">{{ errorMessage }}</p>

  <select v-model="selectedCategory">
    <option value="">全部</option>
    <option value="床架">床架</option>
    <option value="收納">收納</option>
    <option value="窗簾">窗簾</option>
  </select>

  <ul>
    <li v-for="product in filteredProducts" :key="product.id">
      產品類別：{{ product.category }}，產品名稱：{{ product.title }}，特價：{{
        product.price
      }}，折扣率：{{ discountRate(product) }}%
    </li>
  </ul>
</template>
```

</details>

<details>
<summary>展開第五題：部署到 GitHub Pages</summary>

`vite.config.js` 的 `base` 要和 Repo 名稱一致：

```js
import vue from "@vitejs/plugin-vue";
import { defineConfig } from "vite";

export default defineConfig({
  base: "/2026vue3-preview/",
  plugins: [vue()],
});
```

```bash
npm install -D gh-pages
```

在 `package.json` 的 `scripts` 加入：

```json
"predeploy": "npm run build",
"deploy": "gh-pages -d dist"
```

1. 在 GitHub 建立 Repo `2026vue3-preview`，把原始碼推到 `main`。
2. 執行 `npm run deploy`，`dist/` 會推到 `gh-pages` 分支。
3. Repo 的 Settings → Pages → Source 選 **Deploy from a branch**，分支選 `gh-pages`。
4. 開啟 `https://帳號.github.io/2026vue3-preview/`。

</details>

### B. 進階題解答

安裝套件：

```bash
npm install -D sass-embedded eslint @eslint/js eslint-plugin-vue globals
```

專案結構：

```text
2026vue3-preview/
├─ src/
│  ├─ api/            axios.js
│  ├─ assets/scss/    _variables.scss、main.scss
│  ├─ components/     PromoBanner.vue
│  ├─ stores/         product.js、cart.js
│  ├─ utils/          format.js
│  ├─ views/          ShopView.vue、CartView.vue、AboutView.vue
│  ├─ App.vue
│  └─ main.js
├─ .env、.env.development、.env.production
├─ eslint.config.js
└─ vite.config.js
```

### 1. 環境變數、Vite 與 ESLint 設定

<details>
<summary>展開程式碼</summary>

#### `.env`

沿用基礎題的 `VITE_API_URL`、`VITE_API_PATH`，再加上：

```bash
VITE_APP_TITLE=家居選物店
```

#### `.env.development`

```bash
VITE_ENV_LABEL=開發環境
```

#### `.env.production`

```bash
VITE_ENV_LABEL=正式環境
```

#### `vite.config.js`

```js
import { fileURLToPath, URL } from "node:url";
import vue from "@vitejs/plugin-vue";
import { defineConfig, loadEnv } from "vite";

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), "");

  return {
    base: "/2026vue3-preview/",
    plugins: [vue()],
    resolve: {
      alias: { "@": fileURLToPath(new URL("./src", import.meta.url)) },
    },
    css: {
      preprocessorOptions: {
        scss: { additionalData: `@use "@/assets/scss/variables" as *;\n` },
      },
    },
    server: { port: 3000, open: true },
    build: { sourcemap: false },
    define: {
      __ENV_LABEL__: JSON.stringify(env.VITE_ENV_LABEL),
    },
  };
});
```

> 💡 這組 API 允許瀏覽器跨網域呼叫（參考頁面就是直接呼叫），所以不需要 `proxy`。

#### `eslint.config.js`

```js
import js from "@eslint/js";
import pluginVue from "eslint-plugin-vue";
import globals from "globals";

export default [
  { ignores: ["dist/**"] },
  js.configs.recommended,
  ...pluginVue.configs["flat/essential"],
  {
    languageOptions: {
      // __ENV_LABEL__ 是 vite.config.js 用 define 注入的常數
      globals: { ...globals.browser, __ENV_LABEL__: "readonly" },
    },
  },
  {
    files: ["vite.config.js"],
    languageOptions: { globals: globals.node },
  },
];
```

</details>

### 2. 樣式與進入點

<details>
<summary>展開程式碼</summary>

#### `src/assets/scss/_variables.scss`

```scss
$primary: #2f6f5e;
$danger: #c0392b;
$border: #ddd;
```

#### `src/assets/scss/main.scss`

```scss
body {
  max-width: 800px;
  margin: 0 auto;
  padding: 16px;
  font-family: system-ui, sans-serif;
}

button {
  cursor: pointer;

  &:disabled {
    cursor: not-allowed;
  }
}
```

#### `src/main.js`

```js
import { createApp } from "vue";
import App from "./App.vue";
import "@/assets/scss/main.scss";

createApp(App).mount("#app");
```

</details>

### 3. 工具、API 與共用資料

<details>
<summary>展開程式碼</summary>

#### `src/utils/format.js`

```js
// 具名匯出：一個檔案可以有多個
export function formatPrice(price) {
  return `NT$ ${Number(price).toLocaleString()}`;
}

export function discountRate(price, originPrice) {
  return `${((price / originPrice) * 100).toFixed(1)}%`;
}

// 自訂 Promise：ms 毫秒後才完成
export function wait(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

// 預設匯出：一個檔案只能有一個
export default formatPrice;
```

#### `src/api/axios.js`

```js
import axios from "axios";

const { VITE_API_URL, VITE_API_PATH } = import.meta.env;

const api = axios.create({
  baseURL: `${VITE_API_URL}/${VITE_API_PATH}`,
  timeout: 10000,
});

// 只回傳 response.data，錯誤交給呼叫端處理
const request = async (config) => (await api(config)).data;

export const APIGetProducts = async () =>
  (await request({ url: "/products" })).products;

export const APIGetCart = () => request({ url: "/carts" });

export const APIAddCart = (productId, quantity) =>
  request({
    method: "post",
    url: "/carts",
    data: { data: { productId, quantity } },
  });

export const APIUpdateCart = (id, quantity) =>
  request({ method: "patch", url: "/carts", data: { data: { id, quantity } } });

export const APIRemoveCart = (id) =>
  request({ method: "delete", url: `/carts/${id}` });

export const APIClearCart = () => request({ method: "delete", url: "/carts" });

export const APICreateOrder = (user) =>
  request({ method: "post", url: "/orders", data: { data: { user } } });

// 優先顯示後端的錯誤訊息
export const getErrorMessage = (error) =>
  error.response?.data?.message ?? error.message;
```

#### `src/stores/product.js`

```js
import { ref } from "vue";
import { APIGetProducts, getErrorMessage } from "@/api/axios.js";

// 寫在模組頂層：所有 import 的元件共用同一份資料
export const products = ref([]);
export const loading = ref(false);
export const errorMessage = ref("");

export async function loadProducts() {
  loading.value = true;
  errorMessage.value = "";
  try {
    // 整包替換，所以用 ref
    products.value = await APIGetProducts();
  } catch (error) {
    errorMessage.value = `商品載入失敗：${getErrorMessage(error)}`;
  } finally {
    loading.value = false;
  }
}
```

#### `src/stores/cart.js`

```js
import { computed, reactive, ref } from "vue";
import {
  APIAddCart,
  APIClearCart,
  APIGetCart,
  APIRemoveCart,
  APIUpdateCart,
  getErrorMessage,
} from "@/api/axios.js";

export const cart = reactive({ items: [], total: 0, finalTotal: 0 });
export const pending = ref(false);
export const cartError = ref("");

export const totalQuantity = computed(() =>
  cart.items.reduce((sum, item) => sum + item.quantity, 0),
);

// 每支購物車 API 都回傳最新購物車，共用同一套處理流程
async function run(apiCall) {
  if (pending.value) return false; // 避免連點送出多次請求
  pending.value = true;
  cartError.value = "";
  try {
    const data = await apiCall();
    // 替換 reactive 的「屬性」可以，替換整個 cart 不行
    cart.items = data.carts;
    cart.total = data.total ?? 0;
    cart.finalTotal = data.finalTotal ?? 0;
    return true;
  } catch (error) {
    cartError.value = getErrorMessage(error);
    return false;
  } finally {
    pending.value = false;
  }
}

export const loadCart = () => run(APIGetCart);

export function addToCart(productId, quantity = 1) {
  const found = cart.items.find((item) => item.product.id === productId);
  // POST 會覆蓋數量，所以要自己加上原本的數量
  return run(() => APIAddCart(productId, (found?.quantity ?? 0) + quantity));
}

export async function updateQuantity(id, quantity) {
  const ok = await run(() => APIUpdateCart(id, quantity));
  // 失敗時重新取得，讓畫面回到後端的實際數量
  if (!ok) {
    const message = cartError.value;
    await loadCart();
    cartError.value = message;
  }
}

export const removeFromCart = (id) => run(() => APIRemoveCart(id));
export const clearCart = () => run(APIClearCart);
```

</details>

### 4. 根元件與活動橫幅

<details>
<summary>展開程式碼</summary>

#### `src/App.vue`

```vue
<script setup>
import { onMounted, ref, shallowRef, watchEffect } from "vue";
import PromoBanner from "@/components/PromoBanner.vue";
import ShopView from "@/views/ShopView.vue";
import CartView from "@/views/CartView.vue";
import AboutView from "@/views/AboutView.vue";
import { loadProducts } from "@/stores/product.js";
import { loadCart, totalQuantity } from "@/stores/cart.js";

// 不會變動的資料：一般變數即可
const title = import.meta.env.VITE_APP_TITLE;
const tabs = [
  { name: "商品", component: ShopView },
  { name: "購物車", component: CartView },
  { name: "關於", component: AboutView },
];

const currentTab = shallowRef(ShopView);
const showBanner = ref(true);

// 依賴 totalQuantity，載入時就執行一次
watchEffect(() => {
  document.title = `(${totalQuantity.value}) ${title}`;
});

onMounted(() => {
  loadProducts();
  loadCart();
});
</script>

<template>
  <PromoBanner v-if="showBanner" />
  <button type="button" @click="showBanner = !showBanner">
    {{ showBanner ? "關閉" : "顯示" }}活動橫幅
  </button>

  <h1>{{ title }}</h1>

  <nav>
    <button
      v-for="tab in tabs"
      :key="tab.name"
      type="button"
      :class="['tab', { active: currentTab === tab.component }]"
      @click="currentTab = tab.component"
    >
      {{ tab.name }}
      <span v-if="tab.component === CartView">（{{ totalQuantity }}）</span>
    </button>
  </nav>

  <!-- 只寫 include 就夠了，exclude 是為了練習（兩者衝突時 exclude 生效） -->
  <KeepAlive include="ShopView,CartView" exclude="AboutView" :max="5">
    <component :is="currentTab" />
  </KeepAlive>
</template>

<style scoped lang="scss">
.tab {
  margin-right: 8px;
  padding: 8px 16px;
  border: 1px solid $border;
  background: white;

  &.active {
    background: $primary;
    color: white;
  }
}
</style>
```

#### `src/components/PromoBanner.vue`

```vue
<script setup>
import {
  onBeforeMount,
  onBeforeUnmount,
  onBeforeUpdate,
  onMounted,
  onUnmounted,
  onUpdated,
  ref,
} from "vue";

const seconds = ref(600);
const extended = ref(false);
const box = ref(null);
let timer = null; // 不顯示在畫面上，用一般變數

const extend = () => {
  seconds.value += 60;
  extended.value = true;
};

onBeforeMount(() => console.log("onBeforeMount", box.value)); // null
onMounted(() => {
  console.log("onMounted", box.value); // <div>
  timer = setInterval(() => {
    if (seconds.value > 0) seconds.value--;
  }, 1000);
});
onBeforeUpdate(() => console.log("onBeforeUpdate"));
onUpdated(() => console.log("onUpdated"));
onBeforeUnmount(() => console.log("onBeforeUnmount"));
onUnmounted(() => {
  console.log("onUnmounted");
  clearInterval(timer); // 誰建立的，誰清除
});
</script>

<template>
  <div ref="box" class="banner">
    限時活動剩下 {{ seconds }} 秒
    <!-- .once：只會觸發一次 -->
    <button type="button" :disabled="extended" @click.once="extend">
      加時 60 秒
    </button>
  </div>
</template>

<style scoped lang="scss">
.banner {
  padding: 8px;
  background: $primary;
  color: white;
}
</style>
```

</details>

### 5. 商品頁

<details>
<summary>展開程式碼</summary>

#### `src/views/ShopView.vue`

```vue
<script setup>
import {
  computed,
  nextTick,
  onActivated,
  onDeactivated,
  ref,
  watch,
  watchEffect,
} from "vue";
// 預設 + 具名一起匯入
import formatPrice, { discountRate } from "@/utils/format.js";
import {
  errorMessage,
  loadProducts,
  loading,
  products,
} from "@/stores/product.js";
import { addToCart, cartError, pending } from "@/stores/cart.js";

const categories = ["全部", "床架", "收納", "窗簾"];
const FAVORITE_KEY = "shop-favorites";

const keyword = ref("");
const debouncedKeyword = ref("");
const category = ref("全部");
const sortBy = ref("default");
const showFilters = ref(true);

const message = ref("");
const tip = ref("");
const addCount = ref(0);
const clickCount = ref(0);
const scrolled = ref(false);
const selected = ref(null); // 彈窗中的商品
const quantity = ref(1);
const favorites = ref(JSON.parse(localStorage.getItem(FAVORITE_KEY) ?? "[]"));
const searchInput = ref(null);
const listRef = ref(null);
const renderedCount = ref(0);

const filteredProducts = computed(() => {
  const text = debouncedKeyword.value.toLowerCase();
  const result = products.value.filter(
    (item) =>
      item.title.toLowerCase().includes(text) &&
      (category.value === "全部" || item.category === category.value),
  );

  if (sortBy.value === "default") return result;

  // 先複製再排序，不動到原陣列
  const direction = sortBy.value === "asc" ? 1 : -1;
  return [...result].sort((a, b) => (a.price - b.price) * direction);
});

// 物件：給彈窗的 v-for 使用
const priceTable = computed(() =>
  selected.value
    ? {
        原價: formatPrice(selected.value.origin_price),
        特價: formatPrice(selected.value.price),
        折扣率: discountRate(selected.value.price, selected.value.origin_price),
      }
    : {},
);

// 防抖：停止輸入 0.3 秒後才套用關鍵字
watch(keyword, (value, oldValue, onCleanup) => {
  const timer = setTimeout(() => {
    debouncedKeyword.value = value.trim();
  }, 300);
  onCleanup(() => clearTimeout(timer));
});

// 同時監聽多個來源
watch([category, sortBy], ([newCategory, newSort]) => {
  console.log("條件改變：", newCategory, newSort);
});

// deep 才能偵測陣列內容被 push / splice
watch(
  favorites,
  (list) => localStorage.setItem(FAVORITE_KEY, JSON.stringify(list)),
  { deep: true },
);

// flush: "post"：DOM 更新完才執行，讀到的是最新畫面
watch(
  filteredProducts,
  () => {
    renderedCount.value = listRef.value?.children.length ?? 0;
  },
  { flush: "post" },
);

// 第一次加入購物車時提示，之後停止監聽
const stop = watch(addCount, () => {
  tip.value = "提示：到「購物車」頁籤可以結帳";
  stop();
});

// 開啟彈窗時監聽 Esc；onCleanup 負責移除
watchEffect((onCleanup) => {
  if (!selected.value) return;
  const onKeydown = (event) => {
    if (event.key === "Escape") selected.value = null;
  };
  window.addEventListener("keydown", onKeydown);
  onCleanup(() => window.removeEventListener("keydown", onKeydown));
});

const open = (product) => {
  selected.value = product;
  quantity.value = 1;
};

const add = async (product, count = 1) => {
  const ok = await addToCart(product.id, count);
  if (!ok) return;
  addCount.value++;
  message.value = `已加入：${product.title}`;
};

const removeFavorite = (id) => {
  const index = favorites.value.indexOf(id);
  if (index !== -1) favorites.value.splice(index, 1);
};

const toggleFavorite = (id) => {
  if (favorites.value.includes(id)) removeFavorite(id);
  else favorites.value.push(id);
};

const clearKeyword = () => {
  keyword.value = "";
};

// 不等防抖，立刻套用關鍵字
const applyNow = () => {
  debouncedKeyword.value = keyword.value.trim();
};

const resetFilters = () => {
  keyword.value = "";
  debouncedKeyword.value = "";
  category.value = "全部";
  sortBy.value = "default";
};

// 把焦點移到清單中的第 index 個商品
const focusItem = (index) => {
  listRef.value?.children[index]?.focus();
};

// 往前或往後切換類別，頭尾相接
const stepCategory = async (step) => {
  const next =
    (categories.indexOf(category.value) + step + categories.length) %
    categories.length;
  category.value = categories[next];
  await nextTick();
  focusItem(0);
};

// KeepAlive：每次切回來都會執行
onActivated(async () => {
  await nextTick();
  searchInput.value?.focus();
});
onDeactivated(() => {
  selected.value = null;
  message.value = "";
});
</script>

<template>
  <!-- .capture：在捕獲階段先收到事件；.passive：不阻擋捲動 -->
  <section @click.capture="clickCount++" @wheel.passive="scrolled = true">
    <h2>產品資料</h2>

    <button type="button" @click="showFilters = !showFilters">篩選條件</button>

    <!-- 需要頻繁切換：v-show -->
    <div v-show="showFilters">
      <input
        ref="searchInput"
        v-model="keyword"
        placeholder="搜尋商品（Esc 清除）"
        @keyup.esc="clearKeyword"
        @keydown.shift.esc="resetFilters"
        @keydown.tab="applyNow"
      />
      <select v-model="category">
        <option v-for="item in categories" :key="item" :value="item">
          {{ item }}
        </option>
      </select>
      <select v-model="sortBy">
        <option value="default">預設排序</option>
        <option value="asc">價格低到高</option>
        <option value="desc">價格高到低</option>
      </select>
    </div>

    <p v-if="loading">載入中…</p>
    <p v-else-if="errorMessage">
      {{ errorMessage }}
      <button type="button" @click="loadProducts">重試</button>
    </p>
    <template v-else>
      <p>共 {{ filteredProducts.length }} 筆 {{ message }}</p>
      <small>畫面上實際渲染 {{ renderedCount }} 個項目</small>
      <p v-if="tip">{{ tip }}</p>
      <p v-if="cartError">{{ cartError }}</p>
      <p v-if="filteredProducts.length === 0">查無符合的商品</p>

      <!-- .self：焦點在內層按鈕時，不觸發商品項目的鍵盤事件 -->
      <ul ref="listRef">
        <li
          v-for="(product, index) in filteredProducts"
          :key="product.id"
          :class="{ favorite: favorites.includes(product.id) }"
          tabindex="0"
          @click.left="open(product)"
          @mousedown.right="toggleFavorite(product.id)"
          @contextmenu.prevent
          @mousedown.middle.prevent="add(product)"
          @keydown.enter.self="open(product)"
          @keydown.space.self.prevent="open(product)"
          @keydown.up.prevent="focusItem(index - 1)"
          @keydown.down.prevent="focusItem(index + 1)"
          @keydown.left.prevent="stepCategory(-1)"
          @keydown.right.prevent="stepCategory(1)"
          @keydown.delete="removeFavorite(product.id)"
        >
          {{ index + 1 }}. 產品類別：{{ product.category }}，產品名稱：{{
            product.title
          }}，特價：{{ product.price }}，折扣率：{{
            discountRate(product.price, product.origin_price)
          }}
          {{ favorites.includes(product.id) ? "★" : "" }}
          <!-- .stop：避免冒泡到 li 而打開彈窗 -->
          <button type="button" :disabled="pending" @click.stop="add(product)">
            加入購物車
          </button>
        </li>
      </ul>
    </template>

    <small>本頁點擊 {{ clickCount }} 次{{ scrolled ? "，已捲動" : "" }}</small>

    <!-- .self：點背景才關閉，點內容不關閉 -->
    <div v-if="selected" class="mask" @click.self="selected = null">
      <div class="modal">
        <h3 :style="{ borderBottom: '2px solid currentColor' }">
          {{ selected.title }}
        </h3>
        <img :src="selected.images" :alt="selected.title" width="240" />
        <!-- v-html 只能用在可信任的內容（自家後台資料） -->
        <div v-html="selected.description"></div>
        <ul>
          <li v-for="(value, key, index) in priceTable" :key="key">
            {{ index + 1 }}. {{ key }}：{{ value }}
          </li>
        </ul>
        <select v-model.number="quantity">
          <option v-for="n in 10" :key="n" :value="n">{{ n }}</option>
        </select>
        <button
          type="button"
          :disabled="pending"
          @click="add(selected, quantity)"
        >
          加入購物車
        </button>
        <button type="button" @click="selected = null">關閉</button>
      </div>
    </div>
  </section>
</template>

<style scoped lang="scss">
li {
  margin-bottom: 8px;
  cursor: pointer;
}

.favorite {
  color: $primary;
}

.mask {
  position: fixed;
  inset: 0;
  display: grid;
  place-items: center;
  background: rgb(0 0 0 / 50%);
}

.modal {
  max-width: 320px;
  max-height: 90vh;
  overflow: auto;
  padding: 16px;
  background: white;
}
</style>
```

</details>

### 6. 購物車與關於頁

<details>
<summary>展開程式碼</summary>

#### `src/views/CartView.vue`

```vue
<script setup>
import { computed, reactive, ref, toRaw, toRefs, watch } from "vue";
// 命名空間匯入
import * as format from "@/utils/format.js";
import { APICreateOrder, getErrorMessage } from "@/api/axios.js";
import {
  cart,
  cartError,
  clearCart,
  loadCart,
  pending,
  removeFromCart,
  totalQuantity,
  updateQuantity,
} from "@/stores/cart.js";

// 一組相關的表單欄位：reactive
const createForm = () => ({
  name: "",
  tel: "",
  email: "",
  city: "",
  street: "",
  payment: "ATM",
  agree: false,
});
const form = reactive(createForm());

// 解構 reactive 要用 toRefs 才不會失去響應式
const { name } = toRefs(form);

const sending = ref(false);
const result = ref("");
const emailHint = ref("");

// computed 的 getter / setter：電話只保留數字
const tel = computed({
  get: () => form.tel,
  set: (value) => {
    form.tel = value.replace(/\D/g, "");
  },
});

// immediate：一進頁面就先檢查一次
watch(
  () => form.email,
  (email) => {
    emailHint.value = /^\S+@\S+\.\S+$/.test(email) ? "" : "請輸入正確的 Email";
  },
  { immediate: true },
);

const canSubmit = computed(
  () =>
    cart.items.length > 0 &&
    form.name !== "" &&
    form.tel !== "" &&
    emailHint.value === "" &&
    form.city !== "" &&
    form.street !== "" &&
    form.agree &&
    !sending.value &&
    !pending.value,
);

// 用物件一次綁定多個屬性
const submitAttrs = computed(() => ({
  disabled: !canSubmit.value,
  title: canSubmit.value ? "送出訂單" : "購物車需有商品，且必填欄位要填完",
}));

const changeQuantity = (item) => {
  const quantity = Math.max(Math.floor(Number(item.quantity)) || 1, 1);
  updateQuantity(item.id, quantity);
};

const send = () => {
  if (!canSubmit.value) return;
  sending.value = true;
  result.value = "訂單處理中…";

  // 深層複製：之後修改表單，不會影響送出中的資料
  const { name, tel, email, city, street, payment } = structuredClone(
    toRaw(form),
  );
  const user = { name, tel, email, address: `${city}${street}`, payment };

  // wait：讓「處理中」至少顯示 0.8 秒，避免畫面閃爍
  Promise.all([APICreateOrder(user), format.wait(800)])
    .then(([order]) => {
      result.value = `訂單 ${order.id} 成立`;
      Object.assign(form, createForm()); // 修改內容，不重新賦值
      return loadCart();
    })
    .catch((error) => {
      result.value = getErrorMessage(error);
    })
    .finally(() => {
      sending.value = false;
    });
};
</script>

<template>
  <section>
    <h2>購物車（共 {{ totalQuantity }} 件）</h2>
    <p v-if="cartError">
      {{ cartError }}
      <button type="button" @click="loadCart">重新整理</button>
    </p>
    <p v-if="cart.items.length === 0">購物車是空的</p>

    <template v-else>
      <ul>
        <li v-for="item in cart.items" :key="item.id">
          {{ item.product.title }}／{{ format.formatPrice(item.product.price) }}
          ×
          <input
            v-model.number="item.quantity"
            type="number"
            min="1"
            :disabled="pending"
            @change="changeQuantity(item)"
          />
          <!-- 按住 Ctrl 點擊才刪除，避免誤觸 -->
          <button
            type="button"
            :disabled="pending"
            @click.ctrl.exact="removeFromCart(item.id)"
          >
            Ctrl + 點擊刪除
          </button>
        </li>
      </ul>
      <button type="button" :disabled="pending" @click="clearCart">
        清空購物車
      </button>
    </template>

    <p>原價合計：{{ format.formatPrice(cart.total) }}</p>
    <p>
      <strong>應付金額：{{ format.formatPrice(cart.finalTotal) }}</strong>
    </p>

    <h3>結帳資料</h3>
    <form @submit.prevent="send">
      <p><input v-model.trim="form.name" placeholder="收件人（必填）" /></p>
      <p><input v-model="tel" type="tel" placeholder="電話（必填）" /></p>
      <p>
        <!-- .lazy：離開欄位才同步並檢查 -->
        <input v-model.lazy.trim="form.email" placeholder="Email（必填）" />
        <small>{{ emailHint }}</small>
      </p>
      <p>
        <select v-model="form.city">
          <option disabled value="">請選擇縣市（必填）</option>
          <option value="台北市">台北市</option>
          <option value="台中市">台中市</option>
          <option value="高雄市">高雄市</option>
        </select>
        <input v-model.trim="form.street" placeholder="地址（必填）" />
      </p>
      <p>
        <label
          ><input v-model="form.payment" type="radio" value="ATM" />ATM</label
        >
        <label>
          <input v-model="form.payment" type="radio" value="信用卡" />信用卡
        </label>
      </p>
      <label
        ><input v-model="form.agree" type="checkbox" />我同意購物條款</label
      >
      <button type="submit" v-bind="submitAttrs">送出訂單</button>
    </form>

    <p v-if="name">{{ name }} 您好</p>
    <p>{{ result }}</p>
  </section>
</template>

<style scoped lang="scss">
input[type="number"] {
  width: 60px;
}

strong {
  color: $danger;
}
</style>
```

#### `src/views/AboutView.vue`

```vue
<script setup>
import { onMounted, onUnmounted, ref } from "vue";

const envLabel = __ENV_LABEL__; // vite.config.js 的 define
const mode = import.meta.env.MODE;
const width = ref(window.innerWidth);
const updateWidth = () => {
  width.value = window.innerWidth;
};

onMounted(() => window.addEventListener("resize", updateWidth));
onUnmounted(() => window.removeEventListener("resize", updateWidth));
</script>

<template>
  <section>
    <h2>關於本站</h2>
    <p>目前環境：{{ envLabel }}（{{ mode }}）</p>
    <p>視窗寬度：{{ width }} px</p>
  </section>
</template>
```

</details>

### 7. 檢查與部署

<details>
<summary>展開設定與步驟</summary>

在基礎題第五題的基礎上，把 `package.json` 的 `scripts` 改為：

```json
"dev": "vite",
"build": "vite build",
"preview": "vite preview",
"lint": "eslint .",
"predeploy": "npm run lint && npm run build",
"deploy": "gh-pages -d dist"
```

```bash
npm run lint
npm run build
npm run preview
npm run deploy   # lint 沒通過就中止，不會部署
```

> ⚠️ `.env` 不會 commit，但部署是在自己電腦打包，所以本機要有 `.env`。若改用 GitHub Actions 打包，需另外把變數設定在 Repo 的 Settings → Secrets and variables。

</details>

### 8. 思考題參考答案

<details>
<summary>展開答案</summary>

1. **Model**：`stores/` 裡的商品與購物車資料。**View**：各元件的 `<template>`。**ViewModel**：Vue 的響應式系統與 `v-model`、事件綁定，負責讓兩邊同步。
2. `A` → `C` → `B`。`A`、`C` 是同步程式；即使延遲是 0 毫秒，`.then` 的回呼也要等 Call Stack 清空後才會執行。
3. 數量會變成 **1**，不是 3。所以 `addToCart` 要先找出原本的數量再相加。
4. `products` 會被 API 結果**整包替換**，`ref` 可以直接換 `.value`；表單是一組固定欄位，用 `reactive` 不必寫 `.value`。重設時用 `Object.assign` 修改內容。
5. 篩選是「由資料算出新資料」→ `computed`；寫入 `localStorage` 是「資料改變後做一件事（副作用）」→ `watch`。
6. **看得到**。所有 `VITE_` 變數都會打包進前端程式，瀏覽器的 Network 面板也看得到請求網址，**不能放密碼或金鑰**。

</details>

### 驗收方式

| 操作                       | 預期結果                                                            |
| -------------------------- | ------------------------------------------------------------------- |
| 開啟首頁                   | 顯示 8 筆商品，Antony 床邊桌折扣率為 `59.1%`（以 API 目前資料為準） |
| 類別選「床架」             | 剩 5 筆                                                             |
| 同一商品加入兩次           | 購物車該品項數量為 2                                                |
| 重新整理                   | 購物車與收藏仍在                                                    |
| 搜尋後切到購物車再切回     | 搜尋條件仍在，游標在搜尋框                                          |
| 必填欄位未填完             | 送出鈕停用                                                          |
| 正常送出訂單               | 顯示訂單編號，購物車清空                                            |
| 關閉活動橫幅               | Console 出現 `onBeforeUnmount`、`onUnmounted`                       |
| 聚焦商品後按 `↓`、`空白鍵` | 焦點移到下一筆並開啟彈窗                                            |
| 聚焦商品後按 `→`           | 類別切到下一個，焦點在第一筆                                        |
| 搜尋框按 `Shift + Esc`     | 全部篩選條件重設                                                    |
| 改變篩選條件               | 「實際渲染」數字與筆數一致                                          |
| 執行 `npm run lint`        | 沒有任何錯誤                                                        |

---

[🏠 回到首頁](../README.md)
