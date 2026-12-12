[🏠 回到首頁](../../README.md)

# 01-從 JavaScript 到 Vue 3-關注點分離

> 本堂重點：用 **ESModule** 拆分程式碼，體驗 Vue 的**宣告式渲染**與**關注點分離**，並補齊後續一定會用到的 **JavaScript 必學語法**。

## 1.1 ESModule

### 1. ESModule 的起源、意義與目的

**起源：沒有模組的年代**

早期 JavaScript 只是用來做簡單網頁互動，語言本身**沒有模組機制**。多個 `<script>` 檔案載入後，所有變數與函式都掛在同一個**全域作用域（`window`）**，彼此容易衝突：

```html
<script src="a.js"></script> <!-- var total = 10; -->
<script src="b.js"></script> <!-- var total = 99;  ← 覆蓋了 a.js 的 total -->
```

而且檔案之間的依賴關係全靠**載入順序**，順序一錯就壞掉。為了解決，社群發展出各種自製方案：

| 時期       | 方案                                   | 說明                                         |
| ---------- | -------------------------------------- | -------------------------------------------- |
| 早期       | IIFE（立即執行函式）、命名空間物件     | 用函式作用域包起來，避免污染全域             |
| 約 2009 年 | **CommonJS**（`require` / `module.exports`） | Node.js 採用，同步載入，適合伺服器端 |
| 約 2011 年 | **AMD**（RequireJS）                   | 非同步載入，為瀏覽器設計                     |
| 2015 年    | **ES Module（ES6 / ES2015）**          | **語言官方標準**，`import` / `export`        |

> 💡 CommonJS、AMD 都是「社群約定」，不是語言本身的功能；ESM 則是 ECMAScript 規格正式納入的模組系統，現在瀏覽器與 Node.js 都原生支援。

**意義**

ESModule 是 JavaScript **官方標準的模組系統**：每個檔案就是一個**模組**，擁有**自己的作用域**。模組裡的變數、函式預設**不會**暴露出去，必須用 `export` 明確匯出、用 `import` 明確匯入。

**目的**

| 目的           | 說明                                                         |
| -------------- | ------------------------------------------------------------ |
| 避免全域污染   | 每個模組有獨立作用域，不同檔案可使用相同的變數名稱而不衝突   |
| 明確的依賴關係 | 由 `import` 宣告需要什麼，不再依賴 `<script>` 的載入順序     |
| 重複使用       | 同一個模組可被多個檔案匯入使用                               |
| 方便管理       | 每個檔案職責單一，程式碼更好找、更好修改                     |
| 統一標準       | 瀏覽器、Node.js 與打包工具（如 Vite）都採用同一套語法        |

補充特性：

- 模組預設啟用**嚴格模式**（strict mode）。
- 同一個模組無論被匯入幾次，只會**執行一次**。
- 瀏覽器用 `type="module"` 載入，且預設是**延後（defer）執行**。
- 在 HTML 用 `file://` 直接開啟模組可能因跨來源限制而失敗，需使用 Live Server 等本機伺服器。

### 2. 為什麼需要 ESModule？

當程式碼越來越多，全部塞在同一個檔案會難以管理。**ESModule（ESM）** 讓我們把程式碼拆成不同檔案，需要時再匯入使用。

| 好處     | 說明                         |
| -------- | ---------------------------- |
| 方便管理 | 程式碼更好找、更好修改       |
| 重複使用 | 同一個模組可在不同檔案中使用 |
| 職責清楚 | 每個檔案只負責一個功能       |

ESModule 靠兩個關鍵字運作：

| 關鍵字   | 作用                                 |
| -------- | ------------------------------------ |
| `export` | 把變數、函式等資料**匯出**給其他檔案 |
| `import` | 從其他檔案**匯入**需要的資料         |

### 3. HTML 如何使用 ESM

在 HTML 用 `<script>` 引入 JavaScript 時，預設是**一般腳本（Classic Script）**，不能使用 `import` / `export`。要使用 ESM，必須加上 `type="module"`。

```html
<!-- 一般 JavaScript -->
<script src="./main.js"></script>

<!-- 使用 ESModule -->
<script type="module" src="./main.js"></script>
```

> ⚠️ 忘了加 `type="module"`，瀏覽器會在 `import` 那一行報錯。

### 4. 具名匯出（Named Export）

同一個檔案可以匯出**多個**資料，匯入時要用 `{}` 並指定名稱。

```js
// math.js
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}
```

```js
// main.js
import { add, subtract } from './math.js';

console.log(add(10, 5)); // 15
console.log(subtract(10, 5)); // 5
```

特色：

- 同一個檔案可以匯出多個資料。
- 匯入時需要使用 `{}`。
- 匯入名稱必須與匯出名稱**一致**，也可以用 `as` 重新命名（例如 `import { add as plus } from './math.js'`）。

### 5. 預設匯出（Default Export）

使用 `export default`，**每個檔案只能有一個**。

```js
// greet.js
export default function greet(name) {
  return `Hello, ${name}!`;
}
```

```js
// main.js
import sayHello from './greet.js'; // 不用 {}，名稱可自己取

console.log(sayHello('小明')); // Hello, 小明!
```

即使原本函式叫 `greet`，匯入時也可以命名為 `sayHello`。

### 6. 命名空間匯入（Namespace Import）

使用 `import * as 名稱 from '模組'`，把一個模組**所有的匯出**一次收進**單一物件**，之後用 `名稱.成員` 存取。

```js
// math.js
export const PI = 3.14;

export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export default function multiply(a, b) {
  return a * b;
}
```

```js
// main.js
import * as math from './math.js';

console.log(math.PI); // 3.14
console.log(math.add(10, 5)); // 15
console.log(math.subtract(10, 5)); // 5
console.log(math.default(3, 4)); // 12，預設匯出會放在 default 這個屬性
```

重點：

- `math` 是「**模組命名空間物件**」，包含該模組所有**具名匯出**，預設匯出則在 `default` 屬性。
- 名稱（`math`）可自己取，用 `as` 命名。
- 這個物件是**唯讀**的，不能新增、修改或刪除其中的成員。
- 用 `math.` 當前綴，能清楚看出函式來自哪個模組，也避免與其他模組的**同名成員衝突**。

**什麼時候適合用？**

| 情境                                         | 範例                                                               |
| -------------------------------------------- | ------------------------------------------------------------------ |
| 兩個模組有同名的匯出，想區分來源             | `import * as mathA from './a.js'`、`import * as mathB from './b.js'` |
| 模組匯出很多成員，不想寫一長串 `{ ... }`     | `import * as utils from './utils.js'`                              |
| 想讓程式碼一眼看出成員來自哪個模組           | `utils.formatDate()`                                               |

**三種匯入寫法比較**

| 寫法                          | 取得內容                 | 使用方式            |
| ----------------------------- | ------------------------ | ------------------- |
| `import { add } from './math.js'` | 指定的具名匯出       | `add(1, 2)`         |
| `import multiply from './math.js'` | 預設匯出            | `multiply(3, 4)`    |
| `import * as math from './math.js'` | 全部匯出（物件）   | `math.add(1, 2)`    |

> 💡 也可以同時匯入預設與具名：`import multiply, { add } from './math.js'`。
>
> ⚠️ 命名空間匯入在使用打包工具（如 Vite）時，若只用到其中少數成員，仍可能被 Tree Shaking 處理，但**明確寫出 `{ add }`** 通常更容易讓人看出實際用了什麼；成員少時優先用具名匯入。

### 7. 兩種匯出方式比較

| 比較項目     | 具名匯出                   | 預設匯出                 |
| ------------ | -------------------------- | ------------------------ |
| 匯出語法     | `export`                   | `export default`         |
| 匯出數量     | 可以有多個                 | 只能有一個               |
| 匯入方式     | `import { add }`           | `import add`             |
| 匯入名稱     | 預設需相同                 | 可以自行命名             |
| 常見使用情境 | 工具函式、共用方法、常數   | 單一元件、模組的主要功能 |

> 💡 口訣：**Named Export 用 `{ }`，Default Export 不用 `{ }`**。

### 8. ESModule 與 Vue 有什麼關係？

Vue 專案中也大量使用 ESM：從 `vue` 匯入功能、匯入自己寫的元件、匯入共用邏輯（Composables）。

```vue
<script setup>
import { ref } from 'vue'; // 匯入 Vue 提供的功能
import ProductCard from './components/ProductCard.vue'; // 匯入自己的元件
</script>
```

```
src/
├─ components/
│  └─ ProductCard.vue
├─ composables/
│  └─ useCart.js
└─ App.vue
```

所以 ESModule 不只是 JavaScript 基礎，也是學 Vue 的重要基礎。

## 1.2 宣告式渲染與關注點分離

### 1. 傳統 JavaScript 的問題

用原生 JavaScript 時，要顯示資料得先用 `document.querySelector()` 找到元素，再手動改內容。功能一多，**每次資料改變都得自己處理畫面更新**，程式碼就難以維護。

Vue 提供**宣告式渲染（Declarative Rendering）**：我們只描述「畫面應該顯示什麼資料」，渲染工作交給 Vue。

| 比較     | 傳統 JavaScript                | Vue                          |
| -------- | ------------------------------ | ---------------------------- |
| 做法     | 找元素 → 改內容 → 更新畫面     | 描述資料與模板，Vue 負責渲染 |
| 常見困擾 | 手動操作 DOM、資料變了要重新更新、功能多了難維護 | 不用手動操作 DOM、資料與畫面容易同步 |
| 思維     | 告訴瀏覽器「**怎麼改**畫面」   | 告訴 Vue「**要顯示什麼**資料」 |

> 💡 比喻：傳統 JavaScript 像**自己開車**，每一步路線都要自己規劃；前端框架像**叫 Uber**，只要說出目的地，剩下交給系統處理。

### 2. Vue 如何將資料顯示在畫面上？

範例：每秒加一的計數器。

**原生 JavaScript 寫法**

```html
<p>Count 當前值：<span id="count"></span></p>

<script>
  // 資料
  let count = 0;

  // 畫面元素
  const countElement = document.querySelector('#count');

  // 啟動計時器，每秒更新資料，再呼叫 render() 更新畫面
  function startCounter() {
    setInterval(() => {
      count++;
      render();
    }, 1000);
  }

  // 將資料渲染到畫面上
  function render() {
    countElement.textContent = count;
  }

  // 初始化程序
  function init() {
    render();
    startCounter();
  }

  init();
</script>
```

重點：每次 `count++` 之後，都要自己呼叫 `render()`。

**Vue 寫法（CDN）**

```html
<div id="app">
  <p>Count 當前值：<span>{{ count }}</span></p>
</div>

<script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>

<script>
  const { createApp, ref } = Vue;

  const app = createApp({
    setup() {
      // 響應式資料
      const count = ref(0);

      // 每秒更新資料，Vue 會自動更新使用這筆資料的畫面
      setInterval(() => {
        count.value++;
      }, 1000);

      // 將資料提供給模板使用
      return {
        count,
      };
    },
  });

  // 將 Vue 應用程式掛載到 #app
  app.mount('#app');
</script>
```

> 💡 CDN（Content Delivery Network）是把檔案放在網路上讓大家直接引用的服務。用 CDN 引入 Vue，不需要安裝任何工具就能快速體驗。

程式碼說明：

| 程式碼                    | 說明                                                                     |
| ------------------------- | ------------------------------------------------------------------------ |
| `<script src="...">`      | 透過 CDN 引入 Vue 3，可直接在 HTML 使用 Vue                              |
| `createApp()`             | 建立一個 Vue 應用程式，並在裡面定義資料與邏輯                            |
| `setup()`                 | 撰寫資料與邏輯（變數、物件、函式），透過 `return` 讓模板使用這些資料     |
| `ref(0)`                  | 建立**響應式資料**，資料改變時畫面自動更新                               |
| `count.value++`           | 在 `<script>` 中讀寫 `ref` 要用 `.value`；模板中直接寫 `count`           |
| `mount('#app')`           | 把 Vue 應用程式掛載到 `id="app"` 的元素，讓 Vue 接管這個區域             |
| `{{ }}`                   | 模板語法，可放變數或簡單的 JavaScript 表達式，Vue 會把結果顯示在畫面上   |

> 兩種寫法的畫面結果相同，差別在於：Vue 版**只需要改資料**，不需要呼叫 `render()`。

### 3. 關注點分離（Separation of Concerns）

Vue 範例把 JavaScript 的資料與邏輯放在 `<script setup>`，畫面的 HTML 結構放在 `<template>`。這種**將不同職責區分開來**的方式，就是關注點分離。

| 部分       | 負責什麼                 | 計數器範例                   |
| ---------- | ------------------------ | ---------------------------- |
| 資料 Data  | 保存目前的狀態           | `count`                      |
| 邏輯 Logic | 定義資料如何改變         | 每秒讓 `count` 加一          |
| 畫面 View  | 描述資料如何呈現         | `{{ count }}` 顯示目前的數字 |

- 資料與邏輯寫在 `<script setup>`，畫面寫在 `<template>`。
- 修改 `count.value`，Vue 負責更新畫面，**不需要手動操作 DOM**。

> 💡 關注點分離看的是**職責**，不只是拆成不同檔案。

### 4. Vue 常見指令與響應式處理

用「購物清單」體驗常見指令與 `ref()` 的響應式效果。

```html
<!doctype html>
<html lang="zh-TW">
  <head>
    <meta charset="UTF-8" />
    <title>Vue 3 購物清單</title>
  </head>
  <body>
    <div id="app">
      <h2>購物清單</h2>

      <button v-on:click="showList = !showList">切換清單</button>

      <ul v-if="showList">
        <li v-for="item in products" v-bind:key="item.id">
          <img v-bind:src="item.image" v-bind:alt="item.name" width="100" />
          {{ item.name }} - {{ item.price }} 元
          <button v-on:click="total += item.price">加入</button>
        </li>
      </ul>

      <p v-else>清單已隱藏</p>

      <h3>總金額：{{ total }} 元</h3>
    </div>

    <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>

    <script>
      const { createApp, ref } = Vue;

      createApp({
        setup() {
          const products = ref([
            { id: 1, name: "蘋果", price: 30, image: "https://picsum.photos/seed/apple/100/100" },
            { id: 2, name: "香蕉", price: 20, image: "https://picsum.photos/seed/banana/100/100" },
            { id: 3, name: "橘子", price: 25, image: "https://picsum.photos/seed/orange/100/100" },
          ]);

          const total = ref(0);
          const showList = ref(true);

          return { products, total, showList };
        },
      }).mount("#app");
    </script>
  </body>
</html>
```

| 指令                | 作用                                                         |
| ------------------- | ------------------------------------------------------------ |
| `v-for`             | 根據陣列資料產生清單                                         |
| `v-bind`（簡寫 `:`）| 把資料綁定到 HTML 屬性（如 `src`、`alt`、`key`）；`key` 協助 Vue 識別清單項目 |
| `v-on`（簡寫 `@`）  | 監聽事件，例如按鈕的點擊                                     |
| `v-if` / `v-else`   | 根據條件切換要顯示的內容                                     |

點擊「加入」時，`total` 改變，Vue **自動更新**畫面上的總金額，不用手動操作 DOM。這就是 Vue 的核心概念：**資料驅動畫面（Data-Driven UI）**。

> 💡 這個階段先觀察「資料與畫面之間的關係」，各指令與 `ref()` 的詳細用法後續章節會逐一介紹。

## 1.3 JavaScript 必學語法

這些寫法在後續的 Vue 3、Vite 開發中都會經常遇到。

### 1. 常見的簡潔寫法

#### 物件屬性縮寫

變數名稱與物件屬性名稱**相同**時，可以省略重複的部分。

```js
const name = '小明';
const age = 18;

// 原本寫法
const person = { name: name, age: age };

// 縮寫
const person2 = { name, age };
```

若屬性名稱和變數名稱**不同**，就不能直接縮寫：

```js
const name = '小明';

const person = {
  userName: name,
};
```

#### 物件方法縮寫

物件中值為函式的屬性稱為「方法」，定義時可省略 `: function`。

```js
// 原本寫法
const person = {
  sayHello: function () {
    console.log('Hello');
  },
};

// 縮寫形式
const person2 = {
  sayHello() {
    console.log('Hello');
  },
};
```

`person.sayHello()` 與 `person2.sayHello()` 都會印出 `Hello`。

> 💡 與 Vue 的關係：`setup()` 與 `return { count }` 就是這兩種縮寫；之後在 Options API 的 `methods` 中也會常看到方法縮寫。

#### 運算指定縮寫

```js
let count = 10;

count = count + 5; // 原本寫法
count += 5;        // 縮寫，結果相同

count -= 2; // 減
count *= 2; // 乘
count /= 2; // 除
```

只想增加或減少 `1`，可用 `++` 與 `--`：

```js
let count = 10;

count++; // 11
count--; // 10
```

這些寫法在製作計數器、購物車數量時會經常使用（例如本堂的 `count.value++`、`total += item.price`）。

### 2. 其他常用語法

#### 展開語法（Spread Syntax）

使用 `...`，可以把陣列的元素展開，也能把物件的屬性複製到另一個物件。

```js
// 陣列
const numbers = [1, 2, 3];
const newNumbers = [...numbers, 4, 5];
console.log(newNumbers); // [1, 2, 3, 4, 5]

// 物件
const person = { name: '小明', age: 18 };
const newPerson = { ...person, age: 20 };
console.log(newPerson); // { name: '小明', age: 20 }
```

這樣可以建立新的陣列或物件，不需要直接修改原本的資料。

> ⚠️ 展開語法只做到**淺層複製（Shallow Copy）**。資料中若還有巢狀物件，內部物件仍可能共用參照。

#### 解構賦值（Destructuring）

一次把物件或陣列中的資料取出來。

```js
const person = { name: '小明', age: 18 };

// 原本寫法
const name1 = person.name;
const age1 = person.age;

// 解構賦值
const { name, age } = person;
console.log(name); // 小明
console.log(age); // 18
```

陣列也可以解構（依**順序**取值）：

```js
const colors = ['red', 'green', 'blue'];
const [first, second] = colors;

console.log(first); // red
console.log(second); // green
```

**重新命名**：用 `:` 指定新的變數名稱，不會改變原物件。

```js
const { name: userName, age } = person;

console.log(userName); // 小明
console.log(age); // 18
```

**設定預設值**：物件中沒有該屬性時使用。

```js
const person = { name: '小明' };

const { name, age = 18 } = person;
console.log(age); // 18
```

> ⚠️ 只有取得的值是 `undefined` 時才會使用預設值；如果是 `null`，**不會**套用預設值。

#### 樣板字面值（Template Literals）

過去用 `+` 串接字串；ES6 之後可用**反引號（Backtick）** 搭配 `${}`。

```js
const name = '小明';
const age = 18;

// 傳統寫法
const message1 = '我是' + name + '，今年' + age + '歲';

// 樣板字面值
const message2 = `我是${name}，今年${age}歲`;
```

`${}` 裡可以放**表達式**（會產生結果值的程式碼）：

```js
const price = 100;
const quantity = 3;

console.log(`總金額：${price * quantity}元`); // 總金額：300元
```

也支援**多行字串**，不需要 `\n`：

```js
const html = `
  <ul>
    <li>蘋果</li>
    <li>香蕉</li>
    <li>橘子</li>
  </ul>
`;
```

> ⚠️ 這裡的 `html` 仍然只是**字串**，不是真正的 HTML 元素；要顯示在網頁上，還需要透過 DOM API 解析並插入頁面。

#### 三元運算子（Ternary Operator）

只想根據條件取得不同的值時，用三元運算子比 `if...else` 簡潔。

```js
const age = 18;

// if...else
let message;
if (age >= 18) {
  message = '已成年';
} else {
  message = '未成年';
}

// 三元運算子
const message2 = age >= 18 ? '已成年' : '未成年';
```

基本語法：

```
條件 ? 條件成立時的值 : 條件不成立時的值
```

- 條件成立（Truthy）：取得 `?` 後面的值。
- 條件不成立（Falsy）：取得 `:` 後面的值。

```js
const isLoggedIn = false;
const message = isLoggedIn ? '歡迎回來' : '請先登入';
console.log(message); // 請先登入
```

三元運算子是一種**表達式（Expression）**，可以直接賦值給變數，也能放進 Vue 的 `{{ }}`。

> ⚠️ 適合簡單的條件判斷；條件太複雜時，用 `if...else` 比較容易閱讀。

#### 可選串連運算子（Optional Chaining）

從 API 取得資料時，不一定每個欄位都有值。

```js
const user = { name: '小明' };

console.log(user.address.city);
// TypeError：address 不存在，讀取它的 city 會發生錯誤

console.log(user.address?.city);
// undefined：不會報錯
```

當 `address` 是 `null` 或 `undefined` 時，JavaScript 不會繼續讀取 `city`，而是直接回傳 `undefined`，避免錯誤。處理 API 回傳資料（資料可能還沒載入完成、或部分欄位沒提供）時很實用。

### 3. 陣列方法：forEach

`forEach()` 用來**逐一取得陣列中的元素**，並對每個元素執行指定的操作。

```js
const fruits = ['蘋果', '香蕉', '橘子'];

fruits.forEach((fruit) => {
  console.log(fruit);
});

// 蘋果
// 香蕉
// 橘子
```

`fruit` 代表每次取得的元素，`forEach()` 會依序執行我們提供的函式，直到走訪完所有元素（陣列有幾個元素，callback 就執行幾次，順序依索引 0 → 1 → 2）。

也可以取得**索引（Index）**：

```js
fruits.forEach((fruit, index) => {
  console.log(index, fruit);
});

// 0 蘋果
// 1 香蕉
// 2 橘子
```

> ⚠️ `forEach()` **不會回傳新陣列**，固定回傳 `undefined`。

```js
const numbers = [1, 2, 3];

const result = numbers.forEach((number) => {
  return number * 2;
});

console.log(result); // undefined
```

> 💡 需要「轉換成新陣列」時，是用 `map()` 等進階陣列方法，不是 `forEach()`。

#### 物件也想使用 forEach 怎麼辦？

`forEach()` 是**陣列專屬**的方法，一般物件無法直接使用。

```js
const user = { name: '小明', age: 18, city: '台北' };

// 錯誤：物件沒有 forEach 方法
user.forEach((value) => {
  console.log(value);
});
```

解法：先用 `Object.keys()` 或 `Object.values()` 把物件的 key 或 value 轉成**陣列**，再搭配 `forEach()`。

| 方法               | 回傳內容                     | 範例結果                         |
| ------------------ | ---------------------------- | -------------------------------- |
| `Object.keys()`    | 所有屬性名稱（key）的陣列    | `['name', 'age', 'city']`        |
| `Object.values()`  | 所有屬性值（value）的陣列    | `['小明', 18, '台北']`           |
| `Object.entries()` | 同時取得 key 與 value 的陣列 | `[['name', '小明'], ['age', 18], ['city', '台北']]` |

```js
// 取得屬性名稱
Object.keys(user).forEach((key) => {
  console.log(key, user[key]); // name 小明 / age 18 / city 台北
});

// 取得屬性值
Object.values(user).forEach((value) => {
  console.log(value); // 小明 / 18 / 台北
});

// 同時取得 key 與 value
Object.entries(user).forEach(([key, value]) => {
  console.log(key, value);
});
```

#### 常見陷阱：forEach 不會等待非同步操作

`forEach()` 本身是同步執行。callback 雖然可以寫成 `async`，但 `forEach()` **不會等待**它完成，會直接繼續執行後面的程式碼。

```js
const numbers = [1, 2, 3];

numbers.forEach(async (number) => {
  await new Promise((resolve) => {
    setTimeout(resolve, 1000);
  });

  console.log(number);
});

console.log('執行結束');
```

執行結果：

```
執行結束
1
2
3
```

`forEach` 只負責把 callback 依序呼叫出去，不等待 callback 裡的 `await` 完成。

> 💡 若希望在迴圈中**等待**非同步操作完成，可改用 `for...of` 搭配 `await`。

```js
for (const number of numbers) {
  await new Promise((resolve) => setTimeout(resolve, 1000));
  console.log(number);
}
```

## 1.4 第一堂課主線任務與預習

- **主線任務**：請至六角學院課程頁面查看本堂主線任務說明並完成。
- **下堂課預習**：觀看錄影課程「API 串接說明」，**至少申請完 API Path**。

---

## 本章重點

1. **ESModule** 用 `export` / `import` 拆分程式碼；HTML 要加 `type="module"`；**具名匯出用 `{ }`、可多個**，**預設匯出不用 `{ }`、每檔只能一個**。
2. **宣告式渲染**：只描述「畫面要顯示什麼資料」，渲染交給 Vue，不再手動 `querySelector` 改 DOM。
3. **關注點分離**看的是職責：資料與邏輯在 `<script setup>`，畫面在 `<template>`；改資料，Vue 負責更新畫面（**資料驅動畫面**）。
4. Vue 基本流程：引入 Vue → `createApp()` → `setup()` 用 `ref()` 宣告資料並 `return` → `mount('#app')` → 模板用 `{{ }}` 顯示。
5. 初步認識指令：`v-for`、`v-bind`（`:`）、`v-on`（`@`）、`v-if` / `v-else`。
6. 必學語法：物件屬性／方法縮寫、運算指定縮寫、展開語法（淺層複製）、解構賦值（預設值只對 `undefined` 生效）、樣板字面值、三元運算子、可選串連 `?.`。
7. `forEach()` 只用於逐一處理、回傳 `undefined`；物件需先用 `Object.keys/values/entries` 轉陣列；`forEach` **不會等待**非同步操作。
