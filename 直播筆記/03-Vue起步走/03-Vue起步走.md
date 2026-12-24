[🏠 回到首頁](../../README.md)

# 03-Vue 起步走

> 本堂重點：先釐清 JavaScript 的**原始型別、物件參考與淺／深拷貝**，再學 Vue 3 的 **`ref()` / `reactive()`**、**常用指令的五種用途**（並實作 TodoList），最後認識 **`computed()` 與 `watch()`** 的差異。

## 3.1 JavaScript 型別與物件拷貝

### 1. 原始型別與物件型別

JavaScript 的資料型別分成兩大類：

| 類型                          | 包含                                                                 |
| ----------------------------- | -------------------------------------------------------------------- |
| 原始型別（Primitive Type）    | 共 **7 種**：`String`、`Number`、`Boolean`、`Undefined`、`Null`、`BigInt`、`Symbol` |
| 物件型別（Object Type）       | 一般物件 `Object`、陣列 `Array`、函式 `Function`、日期 `Date`、正規表達式 `RegExp`、`Map`、`Set` 等 |

**判斷型別的方法與注意事項**

```js
console.log(typeof 'Hello'); // string
console.log(typeof 123);     // number
console.log(typeof true);    // boolean
console.log(typeof {});      // object
console.log(typeof []);      // object
console.log(typeof null);    // object（歷史遺留問題）
```

- 函式會被判斷為 `function`；`null` 會被判斷為 `object`；**陣列和一般物件也都回傳 `object`**，所以光靠 `typeof` 有時無法準確區分。
- 想更精確區分，可用 `Object.prototype.toString.call()`：

```js
console.log(Object.prototype.toString.call({}));   // [object Object]
console.log(Object.prototype.toString.call([]));   // [object Array]
console.log(Object.prototype.toString.call(null)); // [object Null]
```

- 實務上若只是判斷是不是陣列，直接用 **`Array.isArray()`** 更簡單、更好讀。

**兩者最大的差異：賦值時發生什麼事**

| 類型     | 變數儲存的是 | 賦值給另一個變數時           | 結果                     |
| -------- | ------------ | ---------------------------- | ------------------------ |
| 原始型別 | **值本身**   | **複製該值**                 | 彼此不受影響             |
| 物件型別 | **參考值**（位址） | 複製**參考值**         | 兩個變數**指向同一個物件** |

```js
// 原始型別：複製值
let antonioAge = 25;
let newAge = antonioAge;

newAge = 30;

console.log(antonioAge); // 25
console.log(newAge);     // 30
```

```js
// 物件型別：複製參考，指向同一個物件
const antonio = {
  name: 'Antonio',
  age: 25,
};

const friend = antonio;

friend.age = 30;

console.log(antonio.age); // 30
console.log(friend.age);  // 30
```

函式傳參也一樣，傳入的是參考，因此在函式內修改屬性會影響原本的物件：

```js
const antonio = {
  name: 'Antonio',
  age: 25,
};

function updateAge(person) {
  person.age = 30;
}

updateAge(antonio); // 傳入的 antonio 與 person 參考來源相同

console.log(antonio.age); // 30
```

> 💡 實務上常需要「修改資料，但不影響原本的物件」，這時就要用**拷貝（Copy）**建立一份新的物件。依複製的深度分成淺拷貝與深拷貝。

### 2. 淺拷貝（Shallow Copy）

**只複製第一層屬性**。若屬性裡面還有巢狀物件，不會繼續複製，而是保留對原本巢狀物件的**參考**，所以修改巢狀物件的屬性，仍可能影響原本的資料。

**最常用：展開運算子（`...`）**

```js
const antonio = {
  name: 'Antonio',
  age: 25,
};

const friend = { ...antonio };

friend.age = 30;

console.log(antonio.age); // 25
console.log(friend.age);  // 30
```

但有巢狀物件時，複製後仍然**共用**裡面的物件：

```js
const antonio = {
  name: 'Antonio',
  address: {
    city: 'Taichung',
  },
};

const friend = { ...antonio };

friend.address.city = 'Taipei';

console.log(antonio.address.city); // Taipei（被影響了！）
console.log(friend.address.city);  // Taipei
```

**進階補充：其他淺拷貝方式**

```js
// Object.assign()：把屬性複製到目標物件，{} 代表新的空物件
const antonio = { name: 'Antonio', age: 25 };
const friend = Object.assign({}, antonio);

friend.age = 30;
console.log(antonio.age); // 25
console.log(friend.age);  // 30
```

```js
// Array.slice()：不帶參數可複製整個陣列
const numbers = [1, 2, 3];
const copyNumbers = numbers.slice();

copyNumbers[0] = 100;
console.log(numbers);     // [1, 2, 3]
console.log(copyNumbers); // [100, 2, 3]
```

### 3. 深拷貝（Deep Copy）

**不只複製第一層，還會繼續複製內部的巢狀物件**，複製出來的物件擁有獨立的資料，修改它不會影響原本的物件。

**最常用：`structuredClone()`**

```js
const antonio = {
  name: 'Antonio',
  address: {
    city: 'Taichung',
  },
};

const friend = structuredClone(antonio);

friend.address.city = 'Taipei';

console.log(antonio.address.city); // Taichung
console.log(friend.address.city);  // Taipei
```

> ⚠️ `structuredClone()` **不能複製函式**（會拋出錯誤）。

**進階補充：`JSON.parse(JSON.stringify())`**

先把物件轉成 JSON 字串，再解析成新物件，也能複製巢狀資料，但**只適合單純的 JSON 資料**：

```js
const friend = JSON.parse(JSON.stringify(antonio));

friend.address.city = 'Taipei';

console.log(antonio.address.city); // Taichung
console.log(friend.address.city);  // Taipei
```

**兩種深拷貝的差異**

| 比較項目       | `structuredClone()`            | `JSON.parse(JSON.stringify())`   |
| -------------- | ------------------------------ | -------------------------------- |
| 一般物件、陣列 | 支援                           | 支援                             |
| 巢狀物件       | 支援                           | 支援                             |
| `Date`         | 保留原本型別                   | 轉成**字串**                     |
| `undefined`    | 保留                           | 物件屬性會被**省略**             |
| `Map`、`Set`   | 支援                           | 無法正確保留                     |
| 循環參考       | 支援                           | 會**拋出錯誤**                   |
| 函式           | 無法複製，會**拋出錯誤**       | 物件中的函式屬性會被**省略**     |
| 適用情境       | 需要保留多種資料型別的深拷貝   | 單純 JSON 資料的深拷貝           |

**淺拷貝 vs. 深拷貝**

| 比較     | 淺拷貝                         | 深拷貝                       |
| -------- | ------------------------------ | ---------------------------- |
| 複製範圍 | 只有第一層                     | 連巢狀物件一起複製           |
| 巢狀物件 | **共用**同一份參考             | 各自獨立                     |
| 常見寫法 | `{ ...obj }`、`Object.assign`、`slice()` | `structuredClone()`  |
| 成本     | 低                             | 複製的資料越多，效能與記憶體成本越高 |

> 💡 並不是所有情況都需要深拷貝，應該依實際需求選擇適合的拷貝方式。

### 4. 實戰應用：從 `forEach()` 理解物件參考與重新賦值

**修改物件的屬性**與**重新賦值變數**是兩件不同的事：

- 兩個變數指向同一個物件時，透過其中一個修改**屬性**，會影響原本的物件。
- 把變數**重新賦值**成另一個物件，只是改變這個變數的**指向**，不會修改原本的物件。

**案例一：修改物件的屬性值**

`forEach()` 的參數 `user` 取得的是每個物件的**參考**，所以 `user.age = 30` 會直接影響原本陣列中的物件。

```js
const users = [
  { name: 'Antonio', age: 25 },
  { name: 'John', age: 20 },
];

users.forEach((user) => {
  user.age = 30;
});

console.log(users);
// [
//   { name: 'Antonio', age: 30 },
//   { name: 'John', age: 30 }
// ]
```

**案例二：重新賦值物件（不會生效）**

```js
const users = [
  { name: 'Antonio', age: 25 },
  { name: 'John', age: 20 },
];

users.forEach((user) => {
  user = {
    ...user,
    age: 30,
  };
});

console.log(users);
// [
//   { name: 'Antonio', age: 25 },
//   { name: 'John', age: 20 }
// ]  ← 完全沒變
```

`user = {...}` 重新賦值的只是 callback 裡的**區域變數** `user`，不會改變陣列中原本儲存的參考值。

**正確替換整個物件：用 index 指定回陣列**

```js
const users = [
  { name: 'Antonio', age: 25 },
  { name: 'John', age: 20 },
];

users.forEach((user, index) => {
  users[index] = {
    ...user,
    age: 30,
  };
});

console.log(users);
// [
//   { name: 'Antonio', age: 30 },
//   { name: 'John', age: 30 }
// ]
```

| 寫法               | 重新賦值的對象                 | 結果                                   |
| ------------------ | ------------------------------ | -------------------------------------- |
| `user = {...}`     | callback 的**區域變數** `user` | 只改變該變數的指向，**不影響**原陣列   |
| `users[index] = {...}` | **陣列中指定索引的元素**   | 直接替換該位置的物件，**原陣列改變**   |

**延伸：`const` 與物件參考**

`const` 限制的是「**變數不能重新賦值**」，而不是「物件內部的屬性不能修改」：

```js
const antonio = {
  name: 'Antonio',
  age: 25,
};

// 修改物件屬性，可以正常執行
antonio.age = 30;
console.log(antonio.age); // 30

// 重新賦值變數，會發生錯誤
antonio = {
  name: 'Antonio',
  age: 35,
};
// TypeError: Assignment to constant variable.
```

> 💡 這個觀念在 Vue 很重要：`const todos = ref([])` 之後，`todos.value.push(...)` 可以，`todos.value = [...]` 也可以（改的是 `.value`），但 `todos = ref([])` 就會報錯。

## 3.2 Vue 3 ref 與 reactive

在 Vue 3 中，我們希望 JavaScript 的資料變化時，**畫面自動更新**，不用像原生 JavaScript 手動操作 DOM。Vue 提供**響應式系統（Reactivity System）**，讓我們用 `ref()` 與 `reactive()` 建立**響應式資料**；資料改變時，Vue 會追蹤變化並更新畫面中用到這些資料的地方。

### 1. `ref()` 建立響應式資料

`ref()` 是 Composition API 中最常用的響應式 API，可管理**字串、數字、布林值、物件、陣列**等各種型別。

```vue
<script setup>
import { ref } from 'vue';

const name = ref('Antonio');
const age = ref(25);

const changeAge = () => {
  age.value++;
};
</script>

<template>
  <p>姓名：{{ name }}</p>
  <p>年齡：{{ age }}</p>

  <button v-on:click="changeAge">
    增加年齡
  </button>
</template>
```

在 JavaScript 中讀取、修改 `ref` 需要使用 **`.value`**：

```js
const age = ref(25);

console.log(age.value); // 25

age.value = 30;

console.log(age.value); // 30
```

在 Template 中，**頂層的 `ref` 會自動解包**，直接寫變數名稱即可：

```html
<p>{{ age }}</p>
```

### 2. `reactive()` 建立響應式物件

`reactive()` 主要用來建立**響應式的物件或陣列**，**不需要 `.value`**，直接操作屬性。

```vue
<script setup>
import { reactive } from 'vue';

const antonio = reactive({
  name: 'Antonio',
  age: 25,
});

const changeAge = () => {
  antonio.age++;
};
</script>

<template>
  <p>姓名：{{ antonio.name }}</p>
  <p>年齡：{{ antonio.age }}</p>

  <button @click="changeAge">
    增加年齡
  </button>
</template>
```

`antonio` 是 Vue 建立的**響應式代理物件（Proxy）**，修改 `antonio.age` 時 Vue 就能追蹤變化並更新畫面。

> ⚠️ **重要限制**：`reactive()` 只能用在**物件型別**（一般物件、陣列、`Map`、`Set`），**不能直接包裝字串、數字或布林值**。

### 3. `ref()` 與 `reactive()` 的差異

| 比較項目               | `ref()`                | `reactive()`               |
| ---------------------- | ---------------------- | -------------------------- |
| 原始型別               | 支援                   | **不支援**                 |
| 物件與陣列             | 支援                   | 支援                       |
| JavaScript 存取方式    | 使用 `.value`          | 直接存取屬性               |
| Template 使用方式      | 頂層 `ref` 自動解包    | 直接存取屬性               |
| 重新賦值整個資料       | 可以透過 `.value` 替換 | **不建議**直接替換代理物件 |
| 常見使用情境           | 單一資料、物件、陣列   | 集中管理物件中的多個屬性   |

### 4. 為什麼通常建議優先使用 `ref()`？

`reactive()` 操作物件時不用 `.value`，看起來比較簡潔，但**重新賦值整個物件**時會出問題。

`ref()`：可直接替換 `.value` 中的物件，仍保有響應式。

```js
const antonio = ref({
  name: 'Antonio',
  age: 25,
});

antonio.value = {
  name: 'Antonio',
  age: 30,
};
```

`reactive()`：直接讓變數指向另一個物件，就**不會延續**原本代理物件的響應式連結。

```js
let antonio = reactive({
  name: 'Antonio',
  age: 25,
});

// 讓變數指向另一個物件
antonio = {
  name: 'Antonio',
  age: 30,
};
// 新的 antonio 只是一般 JavaScript 物件，不再是響應式代理物件
```

**實務上怎麼選擇？**

| API          | 適合情境                                                     |
| ------------ | ------------------------------------------------------------ |
| `ref()`      | **大部分情境**：不論單一數值、物件或陣列都可使用（初學者先以 `ref()` 為主） |
| `reactive()` | 想直接操作多個物件屬性的情境，例如**表單資料、設定物件**     |

> 💡 兩者沒有絕對的好壞，差別在於資料的管理方式，以及是否需要重新替換整個物件。最重要的是理解：**`ref()` 與 `reactive()` 都是為了讓 Vue 追蹤資料變化並自動更新畫面**。

## 3.3 Vue 3 常用指令與實戰應用

**指令（Directives）**是寫在模板上的特殊語法，通常以 `v-` 開頭（如 `v-if`、`v-for`、`v-bind`）。透過指令，Vue 能依資料變化更新畫面，也能監聽使用者操作。

### 1. 指令的五種用途

依「用途與資料流向」分成五類：

| 類型 | 資料流向               | 常見語法                                        |
| ---- | ---------------------- | ----------------------------------------------- |
| ① 顯示資料       | 資料 → 畫面            | `{{ }}`、`v-text`、`v-html`、`v-once`           |
| ② 綁定 HTML 屬性 | 資料 → HTML 屬性       | `v-bind`（`:`）                                 |
| ③ 處理事件       | 使用者操作 → 執行程式  | `v-on`（`@`）                                   |
| ④ 表單雙向綁定   | 資料 ↔ 表單            | `v-model`                                       |
| ⑤ 條件／列表渲染 | 資料 → HTML 元素       | `v-if` / `v-else-if` / `v-else`、`v-show`、`v-for` + `key` |

#### ① 顯示資料（資料 → 畫面）

| 使用頻率 | 語法        | 說明                                                                                   |
| -------- | ----------- | -------------------------------------------------------------------------------------- |
| 高       | `{{ }}`     | 最常見的**模板插值**語法（Text Interpolation），**不屬於 Vue 指令**，但經常搭配指令使用 |
| 低       | `v-text`    | 把資料設為元素的文字內容                                                               |
| 低       | `v-html`    | 把資料當作 **HTML** 解析並顯示，需注意 **XSS 風險**                                    |
| 低       | `v-once`    | **只渲染一次**，之後資料改變也不會更新                                                 |

```vue
<script setup>
import { ref } from 'vue';

const name = ref('Antonio');

const changeName = () => {
  name.value = 'John';
};
</script>

<template>
  <!-- 1. 模板插值 -->
  <p>你好，{{ name }}！</p>

  <!-- 2. v-text -->
  <p v-text="name"></p>

  <!-- 3. v-html -->
  <p v-html="`<strong>你好，${name}！</strong>`"></p>

  <!-- 4. v-once：按下按鈕後這行不會更新 -->
  <p v-once>你好，{{ name }}！</p>

  <button @click="changeName">修改姓名</button>
</template>
```

> ⚠️ `v-html` 不要用在**使用者輸入的內容**上，否則可能被塞入惡意腳本（XSS）。

#### ② 綁定 HTML 屬性（資料 → HTML 屬性）

**`v-bind`（縮寫 `:`）**：把資料綁定到 HTML 屬性，如 `src`、`class`、`disabled`，常見寫法為 `:src`、`:class`、`:disabled`。

```vue
<script setup>
import { ref } from 'vue';

const imageUrl = ref('https://picsum.photos/id/237/200/150');
const isActive = ref(true);
const isDisabled = ref(false);

const changeStatus = () => {
  isActive.value = !isActive.value;
  isDisabled.value = !isDisabled.value;
};
</script>

<template>
  <!-- 1. 綁定圖片來源 -->
  <img :src="imageUrl" alt="範例圖片" />

  <!-- 2. 綁定 CSS Class：isActive 為 true 才加上 active -->
  <p :class="{ active: isActive }">
    目前的狀態
  </p>

  <!-- 3. 綁定 disabled 屬性 -->
  <button :disabled="isDisabled">
    送出資料
  </button>

  <button @click="changeStatus">
    切換狀態
  </button>
</template>

<style scoped>
.active {
  color: green;
  font-weight: bold;
}
</style>
```

> 💡 屬性值要用資料時一定要加 `:`；不加就只是一般字串。屬性內**不能**使用 `{{ }}`。

#### ③ 處理事件（使用者操作 → 執行程式）

**`v-on`（縮寫 `@`）**：監聽 HTML 元素的事件並執行對應程式，常見 `@click`、`@input`、`@submit`。

```vue
<script setup>
import { ref } from 'vue';

const count = ref(0);
const name = ref('Antonio');
const message = ref('尚未送出表單');

// 1. 點擊事件
const handleClick = () => {
  count.value++;
};

// 2. 輸入事件
const handleInput = (event) => {
  name.value = event.target.value;
};

// 3. 表單送出事件
const handleSubmit = () => {
  message.value = `你好，${name.value}！`;
};
</script>

<template>
  <!-- 1. @click -->
  <p>點擊次數：{{ count }}</p>
  <button @click="handleClick">點擊我</button>

  <!-- 2. @input -->
  <p>目前姓名：{{ name }}</p>
  <input
    :value="name"
    @input="handleInput"
  />

  <!-- 3. @submit.prevent -->
  <form @submit.prevent="handleSubmit">
    <button type="submit">送出表單</button>
  </form>

  <p>{{ message }}</p>
</template>
```

> 💡 `@submit.prevent` 的 `.prevent` 是**事件修飾符**，等於自動呼叫 `event.preventDefault()`，避免表單送出後重新整理頁面（上堂課是在函式裡手動呼叫）。

#### ④ 表單雙向綁定（資料 ↔ 表單）

**`v-model`**：讓資料與表單輸入保持同步——資料改變，表單內容更新；使用者修改表單，資料也跟著改。常用於 `input`、`textarea`、`select`。

它是**語法糖（Syntactic Sugar）**，可簡化「`v-bind` 綁資料 + `v-on` 監聽事件」的寫法：

```vue
<script setup>
import { ref } from 'vue';

const name = ref('Antonio');

const changeName = () => {
  name.value = 'John';
};

const handleInput = (event) => {
  name.value = event.target.value;
};
</script>

<template>
  <!-- 1. v-bind + v-on -->
  <h3>使用 v-bind + v-on</h3>
  <input
    :value="name"
    @input="handleInput"
  />

  <!-- 2. v-model（與上面效果相同） -->
  <h3>使用 v-model</h3>
  <input v-model="name" />

  <p>你好，{{ name }}！</p>

  <button @click="changeName">
    修改姓名
  </button>
</template>
```

#### ⑤ 條件渲染與列表渲染（資料 → HTML 元素）

**條件渲染（Conditional Rendering）**

| 語法                            | 說明                                                                       |
| ------------------------------- | -------------------------------------------------------------------------- |
| `v-if` / `v-else-if` / `v-else` | 依條件決定渲染哪些元素；條件不成立時，元素**不會出現在 DOM 中**            |
| `v-show`                        | 控制顯示與隱藏；**不移除 DOM 元素**，而是切換 CSS 的 `display` 屬性        |

```vue
<script setup>
import { ref } from 'vue';

const loginStatus = ref('guest');
const isVisible = ref(true);

const changeStatus = () => {
  if (loginStatus.value === 'guest') {
    loginStatus.value = 'user';
  } else if (loginStatus.value === 'user') {
    loginStatus.value = 'admin';
  } else {
    loginStatus.value = 'guest';
  }
};

const toggleVisible = () => {
  isVisible.value = !isVisible.value;
};
</script>

<template>
  <!-- 1. v-if、v-else-if、v-else -->
  <h3>條件渲染</h3>

  <p v-if="loginStatus === 'admin'">
    目前身分：管理員
  </p>
  <p v-else-if="loginStatus === 'user'">
    目前身分：一般使用者
  </p>
  <p v-else>
    目前身分：訪客
  </p>

  <button @click="changeStatus">
    切換身分
  </button>

  <!-- 2. v-show -->
  <h3>顯示與隱藏</h3>

  <p v-show="isVisible">
    這段文字可以被隱藏！
  </p>

  <button @click="toggleVisible">
    切換顯示狀態
  </button>
</template>
```

**列表渲染（List Rendering）**

`v-for` 根據陣列或物件的資料重複產生元素；搭配 `key` 讓 Vue 識別每個元素的身分，在資料**新增、刪除或調整順序**時正確更新畫面。

> 💡 `key` 是 Vue 的**特殊屬性，不是指令**。建議使用每筆資料唯一不重複的值（如 `id`），不要用 index。

```vue
<script setup>
import { ref } from 'vue';

const users = ref([
  { id: 1, name: 'Antonio' },
  { id: 2, name: 'John' },
  { id: 3, name: 'Amy' },
]);

const reverseUsers = () => {
  users.value.reverse();
};
</script>

<template>
  <ul>
    <li
      v-for="user in users"
      :key="user.id"
    >
      {{ user.name }}
    </li>
  </ul>

  <button @click="reverseUsers">
    反轉順序
  </button>
</template>
```

### 2. 實戰應用：實作一個 TodoList

用 Composition API 製作待辦清單：每筆待辦事項都能**勾選完成、編輯內容、刪除**，分四個步驟完成。

#### Step 1. 建立資料並渲染清單

用 `ref()` 建立待辦陣列，再用 `v-for` 顯示。每筆資料有三個欄位：`id`、`text`、`completed`。

```vue
<script setup>
import { ref } from 'vue';

const todos = ref([
  { id: 1, text: '完成 Vue 3 練習', completed: false },
  { id: 2, text: '整理課程筆記', completed: false },
]);
</script>

<template>
  <ul>
    <li v-for="todo in todos" :key="todo.id">
      {{ todo.text }}
    </li>
  </ul>
</template>
```

#### Step 2. 新增待辦事項與勾選完成

- 輸入框用 `v-model` 綁定 `newTodo`。
- Checkbox 用 `v-model` 綁定 `todo.completed`，使用者勾選時直接修改該筆資料的狀態。

```vue
<script setup>
import { ref } from 'vue';

const todos = ref([
  { id: 1, text: '完成 Vue 3 練習', completed: false },
  { id: 2, text: '整理課程筆記', completed: false },
]);

const newTodo = ref('');

const addTodo = () => {
  if (!newTodo.value.trim()) return;

  todos.value.push({
    id: Date.now(),
    text: newTodo.value.trim(),
    completed: false,
  });

  newTodo.value = '';
};
</script>

<template>
  <input
    v-model="newTodo"
    placeholder="輸入待辦事項"
  />
  <button @click="addTodo">新增</button>

  <ul>
    <li v-for="todo in todos" :key="todo.id">
      <input type="checkbox" v-model="todo.completed" />

      <span
        :style="{
          textDecoration: todo.completed ? 'line-through' : 'none',
        }"
      >
        {{ todo.text }}
      </span>
    </li>
  </ul>
</template>
```

| 重點                              | 說明                                                         |
| --------------------------------- | ------------------------------------------------------------ |
| `.trim()`                         | 去除前後空白；空白內容不新增（`return` 提前結束）            |
| `id: Date.now()`                  | 用目前時間戳記產生不重複的 id                                |
| `v-model="todo.completed"`        | Checkbox 綁定布林值                                          |
| `:style="{ textDecoration: ... }"` | 用物件綁定行內樣式，依 `completed` 決定是否加刪除線（三元運算子） |

#### Step 3. 編輯待辦事項與暫存資料

點擊「編輯」時，先用**展開運算子**把資料**複製**到 `tempTodo`，編輯過程不直接修改原本的待辦事項；按下「儲存」才把結果更新回陣列。

```js
const tempTodo = ref(null);

// 選擇要編輯的待辦事項
const editTodo = (todo) => {
  tempTodo.value = { ...todo }; // 淺拷貝：暫存一份
};

// 儲存編輯
const saveTodo = () => {
  if (!tempTodo.value?.text.trim()) return;

  const todo = todos.value.find((todo) => todo.id === tempTodo.value.id);

  if (todo) {
    todo.text = tempTodo.value.text.trim();
  }

  tempTodo.value = null;
};

// 取消編輯
const cancelEdit = () => {
  tempTodo.value = null;
};
```

模板新增編輯區：

```vue
<h2>編輯待辦事項</h2>

<div v-if="tempTodo">
  <input v-model="tempTodo.text" />

  <button @click="saveTodo">儲存</button>
  <button @click="cancelEdit">取消</button>
</div>

<p v-else>請先選擇要編輯的待辦事項</p>
```

> 💡 為什麼要拷貝？如果直接 `tempTodo.value = todo`，兩者指向**同一個物件**，輸入框一打字，列表上的文字就跟著變，按「取消」也無法還原——這正是 3.1 學的**物件參考**問題。`{ ...todo }` 因為這筆資料只有第一層屬性，淺拷貝就夠用了。
>
> 💡 `@keyup.enter`、`@keyup.esc` 是**按鍵修飾符**，只在按下 Enter／Esc 時觸發。

#### Step 4. 刪除待辦事項（完整程式）

用 `filter()` 找出**要保留**的待辦事項，再**重新賦值**給 `todos.value`，Vue 就會自動更新畫面。

```vue
<script setup>
import { ref } from 'vue';

const todos = ref([
  { id: 1, text: '完成 Vue 3 練習', completed: false },
  { id: 2, text: '整理課程筆記', completed: false },
]);

const newTodo = ref('');
const tempTodo = ref(null);

// 新增待辦事項
const addTodo = () => {
  const text = newTodo.value.trim();
  if (!text) return;

  todos.value.push({
    id: Date.now(),
    text,
    completed: false,
  });

  newTodo.value = '';
};

// 開始編輯
const editTodo = (todo) => {
  tempTodo.value = { ...todo };
};

// 儲存編輯
const saveTodo = () => {
  if (!tempTodo.value) return;

  const text = tempTodo.value.text.trim();
  if (!text) return;

  const todo = todos.value.find((todo) => todo.id === tempTodo.value.id);

  if (todo) {
    todo.text = text;
  }

  tempTodo.value = null;
};

// 取消編輯
const cancelEdit = () => {
  tempTodo.value = null;
};

// 刪除待辦事項
const deleteTodo = (id) => {
  todos.value = todos.value.filter((todo) => todo.id !== id);

  // 如果正在編輯的就是被刪除的那筆，一併結束編輯
  if (tempTodo.value?.id === id) {
    tempTodo.value = null;
  }
};
</script>

<template>
  <h2>待辦事項</h2>

  <input
    v-model="newTodo"
    placeholder="輸入待辦事項"
    @keyup.enter="addTodo"
  />
  <button @click="addTodo">新增</button>

  <ul>
    <li v-for="todo in todos" :key="todo.id">
      <input
        type="checkbox"
        v-model="todo.completed"
      />

      <span
        :style="{
          textDecoration: todo.completed ? 'line-through' : 'none'
        }"
      >
        {{ todo.text }}
      </span>

      <button @click="editTodo(todo)">編輯</button>
      <button @click="deleteTodo(todo.id)">刪除</button>
    </li>
  </ul>

  <p v-if="todos.length === 0">
    目前沒有待辦事項
  </p>

  <hr />

  <!-- 編輯區域 -->
  <h2>編輯待辦事項</h2>

  <div v-if="tempTodo">
    <input
      v-model="tempTodo.text"
      @keyup.enter="saveTodo"
      @keyup.esc="cancelEdit"
    />

    <button @click="saveTodo">儲存</button>
    <button @click="cancelEdit">取消</button>
  </div>

  <p v-else>
    請選擇要編輯的待辦事項
  </p>
</template>
```

**這個範例用到的指令與觀念**

| 功能           | 用到的語法                                              |
| -------------- | ------------------------------------------------------- |
| 顯示清單       | `v-for` + `:key`                                        |
| 新增／輸入     | `v-model`、`@click`、`@keyup.enter`                     |
| 勾選完成       | Checkbox `v-model="todo.completed"`、`:style`           |
| 編輯暫存       | `{ ...todo }` 淺拷貝、`v-if` / `v-else`                 |
| 刪除           | `filter()` + 重新賦值 `todos.value`                     |
| 空清單提示     | `v-if="todos.length === 0"`                             |

## 3.4 Computed & Watch：從資料計算到變化監聽

響應式資料改變時，我們有時需要**根據最新資料計算結果**，有時需要**執行額外操作**。Vue 提供：

- **`computed()`**：根據現有響應式資料，**計算出新的結果**。
- **`watch()`**：**監聽**響應式資料的變化，資料改變時**執行指定的操作**。

### 1. Computed 計算屬性

**案例：商品列表即時篩選**。輸入「蘋果」時，只顯示「蘋果」和「蘋果汁」。

```vue
<script setup>
import { ref, computed } from 'vue';

const keyword = ref('');

const products = ref([
  { id: 1, name: '蘋果', price: 50 },
  { id: 2, name: '香蕉', price: 30 },
  { id: 3, name: '蘋果汁', price: 80 },
]);

const filteredProducts = computed(() => {
  return products.value.filter((product) => {
    return product.name.includes(keyword.value);
  });
});
</script>

<template>
  <input
    v-model="keyword"
    placeholder="請輸入商品名稱"
  />

  <ul>
    <li
      v-for="product in filteredProducts"
      :key="product.id"
    >
      {{ product.name }} - ${{ product.price }}
    </li>
  </ul>
</template>
```

| 變數               | 用途                                       |
| ------------------ | ------------------------------------------ |
| `keyword`          | 儲存使用者輸入的搜尋關鍵字                 |
| `products`         | 儲存**原始**商品列表（不會被修改）         |
| `filteredProducts` | 用 `computed()` 產生**篩選後**的商品列表   |

運作流程：`v-model` 更新 `keyword` → `computed()` 自動重新計算 → `v-for` 顯示符合條件的商品。整個過程**不用手動呼叫篩選函式，也不用修改原本的 `products`**。因為 Vue 會自動追蹤 `computed()` 內用到的響應式資料。

> 💡 `computed()` 回傳的也是 **Ref**：JavaScript 中要用 `.value` 取得結果（`filteredProducts.value`）；模板中頂層 Ref 自動解包，直接寫 `filteredProducts`。
>
> 💡 `String.includes('')` 會回傳 `true`，所以關鍵字為空字串時，所有商品都會顯示。

#### Computed 與 Method 的差異

兩者都能完成相同的計算，最大差別在於 **`computed()` 有快取（Cache）機制**：「保留上一次計算的結果」，依賴的資料沒改變時，不重新計算。

```vue
<script setup>
import { ref, computed } from 'vue';

const price = ref(100);
const count = ref(0);

const totalPrice = computed(() => {
  console.log('Computed 執行');
  return price.value * 2;
});

const getTotalPrice = () => {
  console.log('Method 執行');
  return price.value * 2;
};
</script>

<template>
  <p>Computed：{{ totalPrice }}</p>
  <p>Method：{{ getTotalPrice() }}</p>

  <button @click="count++">
    點擊次數：{{ count }}
  </button>
</template>
```

點擊按鈕時，改變的是 `count`（不是 `price`），元件會重新渲染：

| 寫法     | 行為                                                         | Console                       |
| -------- | ------------------------------------------------------------ | ----------------------------- |
| Computed | 依賴的 `price` 沒變 → **使用快取結果**，不重新執行           | 不會再印出「Computed 執行」   |
| Method   | 模板重新渲染時**再次呼叫**函式                               | 每次點擊都印出「Method 執行」 |

> 💡 根據響應式資料產生新結果（商品篩選、總金額計算）時，通常優先使用 `computed()`，避免不必要的重複運算。

### 2. Watch 監聽資料變化

有些情境不是要「算出新資料」，而是希望**某個資料變化時，執行額外操作**，例如印出內容或向後端發送 API 請求。

```vue
<script setup>
import { ref, watch } from 'vue';

const keyword = ref('');

watch(keyword, (newValue, oldValue) => {
  console.log('舊的關鍵字：', oldValue);
  console.log('新的關鍵字：', newValue);
});
</script>

<template>
  <input
    v-model="keyword"
    placeholder="請輸入搜尋關鍵字"
  />
</template>
```

| 語法                      | 說明                                                     |
| ------------------------- | -------------------------------------------------------- |
| `watch(來源, callback)`   | 監聽 `keyword`，改變時執行 callback                      |
| `newValue`                | 資料變化後的**新值**                                     |
| `oldValue`                | 資料變化前的**舊值**                                     |
| 不需要回傳值              | `watch` 只負責「做事」，不是產生新資料                   |

> ⚠️ `watch` 預設**不會在建立時立刻執行**，要等資料真的改變才觸發。

**Watch 的實際應用：API 請求**

```js
const keyword = ref('');
const products = ref([]);

watch(keyword, async (newValue) => {
  const response = await axios.get('/api/products', {
    params: {
      keyword: newValue,
    },
  });

  products.value = response.data;
});
```

`keyword` 改變就送出 API 請求，更新商品資料（假設 API 回傳商品陣列，實際需依後端格式調整）。

> ⚠️ 這個範例只是為了理解用途。實務上還需搭配 **Debounce（防抖）**、**錯誤處理**，以及避免**舊請求結果覆蓋新結果**的機制。

### 3. Computed 與 Watch 的差異

| 比較                 | Computed                         | Watch                                  |
| -------------------- | -------------------------------- | -------------------------------------- |
| 主要用途             | 根據現有資料**產生新的結果**     | 資料改變時**執行額外操作**             |
| 是否需要回傳計算結果 | **需要**                         | 不需要                                 |
| 是否有計算結果快取   | **有**                           | 沒有                                   |
| 常見情境             | 商品篩選、總金額計算             | API 請求、儲存資料、同步外部狀態       |

以商品搜尋為例：

- 商品資料**已經在前端**，只需根據關鍵字篩選 → 用 **`computed()`**。
- 關鍵字改變時，要**向後端重新取得**商品 → 用 **`watch()`**。

> 💡 判斷方式：我需要的是「**根據資料取得新的結果**」還是「**資料改變後執行額外操作**」？只是根據現有資料產生新結果，優先用 `computed()`，不需要再用 `watch()` 另外維護一份資料。

## 3.5 第三堂課主線任務與預習

- **主線任務**：請至六角學院課程頁面查看「第三週主線任務」說明並完成。
- **下堂課預習**：觀看錄影課程「**元件**」章節。
- **抽獎活動**：① 啟動任務挑戰：12/27（日）23:59 前繳交第 1 及 2 堂主線任務，抽 10 位；② 打卡獎勵：每日任務打卡率 90% 以上，抽 5 位。詳細公告以 DC 為準。

---

## 本章重點

1. JavaScript 有 **7 種原始型別**，其餘為物件型別；`typeof null` 與 `typeof []` 都是 `object`，判斷陣列用 `Array.isArray()`。
2. 原始型別賦值是**複製值**；物件型別賦值是**複製參考**，兩個變數指向同一個物件，函式傳參也一樣。
3. **淺拷貝**（`...`、`Object.assign`、`slice()`）只複製第一層，巢狀物件仍共用；**深拷貝**（`structuredClone()`）連巢狀一起複製。`JSON.parse(JSON.stringify())` 會讓 `Date` 變字串、省略 `undefined` 與函式。
4. **修改屬性**會影響原物件；**重新賦值變數**只改變指向。`forEach` 中 `user = {...}` 無效，要用 `users[index] = {...}`。`const` 只限制不能重新賦值，不限制修改屬性。
5. `ref()` 適用各種型別，JS 中用 **`.value`**、模板自動解包；`reactive()` 只能用於**物件型別**、不用 `.value`，但**重新賦值會失去響應式**，因此通常**優先使用 `ref()`**。
6. 指令五種用途：**顯示資料**（`{{ }}` 非指令、`v-html` 有 XSS 風險）、**綁定屬性**（`:`）、**處理事件**（`@`）、**雙向綁定**（`v-model` 是語法糖）、**條件／列表渲染**（`v-if` 移除 DOM、`v-show` 切換 `display`、`v-for` + `:key`）。
7. TodoList：用 `{ ...todo }` 暫存編輯資料、`filter()` 重新賦值來刪除，改資料即可，Vue 自動更新畫面。
8. **`computed()`**：根據現有資料算出新結果，**有快取**，需要回傳值；**`watch()`**：資料改變時執行額外操作（如 API 請求），可取得 `newValue` / `oldValue`，**預設不會立刻執行**。

---

## 📝 練習題

> 範圍：3.1 JavaScript 型別與物件拷貝、3.2 ref 與 reactive、3.3 常用指令與 TodoList、3.4 Computed & Watch
> 建議做法：先自己作答，再展開「答案與詳解」對照。

---

### 一、選擇題（共 15 題）

#### Q1. 下列何者**不是** JavaScript 的原始型別？

- (A) `BigInt`
- (B) `Symbol`
- (C) `Null`
- (D) `Array`

<details>
<summary>答案與詳解</summary>

**答案：(D)**

原始型別共 7 種：`String`、`Number`、`Boolean`、`Undefined`、`Null`、`BigInt`、`Symbol`。`Array` 屬於物件型別。

</details>

#### Q2. 下列程式的輸出為何？

```js
console.log(typeof null, typeof [], typeof function () {});
```

- (A) `null object function`
- (B) `object array function`
- (C) `object object function`
- (D) `object object object`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`typeof null` 是 `object`（歷史遺留問題）；陣列也是 `object`；函式則是 `function`。要判斷陣列請用 `Array.isArray()`。

</details>

#### Q3. 下列程式的輸出為何？

```js
let a = 1;
let b = a;
b++;

const o1 = { n: 1 };
const o2 = o1;
o2.n++;

console.log(a, o1.n, o2.n);
```

- (A) `1 1 2`
- (B) `2 2 2`
- (C) `1 2 2`
- (D) `1 2 1`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`a` 是原始型別，賦值給 `b` 是複製值，`b++` 不影響 `a`（仍是 `1`）。`o1`、`o2` 保存的是同一個物件的參考，透過 `o2` 修改後，`o1.n` 也變成 `2`。

</details>

#### Q4. 下列程式的輸出為何？

```js
const person = { name: 'Antonio', age: 25 };

function update(p) {
  p.age = 30;
  p = { name: 'X', age: 99 };
}

update(person);

console.log(person.age);
```

- (A) `25`
- (B) `30`
- (C) `99`
- (D) 拋出 `TypeError`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

傳入函式的是**參考**。`p.age = 30` 修改的是同一個物件的屬性，所以會影響 `person`；之後 `p = {...}` 只是讓區域參數 `p` 改指向新物件，不影響原本的 `person`。

</details>

#### Q5. 下列程式的輸出為何？

```js
const a = { n: 'A', tags: { x: 1 } };
const b = { ...a };

b.n = 'B';
b.tags.x = 2;

console.log(a.n, a.tags.x);
```

- (A) `A 1`
- (B) `A 2`
- (C) `B 1`
- (D) `B 2`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

展開運算子是**淺拷貝**：第一層的 `n` 各自獨立，所以 `a.n` 仍是 `A`；但 `tags` 是巢狀物件，兩者共用同一份參考，修改 `b.tags.x` 也會影響 `a.tags.x`。

</details>

#### Q6. 關於深拷貝，何者**正確**？

- (A) `JSON.parse(JSON.stringify(obj))` 會完整保留 `Date` 的型別
- (B) `structuredClone(obj)` 可以複製含有函式屬性的物件
- (C) `JSON.parse(JSON.stringify(obj))` 會把物件中的 `Date` 轉成字串
- (D) `{ ...obj }` 是深拷貝

<details>
<summary>答案與詳解</summary>

**答案：(C)**

JSON 轉換會讓 `Date` 變成字串、省略值為 `undefined` 或函式的屬性。`structuredClone()` 遇到函式會拋出錯誤；`{ ...obj }` 是淺拷貝。

</details>

#### Q7. 下列程式的輸出為何？

```js
const users = [
  { age: 25 },
  { age: 20 },
];

users.forEach((u) => {
  u.age += 1;
  u = { ...u, age: 99 };
});

console.log(users[0].age, users[1].age);
```

- (A) `25 20`
- (B) `26 21`
- (C) `99 99`
- (D) `26 99`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

`u.age += 1` 修改的是原物件的屬性，所以變成 `26`、`21`。接著 `u = {...}` 只是讓 callback 的區域變數 `u` 指向新物件，不會改變陣列中的元素。若要真的替換，需寫 `users[index] = {...}`。

</details>

#### Q8. 下列程式中，哪一行會拋出 `TypeError`？

```js
const list = [1, 2];  // ①
list.push(3);          // ②
list[0] = 100;         // ③
list = [4, 5];         // ④
```

- (A) ①
- (B) ②
- (C) ③
- (D) ④

<details>
<summary>答案與詳解</summary>

**答案：(D)**

`const` 限制的是**變數不能重新賦值**，不限制修改陣列／物件的內容。②③修改的是內容，可以執行；④重新賦值會出現 `TypeError: Assignment to constant variable.`。

</details>

#### Q9. 在 `<script setup>` 中有 `const count = ref(0);`，下列寫法何者正確？

- (A) JavaScript 用 `count++`，模板用 `{{ count }}`
- (B) JavaScript 用 `count.value++`，模板用 `{{ count.value }}`
- (C) JavaScript 用 `count.value++`，模板用 `{{ count }}`
- (D) JavaScript 用 `count++`，模板用 `{{ count.value }}`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`ref` 在 JavaScript 中要用 `.value` 讀寫；模板中**頂層的 `ref` 會自動解包**，直接寫變數名稱。另外 `count` 用 `const` 宣告，寫 `count++` 還會因重新賦值而報錯。

</details>

#### Q10. 關於 `ref()` 與 `reactive()`，何者**正確**？

- (A) `reactive(0)` 可以建立響應式的數字
- (B) `ref()` 在模板中的頂層變數仍然必須加 `.value`
- (C) `reactive()` 只能用於物件型別，不能直接包裝字串、數字、布林值
- (D) 對 `reactive()` 變數重新賦值為另一個物件，仍會保留響應式

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`reactive()` 只能用在物件型別（物件、陣列、`Map`、`Set`）。(A) 不支援原始型別；(B) 模板會自動解包頂層 `ref`；(D) 重新賦值後變數只是一般物件，不再是響應式代理物件。

</details>

#### Q11. 關於指令與模板語法的對應，何者**錯誤**？

- (A) `{{ name }}`：顯示資料
- (B) `:disabled="isLoading"`：綁定 HTML 屬性
- (C) `@input="handleInput"`：處理事件
- (D) `v-html="userInput"`：最安全，適合直接顯示使用者輸入的內容

<details>
<summary>答案與詳解</summary>

**答案：(D)**

`v-html` 會把資料當作 **HTML** 解析，直接顯示使用者輸入的內容有 **XSS 風險**，不應該這樣使用。另外 `{{ }}` 是模板插值語法，嚴格來說不屬於 Vue 指令。

</details>

#### Q12. 關於 `v-if` 與 `v-show`，何者**正確**？

- (A) `v-show` 條件不成立時，會把元素從 DOM 移除
- (B) `v-if` 條件不成立時，元素不會出現在 DOM 中
- (C) `v-if` 是透過切換 CSS 的 `display` 屬性來隱藏元素
- (D) `v-show` 可以搭配 `v-else`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

`v-if` 條件不成立時，元素不會出現在 DOM 中；`v-show` 則是保留 DOM、切換 CSS 的 `display`。`v-else` 只能搭配 `v-if` / `v-else-if` 使用。

</details>

#### Q13. 下列哪一組寫法與 `<input v-model="name" />` 的效果**相同**？

- (A) `<input :value="name" />`
- (B) `<input @input="name = $event.target.value" />`
- (C) `<input :value="name" @input="name = $event.target.value" />`
- (D) `<input v-bind="name" v-on="name" />`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`v-model` 是語法糖，等於「`v-bind:value` 綁定資料」加上「`v-on:input` 監聽輸入並更新資料」。只有 (C) 同時具備兩個方向：資料 → 輸入框、輸入框 → 資料。

</details>

#### Q14. 關於 `computed()`、Method 與 `watch()`，何者**正確**？

- (A) 元件重新渲染時，若 `computed` 依賴的資料沒有改變，不會重新計算；Method 則會再次執行
- (B) `computed()` 的函式不需要 `return` 值
- (C) `watch()` 必須回傳計算結果
- (D) 「關鍵字改變時，要向後端重新取得商品」最適合使用 `computed()`

<details>
<summary>答案與詳解</summary>

**答案：(A)**

`computed()` 具有快取機制，依賴的資料沒變就直接使用上次結果；Method 在每次渲染時被呼叫都會重新執行。(B) `computed` 一定要回傳結果；(C) `watch` 不需要回傳值；(D) 需要「執行額外操作（API 請求）」的情境應使用 `watch()`。

</details>

#### Q15. 下列程式中，使用者在輸入框**依序**輸入，讓 `keyword` 先變成 `'ab'`，再變成 `'abc'`（分兩次輸入事件）。初始值為 `'a'`，Console 會印出什麼？

```js
const keyword = ref('a');

watch(keyword, (newValue, oldValue) => {
  console.log(oldValue, '->', newValue);
});
```

- (A) 建立時印出 `undefined -> a`，之後印出 `a -> ab`、`ab -> abc`
- (B) 只印出 `a -> abc`
- (C) 依序印出 `a -> ab`、`ab -> abc`
- (D) 什麼都不會印出

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`watch` 預設**不會在建立時立刻執行**，所以 (A) 錯。每次資料真的改變才會觸發 callback，並取得 `oldValue` 與 `newValue`；兩次輸入是不同的事件，因此會印出兩行。

</details>

---

### 二、實作題（共 3 題）

#### 實作 1：物件參考與拷貝練習

建立一個 `.js` 檔案（可在瀏覽器 Console 或 Node.js 執行），要求：

1. 宣告 `users` 陣列：`{ id: 1, name: 'Antonio', address: { city: 'Taichung' } }`、`{ id: 2, name: 'John', address: { city: 'Taipei' } }`。
2. 用**淺拷貝**（展開運算子）建立 `shallowUsers`（陣列的每個物件也要各自 `{ ...user }` 複製），把 `shallowUsers[0].name` 改成 `'Tony'`、`shallowUsers[0].address.city` 改成 `'Kaohsiung'`，印出 `users[0].name` 與 `users[0].address.city`，觀察哪個被影響。
3. 用 **`structuredClone()`** 建立 `deepUsers`，把 `deepUsers[1].address.city` 改成 `'Tainan'`，印出 `users[1].address.city`，確認原資料不受影響。
4. 用 `forEach` 搭配 **index** 把 `users` 每個物件替換成「多一個 `age: 20` 屬性」的新物件，印出結果。

預期輸出：

```
Antonio Kaohsiung
Taipei
[
  { id: 1, name: 'Antonio', address: { city: 'Kaohsiung' }, age: 20 },
  { id: 2, name: 'John', address: { city: 'Taipei' }, age: 20 }
]
```

<details>
<summary>答案與詳解</summary>

```js
const users = [
  { id: 1, name: 'Antonio', address: { city: 'Taichung' } },
  { id: 2, name: 'John', address: { city: 'Taipei' } },
];

// 2. 淺拷貝：每個物件各自展開
const shallowUsers = users.map((user) => ({ ...user }));

shallowUsers[0].name = 'Tony';
shallowUsers[0].address.city = 'Kaohsiung';

console.log(users[0].name, users[0].address.city);
// Antonio Kaohsiung
// name 是第一層，不受影響；address 是巢狀物件，共用參考，被改到了

// 3. 深拷貝
const deepUsers = structuredClone(users);

deepUsers[1].address.city = 'Tainan';

console.log(users[1].address.city);
// Taipei（原資料不受影響）

// 4. 用 index 替換陣列中的元素
users.forEach((user, index) => {
  users[index] = { ...user, age: 20 };
});

console.log(users);
```

**詳解：**

1. `users.map((user) => ({ ...user }))` 對每筆資料做淺拷貝（`map` 會回傳新陣列；若只寫 `[...users]`，陣列是新的，但裡面的物件仍是同一份）。
2. 淺拷貝只複製第一層：`name` 獨立，`address` 共用，所以原本的 `users[0].address.city` 會被改成 `Kaohsiung`。
3. `structuredClone()` 連巢狀物件一起複製，修改 `deepUsers` 不會影響 `users`。
4. 要替換陣列中的元素，要寫 `users[index] = {...}`；如果寫 `user = {...}` 只是改了區域變數，陣列不會改變。
5. 因為步驟 2 已經改動 `users[0].address.city`，所以最後 `users` 第一筆的城市是 `Kaohsiung`，這也是為什麼淺拷貝要小心。

</details>

#### 實作 2：TodoList 進階（computed 與 watch）

延續課堂的 TodoList，在 Vite 專案的 `App.vue` 使用 `<script setup>` 製作：

1. 用 `ref()` 建立 `todos`（至少 3 筆，含 `id`、`text`、`completed`）、`newTodo`、`filter`（預設 `'all'`）。
2. 可新增（`@keyup.enter` 或按鈕）、勾選完成、刪除待辦事項（刪除用 `filter()` 並重新賦值）。
3. 有三個按鈕「全部」「未完成」「已完成」，點擊切換 `filter` 的值，目前選中的按鈕要用 `:class` 加上 `active`。
4. 用 **`computed()`** 建立：
   - `filteredTodos`：依 `filter` 決定要顯示的清單。
   - `remainingCount`：未完成的數量，畫面顯示「還有 X 項未完成」。
5. 用 **`watch()`** 監聽 `filter`，每次切換時在 Console 印出 `篩選條件：舊值 -> 新值`。
6. 若 `filteredTodos` 沒有資料，用 `v-if` 顯示「目前沒有待辦事項」。

<details>
<summary>答案與詳解</summary>

```vue
<script setup>
import { ref, computed, watch } from 'vue';

const todos = ref([
  { id: 1, text: '完成 Vue 3 練習', completed: false },
  { id: 2, text: '整理課程筆記', completed: true },
  { id: 3, text: '預習元件章節', completed: false },
]);

const newTodo = ref('');
const filter = ref('all'); // all | active | done

const addTodo = () => {
  const text = newTodo.value.trim();
  if (!text) return;

  todos.value.push({
    id: Date.now(),
    text,
    completed: false,
  });

  newTodo.value = '';
};

const deleteTodo = (id) => {
  todos.value = todos.value.filter((todo) => todo.id !== id);
};

// 依 filter 計算要顯示的清單
const filteredTodos = computed(() => {
  if (filter.value === 'active') {
    return todos.value.filter((todo) => !todo.completed);
  }

  if (filter.value === 'done') {
    return todos.value.filter((todo) => todo.completed);
  }

  return todos.value;
});

// 未完成數量
const remainingCount = computed(() => {
  return todos.value.filter((todo) => !todo.completed).length;
});

// 監聽篩選條件的變化
watch(filter, (newValue, oldValue) => {
  console.log(`篩選條件：${oldValue} -> ${newValue}`);
});
</script>

<template>
  <h2>待辦事項</h2>

  <input
    v-model="newTodo"
    placeholder="輸入待辦事項"
    @keyup.enter="addTodo"
  />
  <button @click="addTodo">新增</button>

  <div>
    <button :class="{ active: filter === 'all' }" @click="filter = 'all'">全部</button>
    <button :class="{ active: filter === 'active' }" @click="filter = 'active'">未完成</button>
    <button :class="{ active: filter === 'done' }" @click="filter = 'done'">已完成</button>
  </div>

  <ul>
    <li v-for="todo in filteredTodos" :key="todo.id">
      <input type="checkbox" v-model="todo.completed" />

      <span :style="{ textDecoration: todo.completed ? 'line-through' : 'none' }">
        {{ todo.text }}
      </span>

      <button @click="deleteTodo(todo.id)">刪除</button>
    </li>
  </ul>

  <p v-if="filteredTodos.length === 0">目前沒有待辦事項</p>

  <p>還有 {{ remainingCount }} 項未完成</p>
</template>

<style scoped>
.active {
  font-weight: bold;
  color: green;
}
</style>
```

**詳解：**

1. `filteredTodos`、`remainingCount` 都是「根據現有資料算出新結果」，適合用 `computed()`，不需要手動維護另一份資料；勾選或新增後，數字與清單會自動更新。
2. `watch(filter, ...)` 的目的是「`filter` 改變時**做一件事**（印出 Console）」，沒有產生新資料，所以用 `watch`。
3. Checkbox 的 `v-model="todo.completed"` 綁在 `filteredTodos` 中的物件，而 `filter()` 回傳的陣列裡**是同一批物件的參考**，所以勾選會正確更新原本 `todos` 的資料。
4. `v-for` 的 `:key` 要用 `todo.id`，刪除或篩選時 Vue 才能正確對應每一筆。
5. 模板中的 `filter = 'all'` 可直接在 `@click` 中賦值（模板內 `ref` 自動解包，賦值時等同於修改 `.value`）。

</details>

#### 實作 3：商品搜尋篩選（reactive、computed、watch）

用 Vite 專案的 `App.vue` 與 `<script setup>` 製作商品搜尋頁：

1. 用 `ref()` 建立 `products`（至少 5 筆，含 `id`、`name`、`price`，包含名稱相近的商品，如「蘋果」「蘋果汁」）。
2. 用 **`reactive()`** 建立表單物件 `filters`，含 `keyword`（字串）與 `maxPrice`（數字，預設 `100`）。
3. 輸入框用 `v-model` 綁定 `filters.keyword`；價格上限用 `<input type="number" v-model.number="filters.maxPrice">`。
4. 用 **`computed()`** 建立 `filteredProducts`：名稱包含關鍵字，且價格小於等於 `maxPrice`。
5. 用 `v-for` + `:key` 顯示結果，格式 `名稱 - $價格`；若沒有符合的商品，用 `v-if` / `v-else` 顯示「找不到符合條件的商品」。
6. 用 **`watch()`** 監聽 `filters.keyword`，把每次搜尋過的非空關鍵字記進 `history`（`ref([])`），並顯示「搜尋紀錄」清單。
7. 加一個「清除條件」按鈕，把 `keyword` 設為空字串、`maxPrice` 設為 `100`（**不能**用 `filters = {...}` 重新賦值）。

<details>
<summary>答案與詳解</summary>

```vue
<script setup>
import { ref, reactive, computed, watch } from 'vue';

const products = ref([
  { id: 1, name: '蘋果', price: 50 },
  { id: 2, name: '香蕉', price: 30 },
  { id: 3, name: '蘋果汁', price: 80 },
  { id: 4, name: '柳橙汁', price: 70 },
  { id: 5, name: '蘋果派', price: 120 },
]);

// 表單資料集中管理：適合用 reactive
const filters = reactive({
  keyword: '',
  maxPrice: 100,
});

const history = ref([]);

const filteredProducts = computed(() => {
  return products.value.filter((product) => {
    return (
      product.name.includes(filters.keyword) &&
      product.price <= filters.maxPrice
    );
  });
});

// 監聽 reactive 物件的屬性：要用 getter 函式
watch(
  () => filters.keyword,
  (newValue) => {
    if (newValue.trim()) {
      history.value.push(newValue.trim());
    }
  }
);

const reset = () => {
  // 逐一修改屬性，不能 filters = {...}，否則會失去響應式
  filters.keyword = '';
  filters.maxPrice = 100;
};
</script>

<template>
  <h2>商品搜尋</h2>

  <input v-model="filters.keyword" placeholder="請輸入商品名稱" />
  <input v-model.number="filters.maxPrice" type="number" placeholder="價格上限" />
  <button @click="reset">清除條件</button>

  <ul v-if="filteredProducts.length > 0">
    <li v-for="product in filteredProducts" :key="product.id">
      {{ product.name }} - ${{ product.price }}
    </li>
  </ul>
  <p v-else>找不到符合條件的商品</p>

  <h3>搜尋紀錄</h3>
  <ul>
    <li v-for="(keyword, index) in history" :key="index">
      {{ keyword }}
    </li>
  </ul>
</template>
```

**詳解：**

1. 搜尋條件（關鍵字、價格上限）是一組**集中管理的表單資料**，符合 `reactive()` 的使用情境；`products`、`history` 用 `ref()`。
2. `reactive()` 不需要 `.value`，所以 `filters.keyword` 可直接使用；但**不能**把 `filters` 整個重新賦值，要逐一修改屬性。
3. `v-model.number` 會把輸入值轉成數字；否則 `<input type="number">` 的值若是字串，比較時可能產生非預期結果。
4. `filteredProducts` 依賴 `keyword` 與 `maxPrice`，任一個改變就重新計算；原本的 `products` 完全不會被修改。
5. 監聽 `reactive` 物件的**單一屬性**時，`watch` 的來源要寫成 getter：`() => filters.keyword`，直接寫 `watch(filters.keyword, ...)` 只會傳入字串值而無法追蹤變化。
6. 搜尋紀錄這種「資料改變後執行額外操作（記錄）」的需求適合用 `watch`；過濾結果這種「根據資料算新結果」則適合 `computed`。
7. 列表 `key`：`products` 有唯一的 `id`；`history` 內容可能重複，且只會新增，所以這裡用 `index` 當 key 可以接受（一般情況仍建議用唯一 id）。

</details>
