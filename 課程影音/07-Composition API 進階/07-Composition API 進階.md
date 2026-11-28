[🏠 回到首頁](../../README.md)

# 07-Composition API 進階

## 7.1 computed 基本用法

### 1. 什麼是 computed？

`computed`（計算屬性）用來**根據既有的響應式資料，算出新的資料**。它最大的特色是**快取**：只要依賴的資料沒有改變，重複讀取時會直接回傳上次的結果，不會重新計算。

| 特性     | 說明                                                          |
| -------- | ------------------------------------------------------------- |
| 回傳值   | 回傳一個 ref，JS 中要用 `.value`，模板中自動解開              |
| 依賴追蹤 | 自動追蹤函式中**讀取到**的響應式資料，不需要手動指定          |
| 快取     | 依賴沒變就不重新計算                                          |
| 預設唯讀 | 只傳一個函式時不能賦值（需要賦值請看 7.1.1 的 Setter）        |

```js
import { ref, computed } from "vue";

const price = ref(100);
const quantity = ref(2);

// price 或 quantity 改變時，total 才會重新計算
const total = computed(() => price.value * quantity.value);

console.log(total.value); // 200
```

### 2. computed 與 method 的差異

| 項目       | `computed`                 | method（一般函式）           |
| ---------- | -------------------------- | ---------------------------- |
| 模板寫法   | `{{ total }}`              | `{{ getTotal() }}`           |
| 快取       | ✅ 有                      | ❌ 沒有，每次重新渲染都執行  |
| 能否傳參數 | 不能直接傳                 | 可以                         |
| 適用情境   | 由現有資料**算出**另一筆資料 | 回應事件、**執行動作**       |

> ⚠️ **computed 裡只做「計算並回傳」**：不要在裡面呼叫 API、修改其他資料或操作 DOM，這些「副作用」應該交給 `watch`。

> ⚠️ computed 只會追蹤**響應式資料**。例如 `computed(() => Date.now())` 沒有任何響應式依賴，算過一次後就不會再更新。

### 3. 範例：產品搜尋篩選功能

需求：依「關鍵字」與「分類」篩選產品，並顯示符合的筆數。

```vue
<script setup>
import { ref, computed } from "vue";

const keyword = ref("");
const category = ref("全部");

const products = ref([
  { id: 1, name: "無線滑鼠", category: "電腦周邊", price: 590 },
  { id: 2, name: "機械鍵盤", category: "電腦周邊", price: 2490 },
  { id: 3, name: "藍牙耳機", category: "影音設備", price: 1890 },
  { id: 4, name: "藍牙喇叭", category: "影音設備", price: 1290 },
  { id: 5, name: "USB 隨身碟", category: "儲存裝置", price: 350 },
]);

// 分類清單：由產品資料算出，用 Set 去除重複
const categories = computed(() => [
  "全部",
  ...new Set(products.value.map((item) => item.category)),
]);

// 篩選結果：keyword、category、products 任一改變就重新計算
const filteredProducts = computed(() => {
  const text = keyword.value.trim().toLowerCase();

  return products.value.filter((item) => {
    const matchName = item.name.toLowerCase().includes(text);
    const matchCategory =
      category.value === "全部" || item.category === category.value;
    return matchName && matchCategory;
  });
});
</script>

<template>
  <input v-model="keyword" placeholder="搜尋產品名稱" />
  <select v-model="category">
    <option v-for="item in categories" :key="item" :value="item">
      {{ item }}
    </option>
  </select>

  <p>共 {{ filteredProducts.length }} 筆</p>

  <ul>
    <li v-for="product in filteredProducts" :key="product.id">
      {{ product.name }}（{{ product.category }}）- ${{ product.price }}
    </li>
  </ul>
  <p v-if="filteredProducts.length === 0">查無符合的產品</p>
</template>
```

**重點：**

- 原始資料 `products` **保持不變**，篩選結果另外由 `computed` 產生，清除關鍵字後資料就會回來。
- 不需要在 `<input>` 上綁 `@input` 事件，`v-model` 改變 `keyword` 後，`computed` 會自動重新計算。
- 若要排序，請先複製陣列：`[...filteredProducts.value].sort(...)`。直接對原陣列 `sort()` 會改到原始資料。

### 7.1.1 computed 的 Getter 與 Setter

`computed` 傳入函式時，那個函式就是 **Getter**。如果也需要「寫入」，就改傳入一個含有 `get` 與 `set` 的物件。

| 名稱   | 觸發時機               | 用途                                 |
| ------ | ---------------------- | ------------------------------------ |
| `get`  | 讀取 computed 時       | 由來源資料算出結果，**必須 return**  |
| `set`  | 對 computed 賦值時     | 接收新值，反過來更新來源資料         |

範例：使用者輸入全名，使用 `computed` 取得 `firstName` 和 `lastName`。

```vue
<script setup>
import { ref, computed } from "vue";

const firstName = ref("John");
const lastName = ref("Wang");

const fullName = computed({
  // 讀取：把兩個欄位組成全名
  get() {
    return `${firstName.value} ${lastName.value}`.trim();
  },
  // 寫入：把全名拆回兩個欄位
  set(newValue) {
    // 以空白切開：第一段是 firstName，其餘是 lastName
    const [first = "", ...rest] = newValue.trim().split(/\s+/);
    firstName.value = first;
    lastName.value = rest.join(" ");
  },
});
</script>

<template>
  <!-- 使用 .lazy：離開輸入框或按 Enter 後才寫入 -->
  <input v-model.lazy="fullName" placeholder="請輸入全名，以空白分隔" />

  <p>First Name：{{ firstName }}</p>
  <p>Last Name：{{ lastName }}</p>
</template>
```

執行流程：

```text
輸入 "Mary Chen" ──▶ set("Mary Chen") ──▶ firstName = "Mary"、lastName = "Chen"
                                                    │
                             畫面更新 ◀── get() 重新計算 ◀┘
```

> ⚠️ **為什麼要用 `v-model.lazy`？** 若每打一個字就觸發 `set`，剛打完 `Mary ` 時，結尾的空白會被 `trim()` 去掉，`get` 回傳 `Mary`，導致**永遠打不出空白**。

> 💡 中文姓名通常沒有空白，且順序是「姓在前」，實務上拆分規則要依需求調整。

---

## 7.2 watch 與 watchEffect

`watch`：**響應式資料改變時**，進一步做其他操作（呼叫 API、寫入 `localStorage`、顯示提示等）。預設**一開始進入頁面不會觸發**，要等資料改變後才執行。

### 1. 基本語法

```js
watch(來源, (新值, 舊值) => {
  // 資料改變後要做的事
});
```

| 來源類型    | 寫法                  | 說明                                  |
| ----------- | --------------------- | ------------------------------------- |
| ref         | `watch(count, fn)`    | 直接傳 ref，**不要寫 `.value`**       |
| computed    | `watch(total, fn)`    | 用法和 ref 相同                       |
| getter 函式 | `watch(() => user.age, fn)` | 監聽 `reactive` 的某個屬性      |
| reactive    | `watch(user, fn)`     | 監聽整個物件，**自動深層監聽**        |
| 陣列        | `watch([a, b], fn)`   | 同時監聽多個來源（見 7.2.2）          |

> ⚠️ **常見錯誤：** `watch(count.value, fn)` 或 `watch(user.age, fn)` 傳進去的只是一個數字，Vue 無法追蹤。請改成 `watch(count, fn)`、`watch(() => user.age, fn)`。

### 2. 範例：取得新舊值

```vue
<script setup>
import { ref, watch } from "vue";

const keyword = ref("");
const message = ref("尚未輸入");

watch(keyword, (newValue, oldValue) => {
  message.value = `舊值：「${oldValue}」，新值：「${newValue}」`;
  console.log("新值：", newValue, "舊值：", oldValue);
});
</script>

<template>
  <input v-model="keyword" placeholder="請輸入文字" />
  <p>{{ message }}</p>
</template>
```

剛進入頁面時顯示「尚未輸入」，代表 `watch` 的函式還沒被執行；輸入文字後才會觸發。

### 3. computed 與 watch 怎麼選？

| 項目         | `computed`             | `watch`                            |
| ------------ | ---------------------- | ---------------------------------- |
| 目的         | **算出**一個新資料     | 資料改變時**做某件事**             |
| 回傳值       | 有（ref）              | 沒有可用的資料（回傳停止監聽的函式） |
| 快取         | ✅                     | 無此概念                           |
| 非同步操作   | ❌ 不適合              | ✅ 適合                            |
| 取得舊值     | 一般不使用             | ✅ 可以                            |

> 口訣：**要「值」用 `computed`，要「動作」用 `watch`。**

### 7.2.1 watch 的 immediate 與 deep

`watch` 的第三個參數是設定物件：

```js
watch(來源, 回呼函式, { immediate: true, deep: true });
```

#### immediate

`immediate: true`：**載入時立即執行一次**回呼函式，之後資料改變時照常觸發。

範例：修改上面取得新舊值的範例，加入 `immediate`，使得載入時立即執行。

```vue
<script setup>
import { ref, watch } from "vue";

const keyword = ref("Vue");
const message = ref("尚未輸入");

watch(
  keyword,
  (newValue, oldValue) => {
    // 第一次執行時沒有舊值，oldValue 是 undefined
    message.value = `舊值：「${oldValue ?? "無"}」，新值：「${newValue}」`;
  },
  { immediate: true },
);
</script>

<template>
  <input v-model="keyword" placeholder="請輸入文字" />
  <p>{{ message }}</p>
</template>
```

進入頁面就會顯示「舊值：「無」，新值：「Vue」」。

> 💡 常見用途：進入頁面時先依預設條件呼叫一次 API，之後條件改變再重新呼叫。

#### deep

`deep: true`：**深層監聽**，連物件或陣列**內部**的資料改變也會觸發。

用 `ref` 存放物件時，`watch` 預設只在 **整個 `.value` 被替換** 時觸發：

```vue
<script setup>
import { ref, watch } from "vue";

const user = ref({ name: "小明", profile: { age: 18 } });
const logs = ref([]);

// ❌ 沒有 deep：修改內部屬性不會觸發
watch(user, () => {
  logs.value.push("一般監聽：被觸發");
});

// ✅ 有 deep：內部任何一層改變都會觸發
watch(
  user,
  (newValue, oldValue) => {
    logs.value.push(`深層監聽：被觸發，新舊值相同？${newValue === oldValue}`);
  },
  { deep: true },
);

const addAge = () => {
  user.value.profile.age++; // 修改內部屬性
};

const replaceUser = () => {
  user.value = { name: "小華", profile: { age: 20 } }; // 整個替換
};
</script>

<template>
  <p>{{ user.name }}：{{ user.profile.age }} 歲</p>
  <button @click="addAge">年齡 +1</button>
  <button @click="replaceUser">整個替換</button>

  <ul>
    <li v-for="(log, index) in logs" :key="index">{{ log }}</li>
  </ul>
</template>
```

| 操作     | 一般監聽  | 深層監聽 | 深層監聽的新舊值     |
| -------- | --------- | -------- | -------------------- |
| 年齡 +1  | ❌ 不觸發 | ✅ 觸發  | **相同**（同一物件） |
| 整個替換 | ✅ 觸發   | ✅ 觸發  | 不同                 |

> ⚠️ **深層監聽拿不到舊值：** 只修改內部屬性時，`newValue` 與 `oldValue` 指向**同一個物件**（回想第 1 章的「傳參考」）。若需要舊值，請用 getter 監聽特定屬性：

```js
watch(
  () => user.value.profile.age,
  (newAge, oldAge) => {
    console.log(oldAge, "→", newAge); // 18 → 19
  },
);
```

> ⚠️ `deep` 需要走訪物件的每一層，資料量大時有效能成本。能用 getter 指定屬性就不要整包深層監聽。

### 7.2.2 watch 同時監聽多個來源

把多個來源放進陣列，回呼函式的新值、舊值也會是**相同順序**的陣列。任一來源改變就會觸發。

範例：監聽姓、名兩個欄位，任一改變就記錄新舊值。

```vue
<script setup>
import { ref, watch } from "vue";

const firstName = ref("小明");
const lastName = ref("王");
const message = ref("尚未修改");

watch(
  [lastName, firstName],
  ([newLast, newFirst], [oldLast, oldFirst]) => {
    message.value = `${oldLast}${oldFirst} → ${newLast}${newFirst}`;
  },
);
</script>

<template>
  <input v-model="lastName" placeholder="姓" />
  <input v-model="firstName" placeholder="名" />
  <p>{{ message }}</p>
</template>
```

來源類型可以混用：

```js
watch([keyword, () => filter.category, total], ([k, c, t]) => {
  // keyword 是 ref、filter 是 reactive、total 是 computed
});
```

### 7.2.3 watchEffect 自動追蹤使用到的響應式資料

`watchEffect` 只需要傳一個函式：**函式裡讀到哪些響應式資料，就自動監聽哪些**，而且**載入時會立即執行一次**。

```vue
<script setup>
import { ref, watchEffect } from "vue";

const keyword = ref("");
const page = ref(1);
const message = ref("");

// 讀到了 keyword 與 page，任一改變就重新執行
watchEffect(() => {
  message.value = `搜尋「${keyword.value}」，第 ${page.value} 頁`;
});
</script>

<template>
  <input v-model="keyword" placeholder="關鍵字" />
  <button @click="page++">下一頁</button>
  <p>{{ message }}</p>
</template>
```

> 💡 這個範例是為了示範自動追蹤。若只是組合出一段文字，實務上應該用 `computed`。

#### watch 與 watchEffect 比較

| 項目             | `watch`                    | `watchEffect`                |
| ---------------- | -------------------------- | ---------------------------- |
| 監聽來源         | **手動指定**               | **自動追蹤**函式中讀到的資料 |
| 載入時執行       | 預設否（`immediate` 才會） | ✅ 一定執行                  |
| 取得舊值         | ✅ 可以                    | ❌ 不行                      |
| 適用情境         | 需要精準控制、需要舊值     | 依賴多、且載入時就要執行     |

> ⚠️ `watchEffect` 若傳入 `async` 函式，只會追蹤**第一個 `await` 之前**讀取的資料。

```js
watchEffect(async () => {
  const id = userId.value; // ✅ await 之前讀取：會追蹤
  await fetchUser(id);
  console.log(page.value); // ❌ await 之後讀取：不會追蹤
});
```

### 補充：清除副作用與停止監聽

資料連續改變時，可以用 `onCleanup` 取消上一次還沒完成的工作。它會在**下一次執行前**以及**監聽停止時**被呼叫。以下是「停止輸入 0.5 秒後才搜尋」（防抖 debounce）：

```js
// watchEffect：onCleanup 是第一個參數
watchEffect((onCleanup) => {
  const text = keyword.value;
  const timer = setTimeout(() => {
    console.log("搜尋：", text);
  }, 500);
  onCleanup(() => clearTimeout(timer));
});

// watch：onCleanup 是第三個參數
watch(keyword, (newValue, oldValue, onCleanup) => {
  const timer = setTimeout(() => {
    console.log("搜尋：", newValue);
  }, 500);
  onCleanup(() => clearTimeout(timer));
});
```

`watch` 與 `watchEffect` 都會回傳一個**停止函式**：

```js
const stop = watch(count, (value) => {
  if (value >= 10) stop(); // 之後不再監聽
});
```

> 💡 在 `<script setup>` 中同步建立的監聽，元件移除時會**自動停止**，通常不需要手動呼叫。

> 💡 回呼函式預設在**畫面更新之前**執行。若要在回呼中讀取更新後的 DOM，加上 `{ flush: "post" }`。

---

## 7.4 Vue 生命週期完整解析

### 1. 生命週期流程

生命週期是指元件從**建立、掛載、更新到移除**的整個過程。Vue 提供對應的函式（hook），讓我們在特定時間點執行程式。（入門介紹可回顧[第 3 章](<../03-Vue.js 核心架構與資料綁定/03-Vue.js 核心架構與資料綁定.md>)）

```mermaid
flowchart TD
    A["執行 script setup（建立資料、函式、監聽）"] --> B["onBeforeMount"]
    B --> C["建立 DOM 並顯示到畫面"]
    C --> D["onMounted"]
    D -->|"資料改變"| E["onBeforeUpdate"]
    E --> F["更新 DOM"]
    F --> G["onUpdated"]
    G -->|"資料再次改變"| E
    D -->|"元件要被移除"| H["onBeforeUnmount"]
    G -->|"元件要被移除"| H
    H --> I["onUnmounted"]
```

### 2. 常用的生命週期函式

| 函式              | 執行時機             | 常見用途                                   |
| ----------------- | -------------------- | ------------------------------------------ |
| `onBeforeMount`   | 掛載到畫面**之前**   | 較少使用（此時還拿不到 DOM）               |
| `onMounted`       | 掛載到畫面**之後**   | 呼叫 API、操作 DOM、初始化第三方套件       |
| `onBeforeUpdate`  | DOM 更新**之前**     | 讀取更新前的 DOM 狀態（如捲軸位置）        |
| `onUpdated`       | DOM 更新**之後**     | 讀取更新後的 DOM                           |
| `onBeforeUnmount` | 元件移除**之前**     | 移除前的收尾（DOM 還存在）                 |
| `onUnmounted`     | 元件移除**之後**     | 清除計時器、移除事件監聽、關閉連線         |

> 💡 Options API 的 `beforeCreate`、`created` 在 Composition API 中沒有對應函式，直接把程式寫在 `<script setup>` 裡即可。

> ⚠️ 不要在 `onUpdated` 中修改響應式資料，可能造成「更新 → 修改 → 再更新」的無限迴圈。

> ⚠️ 生命週期函式要在 `<script setup>` 中**同步註冊**，不要放在 `setTimeout` 等非同步回呼裡呼叫，否則不會生效。

### 3. 範例：觀察生命週期

用 `v-if` 控制子元件的建立與移除，打開 Console（F12）觀察順序。

`LifeCycle.vue`（子元件）

```vue
<script setup>
import {
  ref,
  onBeforeMount,
  onMounted,
  onBeforeUpdate,
  onUpdated,
  onBeforeUnmount,
  onUnmounted,
} from "vue";

const seconds = ref(0);
const box = ref(null); // 對應模板中的 ref="box"
let timer = null; // 不需要顯示在畫面上，用一般變數即可

console.log("1. setup");

onBeforeMount(() => {
  console.log("2. onBeforeMount，DOM：", box.value); // null
});

onMounted(() => {
  console.log("3. onMounted，DOM：", box.value); // <div>
  timer = setInterval(() => {
    seconds.value++;
  }, 1000);
});

onBeforeUpdate(() => {
  console.log("onBeforeUpdate");
});

onUpdated(() => {
  console.log("onUpdated");
});

onBeforeUnmount(() => {
  console.log("onBeforeUnmount");
});

onUnmounted(() => {
  console.log("onUnmounted");
  clearInterval(timer); // 一定要清除，否則計時器會一直執行
});
</script>

<template>
  <div ref="box">已經過 {{ seconds }} 秒</div>
</template>
```

`App.vue`（父元件）

```vue
<script setup>
import { ref } from "vue";
import LifeCycle from "./LifeCycle.vue";

const show = ref(true);
</script>

<template>
  <button @click="show = !show">{{ show ? "移除" : "建立" }}子元件</button>
  <LifeCycle v-if="show" />
</template>
```

> ⚠️ **誰建立的，就由誰清除：** `setInterval`、`window.addEventListener`、第三方套件實例都不會跟著元件自動清除，要在 `onUnmounted` 處理。

### 4. 父子元件的掛載順序

```text
父 setup
父 onBeforeMount
  子 setup
  子 onBeforeMount
  子 onMounted
父 onMounted
```

**子元件會先掛載完成，父元件才完成掛載**。

### 7.4.1 KeepAlive

預設情況下，元件切換掉就會被**移除**，再切回來時重新建立，原本輸入的內容會消失。

`<KeepAlive>` 是 Vue 內建元件，可以把被切換掉的元件**快取在記憶體中**，保留狀態。

#### 範例：頁籤切換保留輸入內容

`TabForm.vue`

```vue
<script setup>
import { ref, onMounted, onUnmounted, onActivated, onDeactivated } from "vue";

const text = ref("");

onMounted(() => console.log("TabForm onMounted"));
onUnmounted(() => console.log("TabForm onUnmounted"));
onActivated(() => console.log("TabForm onActivated"));
onDeactivated(() => console.log("TabForm onDeactivated"));
</script>

<template>
  <input v-model="text" placeholder="輸入文字後切換頁籤" />
</template>
```

`TabAbout.vue`

```vue
<template>
  <p>這是說明頁籤</p>
</template>
```

`App.vue`

```vue
<script setup>
import { shallowRef } from "vue";
import TabForm from "./TabForm.vue";
import TabAbout from "./TabAbout.vue";

// 存放元件本身時使用 shallowRef，避免元件物件被深層響應式處理
const currentTab = shallowRef(TabForm);
</script>

<template>
  <button @click="currentTab = TabForm">表單</button>
  <button @click="currentTab = TabAbout">說明</button>

  <KeepAlive>
    <component :is="currentTab" />
  </KeepAlive>
</template>
```

把 `<KeepAlive>` 拿掉再試一次，就能比較出差異。

#### KeepAlive 專屬的生命週期

| 函式            | 執行時機                                         |
| --------------- | ------------------------------------------------ |
| `onActivated`   | 元件**首次掛載**時，以及每次**從快取取出**顯示時 |
| `onDeactivated` | 元件**進入快取**時，以及最後被移除時             |

| 動作         | 沒有 KeepAlive | 有 KeepAlive                  |
| ------------ | -------------- | ----------------------------- |
| 首次顯示     | `onMounted`    | `onMounted` → `onActivated`   |
| 切換離開     | `onUnmounted`  | `onDeactivated`               |
| 再次切回     | `onMounted`    | `onActivated`                 |
| 輸入的內容   | 消失           | **保留**                      |

> ⚠️ 被快取的元件再次顯示時**不會**重新執行 `onMounted`。若每次顯示都要更新資料，請寫在 `onActivated`。

> ⚠️ 進入快取並不會觸發 `onUnmounted`，計時器仍在執行。需要暫停時請在 `onDeactivated` 處理。

#### include、exclude、max

| 屬性      | 說明                                                 |
| --------- | ---------------------------------------------------- |
| `include` | **只快取**名稱符合的元件                             |
| `exclude` | 名稱符合的元件**不快取**                             |
| `max`     | 最多快取幾個實例，超過時移除**最久沒被使用**的那一個 |

```vue
<KeepAlive include="TabForm,TabList" :max="5">
  <component :is="currentTab" />
</KeepAlive>
```

> 💡 `include`／`exclude` 比對的是元件的 `name`。使用 `<script setup>` 時，名稱會依**檔名**自動推斷（`TabForm.vue` → `TabForm`），也可以用 `defineOptions({ name: "TabForm" })` 指定。

> 💡 搭配 Vue Router 快取頁面的寫法（Router 詳見第 9 章）：

```vue
<RouterView v-slot="{ Component }">
  <KeepAlive>
    <component :is="Component" />
  </KeepAlive>
</RouterView>
```

---

## 7 章總結

1. `computed` 由既有資料算出新資料，有**快取**；需要寫入時提供 `get` 與 `set`。
2. `watch` 在資料改變時**執行動作**，可取得新舊值，預設載入時不執行。
3. `immediate` 讓監聽載入時先執行一次；`deep` 監聽物件內部變化。
4. 監聽多個來源用陣列；監聽 `reactive` 的單一屬性用 getter 函式。
5. `watchEffect` 自動追蹤依賴、載入時立即執行，但拿不到舊值。
6. `onMounted` 適合呼叫 API 與操作 DOM；`onUnmounted` 負責清除副作用。
7. `<KeepAlive>` 快取元件保留狀態，搭配 `onActivated`、`onDeactivated`。

---

## 📝 練習題

> 範圍：7.1 computed、7.2 watch 與 watchEffect、7.4 生命週期與 KeepAlive
> 建議先自己作答，再展開「答案與詳解」對照。

### 選擇題（共 10 題）

#### Q1. 關於 `computed`，下列敘述何者正確？

- (A) 每次讀取都會重新計算
- (B) 依賴的響應式資料沒有改變時，會回傳快取的結果
- (C) 必須手動指定要監聽哪些資料
- (D) 最適合用來呼叫 API

<details>
<summary>答案與詳解</summary>

**答案：(B)**

`computed` 會自動追蹤依賴並快取結果。呼叫 API 屬於副作用，應使用 `watch` 或生命週期函式。

</details>

#### Q2. 下列程式碼執行後會如何？

```js
const price = ref(100);
const double = computed(() => price.value * 2);
double.value = 500;
```

- (A) `price` 變成 250
- (B) `double` 變成 500
- (C) 寫入失敗並出現警告，因為只有 getter 的 computed 是唯讀的
- (D) `double` 變成一般變數

<details>
<summary>答案與詳解</summary>

**答案：(C)**

只傳一個函式時只有 getter。要能賦值，必須傳入含 `get` 與 `set` 的物件。

</details>

#### Q3. computed 的 `set` 函式在什麼時候執行？

- (A) 元件掛載時
- (B) 讀取 computed 時
- (C) 對 computed 賦值時
- (D) 依賴資料改變時

<details>
<summary>答案與詳解</summary>

**答案：(C)**

對 computed 賦值（例如 `v-model` 寫入）時會呼叫 `set`，通常用來反向更新來源資料。

</details>

#### Q4. `const user = reactive({ age: 18 })`，要監聽 `age`，正確寫法為何？

- (A) `watch(user.age, fn)`
- (B) `watch(() => user.age, fn)`
- (C) `watch("user.age", fn)`
- (D) `watch(user.age.value, fn)`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

`user.age` 只是一個數字，無法追蹤；要用 getter 函式讓 Vue 在讀取時建立依賴。

</details>

#### Q5. 沒有設定任何選項時，`watch(count, fn)` 的 `fn` 何時第一次執行？

- (A) 元件建立時立即執行
- (B) `onMounted` 之後立即執行
- (C) `count` 第一次改變時
- (D) 永遠不會執行

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`watch` 預設是惰性的。要載入時立即執行，需加上 `{ immediate: true }`。

</details>

#### Q6. 下列程式碼中，按下按鈕後 `fn` 不會執行，原因為何？

```js
const user = ref({ age: 18 });
watch(user, fn);
const onClick = () => user.value.age++;
```

- (A) `ref` 不能存放物件
- (B) 監聽 ref 時預設只偵測 `.value` 被替換，內部變化需要 `deep: true`
- (C) `watch` 只能監聽字串
- (D) 缺少 `immediate: true`

<details>
<summary>答案與詳解</summary>

**答案：(B)**

加上 `{ deep: true }`，或改用 `watch(() => user.value.age, fn)`。

</details>

#### Q7. 關於 `watchEffect`，下列敘述何者**錯誤**？

- (A) 載入時會立即執行一次
- (B) 自動追蹤函式中讀取的響應式資料
- (C) 回呼函式可以取得舊值
- (D) 回傳值是用來停止監聽的函式

<details>
<summary>答案與詳解</summary>

**答案：(C)**

`watchEffect` 沒有新舊值參數。需要舊值時請使用 `watch`。

</details>

#### Q8. 元件中使用了 `setInterval`，最適合在哪裡清除？

- (A) `onMounted`
- (B) `onUpdated`
- (C) `onBeforeMount`
- (D) `onUnmounted`

<details>
<summary>答案與詳解</summary>

**答案：(D)**

計時器不會隨元件移除而自動停止，必須在移除時用 `clearInterval` 清除。

</details>

#### Q9. 父元件包含一個子元件，兩者的 `onMounted` 執行順序為何？

- (A) 父元件先
- (B) 子元件先
- (C) 同時執行
- (D) 順序隨機

<details>
<summary>答案與詳解</summary>

**答案：(B)**

父元件的畫面包含子元件，要等子元件掛載完成，父元件才算掛載完成。

</details>

#### Q10. 使用 `<KeepAlive>` 快取的元件，再次切換回來時會觸發哪一個？

- (A) `onMounted`
- (B) `onBeforeMount`
- (C) `onActivated`
- (D) `onUnmounted`

<details>
<summary>答案與詳解</summary>

**答案：(C)**

元件沒有被移除，所以不會重新掛載，只會觸發 `onActivated`。

</details>

### 實作題（共 3 題）

#### P1. 購物車金額計算（computed）

1. 清單包含商品名稱、單價、數量
2. 數量可用輸入框修改
3. 使用 `computed` 顯示總金額
4. 總金額滿 1000 免運，否則運費 80，顯示應付金額

<details>
<summary>參考解答</summary>

```vue
<script setup>
import { ref, computed } from "vue";

const cart = ref([
  { id: 1, name: "筆記本", price: 80, qty: 2 },
  { id: 2, name: "鋼筆", price: 450, qty: 1 },
]);

const total = computed(() =>
  cart.value.reduce((sum, item) => sum + item.price * item.qty, 0),
);
const shipping = computed(() => (total.value >= 1000 ? 0 : 80));
const payment = computed(() => total.value + shipping.value);
</script>

<template>
  <ul>
    <li v-for="item in cart" :key="item.id">
      {{ item.name }} ${{ item.price }} ×
      <input v-model.number="item.qty" type="number" min="1" />
    </li>
  </ul>
  <p>商品總金額：{{ total }}</p>
  <p>運費：{{ shipping }}</p>
  <p>應付金額：{{ payment }}</p>
</template>
```

**重點：** `computed` 可以依賴另一個 `computed`；`v-model.number` 讓輸入值維持數字型別。

</details>

#### P2. 自動儲存草稿（watch + localStorage）

1. 一個 `<textarea>` 輸入草稿
2. 內容改變時存入 `localStorage`
3. 重新整理後內容仍存在
4. 顯示目前字數

<details>
<summary>參考解答</summary>

```vue
<script setup>
import { ref, computed, watch } from "vue";

const STORAGE_KEY = "draft";
const draft = ref(localStorage.getItem(STORAGE_KEY) ?? "");
const length = computed(() => draft.value.length);

watch(draft, (value) => {
  localStorage.setItem(STORAGE_KEY, value);
});
</script>

<template>
  <textarea v-model="draft" rows="5" placeholder="輸入草稿"></textarea>
  <p>目前字數：{{ length }}</p>
</template>
```

**重點：** 字數是「算出值」用 `computed`；寫入 `localStorage` 是「動作」用 `watch`。

</details>

#### P3. 視窗寬度偵測（生命週期）

1. 顯示目前視窗寬度
2. 視窗大小改變時即時更新
3. 元件移除時移除事件監聽

<details>
<summary>參考解答</summary>

```vue
<script setup>
import { ref, onMounted, onUnmounted } from "vue";

const width = ref(0);

const updateWidth = () => {
  width.value = window.innerWidth;
};

onMounted(() => {
  updateWidth(); // 先取得一次初始值
  window.addEventListener("resize", updateWidth);
});

onUnmounted(() => {
  window.removeEventListener("resize", updateWidth);
});
</script>

<template>
  <p>目前視窗寬度：{{ width }}px</p>
</template>
```

**重點：** `addEventListener` 與 `removeEventListener` 必須傳入**同一個函式參考**，所以不能直接寫匿名函式。

</details>
