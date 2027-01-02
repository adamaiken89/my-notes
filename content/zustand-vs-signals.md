# Zustand vs Signals

快照：2027 年 1 月（已對照 Zustand 5.1.1）。核心 Zustand 模式見 [Zustand - 指南](./zustand.md)。
Signals 函式庫與 TC39 提案仍在演進，依賴前請查閱最新文件確認套件細節。

## React 中的 Preact Signals

Signals（`@preact/signals-react`）採**值層級的細粒度反應性**，而非元件層級。

```typescript
// Signals 寫法
import { signal, computed } from '@preact/signals-react'

const count = signal(0)
const doubled = computed(() => count.value * 2)

function Counter() {
  // 無需 selector，於 .value 讀取處自動追蹤
  return <p>{doubled.value}</p>
}

function Controls() {
  return <button onClick={() => count.value++}>+1</button>
}
```

```typescript
// 對應的 Zustand 寫法
import { create } from 'zustand'

const useStore = create<{ count: number; doubled: number; inc: () => void }>()(
  (set) => ({
    count: 0,
    get doubled() {
      return this.count * 2
    },
    inc: () => set((s) => ({ count: s.count + 1 })),
  })
)

function Counter() {
  const doubled = useStore((s) => s.doubled)
  return <p>{doubled}</p>
}
```

## 主要差異

| 面向             | Zustand                             | Preact Signals                           |
| ---------------- | ----------------------------------- | ---------------------------------------- |
| **反應模型**     | 訂閱 + selector（元件層級）         | 推播式細粒度（值層級）                   |
| **重新渲染範圍** | 整個元件重新渲染                    | 精準 DOM 更新（需 Babel transform）      |
| **設定**         | 零設定                              | 需 Babel transform 或呼叫 `useSignals()` |
| **React 外使用** | `getState()` / `subscribe()`        | 讀取 `.value` + `effect()`               |
| **衍生狀態**     | 手動 selector 或 `get` + computed   | `computed()` 自動追蹤，無 deps array     |
| **中介層**       | persist、devtools、immer 等         | 無（自行接線）                           |
| **DevTools**     | 透過 `devtools()` 連 Redux DevTools | 內建無                                   |
| **Bundle**       | 核心小；取決於匯入內容              | Signals 核心加上 React 整合              |

## TC39 Signals 提案

截至 2027 年 1 月，[TC39 Signals 提案](https://github.com/tc39/proposal-signals)為
**Stage 1**、實驗階段，非 ECMAScript 標準，API 可能變動。以下語法僅示意：

```typescript
// 僅示意提案語法，非穩定標準 API
const count = new Signal.State(0);
const doubled = new Signal.Computed(() => count.get() * 2);

new Signal.Effect(() => console.log("count:", count.get()));
```

提案定位為供框架使用的底層原語，而非終端使用者 API；目前無法斷言 React 或 Zustand
何時採用。

**對 Zustand 使用者的影響：** 目前無需改變，`create`、`set`、`get` 用法不變。

## 何時選用哪個

- **Zustand**：全域應用狀態、跨元件共享狀態、需要中介層（persist、devtools）、vanilla JS 模組
- **Signals**：高頻更新（動畫、即時資料）、想要自動細粒度反應性，且能採用該函式庫的 React 整合
  （`useSignals()` 或 Babel transform）
- **兩者並用**：常見做法。signal 衍生的值可透過 `subscribe` 讀取 Zustand store，Zustand actions
  也可寫入 signals

---

## Zustand 取捨（附範例）

### 優勢

#### 1. 核心小、設定少

不需 Provider 或 Babel plugin。實際 bundle 大小取決於版本、匯入內容與 tree-shaking，
請自行量測（如 Bundlephobia、packagephobia），勿依賴固定數字。

#### 2. 可在 React 外使用

狀態可透過 `getState()`、`setState()` 與 actions 在 React 外讀寫：

```typescript
// 好：隨處讀寫 Zustand
import { useAuthStore } from "./stores/auth";

// API interceptor
api.interceptors.response.use(
  (res) => res,
  (err) => {
    if (err.status === 401) {
      useAuthStore.getState().logout(); // 可在 React 外執行
      navigate("/login");
    }
    return Promise.reject(err);
  },
);

// WebSocket handler
ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  useChatStore.getState().addMessage(data); // 不需元件
};
```

Signals 也能在 React 外讀寫 `.value`，但 React 版 Preact Signals 仍需元件呼叫 `useSignals()` 或
使用 Babel transform 追蹤依賴。

#### 3. 以 Selector 控制重新渲染

元件可只訂閱特定值或 actions：

```typescript
import { create } from "zustand";
import { useShallow } from "zustand/react/shallow";

type Store = {
  user: { name: string; avatar: string };
  notifications: { read: boolean }[];
  theme: "light" | "dark";
  updateUser: (name: string) => void;
};

const useStore = create<Store>()((set) => ({
  user: { name: "Alice", avatar: "alice.png" },
  notifications: [],
  theme: "dark",
  updateUser: (name) => set((state) => ({ user: { ...state.user, name } })),
}));

// 僅在 user.name 變動時重新渲染
const userName = useStore((s) => s.user.name);

// 僅在未讀數量變動時重新渲染
const unread = useStore((s) => s.notifications.filter((n) => !n.read).length);

// 穩定的 action 參考，本身不觸發重新渲染
const updateUser = useStore((s) => s.updateUser);

// 淺比較多個選取的值
const { name, theme } = useStore(
  useShallow((s) => ({ name: s.user.name, theme: s.theme })),
);
```

Signals 自動追蹤 `.value` 讀取，減少 selector 樣板，但 callback 或 `effect()` 內的讀取仍可能
產生非預期的訂閱。

#### 4. 中介層生態

```typescript
import { create } from "zustand";
import { persist, devtools, subscribeWithSelector } from "zustand/middleware";
import { immer } from "zustand/middleware/immer";

const useStore = create(
  devtools(
    persist(
      immer((set) => ({
        todos: [],
        addTodo: (text) =>
          set((state) => {
            state.todos.push({ id: Date.now(), text, done: false });
            // Immer 允許「變更式」語法
          }),
      })),
      { name: "todos" },
    ),
    { name: "TodoStore" },
  ),
);
```

使用 signals 時，persistence、devtools、immer 都需手動接線。

#### 5. 明確的更新邊界

更新通常經由 actions 內的 `set()`，便於追蹤與測試。選用 `immer` 時，變更式語法僅限該中介層
的 `set()` callback 內。

```typescript
// 原生 Zustand：回傳下一個狀態
set((state) => ({ count: state.count + 1 }));

// 使用 immer：於 set() 內變更
immer((set) => ({
  todos: [],
  addTodo: (text) =>
    set((state) => {
      state.todos.push({ text, done: false });
    }),
}));
```

這讓狀態轉換更易追蹤測試，但使用 Immer 等工具時，仍無法消除 proxy 或 mutation 機制。

---

### 限制

#### 1. 需手動最佳化 Selector（易踩坑）

Selector 寫錯會造成無限重新渲染或過度訂閱：

```typescript
import { create } from "zustand";

const useStore = create(() => ({
  count: 0,
  text: "hello",
  increment: () => {},
}));

// 壞：每次 render 產生新物件 → 無限迴圈
const { count: badCount, text: badText } = useStore((state) => ({
  count: state.count,
  text: state.text,
}));

// 壞：訂閱整個 store → 任何變動都重新渲染
const store = useStore();

// 壞：解構整個 store
const { count, increment } = useStore();
```

```typescript
// 好：原子 selector
const count = useStore((s) => s.count);
const text = useStore((s) => s.text);

// 好：useShallow 淺比較
import { useShallow } from "zustand/react/shallow";
const { count: shallowCount, text: shallowText } = useStore(
  useShallow((s) => ({ count: s.count, text: s.text })),
);
```

Signals 自動追蹤讀取，消除此坑；但 React 整合仍有取捨，如需 `useSignals()` 或 Babel
transform 才能達到最佳更新。

#### 2. 無內建衍生狀態

Zustand 沒有 `computed()` 等價物，需自行處理：

```typescript
// Zustand：於 selector 手動計算（重複呼叫時可能昂貴）
const useFilteredTodos = () => {
  const todos = useStore((s) => s.todos);
  const filter = useStore((s) => s.filter);
  return useMemo(
    () => todos.filter((t) => matches(t, filter)),
    [todos, filter],
  );
};

// 也可手動把計算值存入 state，但需自行維持同步
// Signals / Jotai：內建 computed
const count = signal(0);
const doubled = computed(() => count.value * 2); // 自動衍生與快取
```

可用 `subscribeWithSelector` 自行建立反應性，但不太順手。

#### 3. 多個 Store 協調麻煩

Zustand 鼓勵小型 store，但跨 store 邏輯需手動接線：

```typescript
import { subscribeWithSelector } from "zustand/middleware";

// 兩個需協調的 store
const useCartStore = create(
  subscribeWithSelector(() => ({ items: [], total: 0 })),
);
const useAuthStore = create(subscribeWithSelector(() => ({ user: null })));

// 同時依賴兩個 store 的 action
const checkout = () => {
  const user = useAuthStore.getState().user;
  if (!user) throw new Error("Not logged in");

  const items = useCartStore.getState().items;
  // ... 送出訂單
};

// subscribeWithSelector 可選取要監聽的 slice
useCartStore.subscribe(
  (s) => s.items,
  (items) => console.log("cart changed", items),
);
useAuthStore.subscribe(
  (s) => s.user,
  (user) => console.log("user changed", user),
);
```

使用 signals 時，可建立讀取兩個來源的 `computed(() => ...)`，自動追蹤跨 store 依賴。

#### 4. Selector 與解構 / Rest 衝突

```typescript
import { create } from "zustand";
import { useShallow } from "zustand/react/shallow";

const useStore = create(() => ({
  user: { name: "Alice", email: "alice@example.com", avatar: "alice.png" },
}));

// 壞：解構會訂閱整個物件
const { name: fullName, ...fullRest } = useStore((s) => s.user);
// fullRest 含 email 與 avatar，任一屬性變動都重新渲染

// 好：明確選取
const name = useStore((s) => s.user.name);
const rest = useStore(
  useShallow((s) => {
    const { name, ...rest } = s.user;
    return rest;
  }),
);
```

做法繁瑣且易錯；Signals 每個 `.value` 讀取獨立追蹤，無此問題。

#### 5. 無內建 Async / Suspense 支援

Zustand 是同步的，非同步流程需手寫：

```typescript
// Zustand：非同步 action
const useStore = create((set) => ({
  data: null,
  loading: false,
  error: null,
  fetchData: async () => {
    set({ loading: true });
    try {
      const data = await api.get("/data");
      set({ data, loading: false });
    } catch (error) {
      set({ error, loading: false });
    }
  },
}));

// TanStack Query：處理快取、去重、refetch、suspense 等
function useData() {
  return useQuery({
    queryKey: ["data"],
    queryFn: () => api.get("/data"),
  });
}
```

Zustand 官方建議**伺服器狀態用 TanStack Query**、用戶端狀態用 Zustand；Signals 也未解決此問題，
仍需 TanStack Query 等工具。

#### 6. 無類似 Context 的作用域（需額外實作）

Zustand store 是全域單例。若需作用域實例（如每個表單、功能、使用者 session 一個 store），
必須透過 React Context：

```typescript
// 以 Context 建立作用域 Zustand store
import { createContext, useContext, useRef } from 'react'
import { createStore, useStore } from 'zustand'

const FormContext = createContext(null)

function createFormStore() {
  return createStore((set) => ({
    values: {},
    errors: {},
    setField: (name, value) =>
      set((s) => ({ values: { ...s.values, [name]: value } })),
  }))
}

function FormProvider({ children }) {
  const storeRef = useRef(null)
  if (storeRef.current === null) {
    storeRef.current = createFormStore()
  }

  return (
    <FormContext.Provider value={storeRef.current}>
      {children}
    </FormContext.Provider>
  )
}

function useFormStore(selector) {
  const store = useContext(FormContext)
  if (!store) throw new Error('Missing FormProvider')
  return useStore(store, selector)
}
```

Signals 可在正確的 closure/模組宣告來限定作用域，無需 Context；但在 React 中仍需機制將
signal 生命週期綁定到元件。

---

## 總結表

| 關注點                 | Zustand                | Signals                     | 勝出                      |
| ---------------------- | ---------------------- | --------------------------- | ------------------------- |
| Bundle 大小            | 核心小；取決於匯入內容 | Signals 核心加上 React 整合 | 依應用量測                |
| 重新渲染粒度           | 元件                   | 值 / DOM                    | Signals                   |
| 學習曲線               | 低                     | 中（Babel、自動追蹤）       | Zustand                   |
| React 外使用           | 優秀                   | 良好                        | Zustand                   |
| 中介層                 | 內建                   | 無                          | Zustand                   |
| DevTools               | Redux DevTools         | 無                          | Zustand                   |
| 衍生狀態               | 手動                   | 內建 `computed()`           | Signals                   |
| Selector 正確性        | 手動（易踩坑）         | 自動追蹤                    | Signals                   |
| 作用域 / Context store | 需額外實作             | 自然                        | Signals                   |
| 非同步伺服器狀態       | 非其職責               | 非其職責                    | 平手（用 TanStack Query） |
| 生態成熟度             | 實戰驗證（5 年以上）   | 演進中                      | Zustand                   |
| TC39 提案狀態          | 可建立 adapter         | Stage 1 實驗中              | 未定                      |

**結論：** 需要小型 API、明確 actions、中介層、React 外使用時，Zustand 適合共享用戶端
狀態，並搭配 TanStack Query 處理伺服器狀態。需要細粒度更新、且團隊能接受
`useSignals()` 或 Babel transform 與自動追蹤時選 Signals。多數應用兩者皆可。
截至 2027 年 1 月 TC39 提案仍為 Stage 1，暫不應規劃依賴原生 signals。
