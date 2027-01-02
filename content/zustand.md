# Zustand 指南

Zustand 是小型、快速且可擴充的 React 狀態管理方案，可視為簡化版 Redux。

## 快速範例

```typescript
import { create } from 'zustand'

type State = {
  count: number
}

type Actions = {
  increment: (qty: number) => void
  decrement: (qty: number) => void
}

const useCountStore = create<State & Actions>()((set) => ({
  count: 0,
  increment: (qty: number) => set((state) => ({ count: state.count + qty })),
  decrement: (qty: number) => set((state) => ({ count: state.count - qty })),
}))

function Counter() {
  const count = useCountStore((state) => state.count)
  return <h1>{count}</h1>
}

function Controls() {
  const increment = useCountStore((state) => state.increment)
  return <button onClick={() => increment(1)}>+1</button>
}
```

重點：

- 型別上建議分開 `State` 與 `Actions`
- hook 接受 selector：`useCountStore((state) => state.count)`
- 只有選取到的狀態改變時，元件才會重新渲染
- Action 透過 `set` 更新狀態

## 為何選 Zustand？

- **避免 prop drilling**：跨層共享狀態
- **簡化 Redux 流程**：無 reducer、dispatch，直接更新
- **不需 Provider**：不必包 Context
- **效能較佳**：selector 避免多餘重新渲染
- **可在 React 外使用**：支援 vanilla JS/TS

## 核心概念

### 1. 建立 Store

`create` 接收函式，該函式取得 `set`（可選 `get`）並回傳初始狀態與 actions。

```typescript
const useCountStore = create<State & Actions>()((set, get) => ({
  count: 0,
  increment: (qty: number) => {
    const currentCount = get().count;
    if (currentCount < 100) {
      set((state) => ({ count: state.count + qty }));
    }
  },
  decrement: (qty: number) => set((state) => ({ count: state.count - qty })),
}));
```

### 2. Selectors

Selector 只訂閱 store 的特定部分，避免無關狀態變動造成重新渲染。

```typescript
// 好：只訂閱 count
const count = useCountStore((state) => state.count);

// 好：只訂閱 increment（參考穩定）
const increment = useCountStore((state) => state.increment);

// 好：多值 shallow 比較（Zustand v4.4+）
import { useShallow } from "zustand/react/shallow";
const { count: safeCount, increment: safeIncrement } = useCountStore(
  useShallow((state) => ({ count: state.count, increment: state.increment })),
);

// 或使用多個原子 selector
const selectedCount = useCountStore((state) => state.count);
const selectedIncrement = useCountStore((state) => state.increment);

// 壞：訂閱整個 state，任何變動都重新渲染
const store = useCountStore();

// 壞：每次 render 產生新物件，造成無限更新
const { count: badCount, increment: badIncrement } = useCountStore((state) => ({
  count: state.count,
  increment: state.increment,
}));
```

### 3. Actions

Action 透過 `set` 更新狀態。

#### 3.1 狀態合併

Zustand 自動合併頂層狀態，無需展開全部欄位：

```typescript
// 好：自動合併
set((state) => ({ count: state.count + 1 }));

// 也可但多餘：手動合併
set((state) => ({ ...state, count: state.count + 1 }));
```

巢狀物件需手動合併：

```typescript
type State = {
  user: {
    name: string;
    age: number;
  };
};

// 好
set((state) => ({
  user: { ...state.user, name: "John" },
}));

// 壞：age 欄位遺失
set((state) => ({
  user: { name: "John" },
}));
```

## 最佳實踐

### 1. 保持 Store 精簡

大型 store 拆成多個小型 store，或使用 slice 模式。

### 2. 直接引用 Action 函式

選取 action 時應取得穩定的函式參考：

```typescript
// 好：每次 render 都是同一函式參考
const increment = useCountStore((state) => state.increment);

// 壞：每次 render 建立新箭頭函式
const increment = () => useCountStore.getState().increment();
```

壞範式每次 render 都產生新函式，會破壞 `React.memo`、讓 `useEffect` 持續重跑、並造成多餘的
closure 配置與回收。selector 形式回傳 store creator 中定義的同一函式，整個 store
生命週期內都穩定。

### 3. 複雜更新使用 Immer

深層巢狀狀態可用 Immer 簡化：

```typescript
import { produce } from "immer";

type State = {
  deep: {
    nested: {
      obj: {
        count: number;
      };
    };
  };
};

const useStore = create<State & { immerInc: () => void }>()((set) => ({
  deep: {
    nested: {
      obj: {
        count: 0,
      },
    },
  },
  immerInc: () =>
    set(
      produce((state: State) => {
        ++state.deep.nested.obj.count;
      }),
    ),
}));
```

### 4. 停用合併（取代整個 State）

```typescript
// 取代整個 state
// Zustand v5：第二個參數是 boolean，不是 options 物件
set(newState, true);
```

### 5. 何時使用 `get()` / `getState()`

- **Store 定義內**：需要最新狀態快照或 async 邏輯時用 `get()`，避免 stale closure
- **React 外**：在 API client、事件處理、WebSocket 等用 `useStore.getState()`，只讀取不訂閱
- **React 元件內**：渲染用 `useStore((state) => ...)`；`getState()` 僅用於不需要重新渲染的一次性讀取

## 進階模式

### 模式 1：Store 外的 Actions

以 `setState` 在 store 外定義 actions：

```typescript
export const useBoundStore = create(() => ({
  count: 0,
  text: "hello",
}));

export const inc = () =>
  useBoundStore.setState((state) => ({ count: state.count + 1 }));

export const setText = (text: string) => useBoundStore.setState({ text });

// 元件中直接使用，不需 hook 包裝 action
const count = useBoundStore((state) => state.count);
```

優點：不需 hook 即可呼叫、利於 code splitting、可獨立匯入。缺點：型別較不安全、不易使用 `get()`。

### 模式 2：Slice 模式

將大型 store 拆成接收 `set`/`get` 並回傳部分 store 的 slice 函式。

```typescript
// fishSlice.ts
export const createFishSlice = (set: any) => ({
  fishes: 0,
  addFish: () => set((state: any) => ({ fishes: state.fishes + 1 })),
  removeFish: () => set((state: any) => ({ fishes: state.fishes - 1 })),
});

// bearSlice.ts
export const createBearSlice = (set: any) => ({
  bears: 0,
  addBear: () => set((state: any) => ({ bears: state.bears + 1 })),
  removeBear: () => set((state: any) => ({ bears: state.bears - 1 })),
});

// store.ts：組合 slice
export const useBoundStore = create((...a) => ({
  ...createBearSlice(...a),
  ...createFishSlice(...a),
}));
```

型別安全寫法：

```typescript
import { StateCreator } from "zustand";

type FishSlice = {
  fishes: number;
  addFish: () => void;
};

type BearSlice = {
  bears: number;
  addBear: () => void;
};

const createFishSlice: StateCreator<FishSlice> = (set) => ({
  fishes: 0,
  addFish: () => set((state) => ({ fishes: state.fishes + 1 })),
});

const createBearSlice: StateCreator<BearSlice> = (set) => ({
  bears: 0,
  addBear: () => set((state) => ({ bears: state.bears + 1 })),
});

export const useBoundStore = create<FishSlice & BearSlice>()((...a) => ({
  ...createFishSlice(...a),
  ...createBearSlice(...a),
}));
```

不要在 slice 內使用 `persist`，應套用在組合後的 store：

```typescript
import { create } from "zustand";
import { createBearSlice } from "./bearSlice";
import { createFishSlice } from "./fishSlice";
import { persist } from "zustand/middleware";

export const useBoundStore = create(
  persist(
    (...a) => ({
      ...createBearSlice(...a),
      ...createFishSlice(...a),
    }),
    { name: "bound-store" },
  ),
);
```

### 模式 3：自動產生 Selectors

```typescript
import { StoreApi, UseBoundStore } from "zustand";

type WithSelectors<S> = S extends { getState: () => infer T }
  ? S & { use: { [K in keyof T]: () => T[K] } }
  : never;

const createSelectors = <S extends UseBoundStore<StoreApi<object>>>(
  _store: S,
) => {
  const store = _store as WithSelectors<typeof _store>;
  store.use = {};
  for (const k of Object.keys(store.getState())) {
    (store.use as any)[k] = () => store((s) => s[k as keyof typeof s]);
  }

  return store;
};
```

```typescript
const useBearStoreBase = create(() => ({
  bears: 0,
  increment: () => {},
}));

const useBearStore = createSelectors(useBearStoreBase);

// 使用自動產生的 selectors
const bears = useBearStore.use.bears();
const increment = useBearStore.use.increment();
```

### 模式 4：使用 `combine`

```typescript
import { create } from "zustand";
import { combine } from "zustand/middleware";

const useBearStore = create(
  combine({ bears: 0 }, (set) => ({
    increase: (by: number) => set((state) => ({ bears: state.bears + by })),
  })),
);
```

`combine` 明確分離狀態與 actions，TypeScript 推論也更好。

## 中介層

### Persist

將狀態存到 localStorage/sessionStorage：

```typescript
import { create } from "zustand";
import { persist } from "zustand/middleware";

const useStore = create(
  persist(
    (set) => ({
      count: 0,
      increment: () => set((state) => ({ count: state.count + 1 })),
    }),
    {
      name: "storage-key", // localStorage key 名稱
      // 可選：只持久化部分狀態
      partialize: (state) => ({ count: state.count }),
    },
  ),
);
```

### DevTools

連接 Redux DevTools：

```typescript
import { create } from "zustand";
import { devtools } from "zustand/middleware";

const useStore = create(
  devtools(
    (set) => ({
      count: 0,
      increment: () => set((state) => ({ count: state.count + 1 })),
    }),
    { name: "MyStore" },
  ),
);
```

### 組合多個中介層

```typescript
import { create } from "zustand";
import { devtools, persist } from "zustand/middleware";

const useStore = create(
  devtools(
    persist(
      (set) => ({
        count: 0,
        increment: () => set((state) => ({ count: state.count + 1 })),
      }),
      { name: "storage-key" },
    ),
    { name: "MyStore" },
  ),
);
```

## Vanilla Store 與 React Store

### Vanilla Store（`createStore`）

React 外使用 Zustand：

```typescript
import { createStore } from "zustand/vanilla";

const store = createStore((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
}));

// React 外使用
store.getState().count;
store.getState().increment();

// React 內使用（需建立 hook）
import { useStore } from "zustand";

const count = useStore(store, (state) => state.count);
```

### React Store（`create`）

React 元件最常用：

```typescript
import { create } from "zustand";

const useStore = create((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
}));

// React 元件內使用
const count = useStore((state) => state.count);
```

## 常見陷阱與解法

### 1. 無限重新渲染

Selector 每次產生新物件會造成無限更新。

```typescript
// 壞：每次 render 產生新物件
const { count, text } = useStore((state) => ({
  count: state.count,
  text: state.text,
}));
```

解法：原子 selector 或 `useShallow`。

```typescript
// 好：分開 selector
const count = useStore((state) => state.count);
const text = useStore((state) => state.text);

// 好：useShallow 淺比較
import { useShallow } from "zustand/react/shallow";
const { count, text } = useStore(
  useShallow((state) => ({ count: state.count, text: state.text })),
);
```

### 2. Stale Closure

在 async 邊界前捕捉狀態快照、之後寫回，會覆蓋較新的更新。

```typescript
// 壞：捕捉當下 count，timeout 後覆蓋期間的更新
const incrementLater = () => {
  const currentCount = get().count;
  setTimeout(() => {
    set({ count: currentCount + 1 });
  }, 1000);
};
```

解法：使用函式更新讓 `set` 讀取最新狀態；`get()` 只用在需要立即讀取或判斷時。

```typescript
// 好：timeout 執行時讀取最新 count
const incrementLater = () => {
  setTimeout(() => {
    set((state) => ({ count: state.count + 1 }));
  }, 1000);
};
```

### 3. 過度訂閱

訂閱整個 store 會讓無關狀態變動也觸發重新渲染。

```typescript
// 壞：訂閱整個 store
const store = useStore();
```

解法：只選取需要的狀態。

```typescript
// 好：只訂閱 count
const count = useStore((state) => state.count);
```

## 完整範例：Todo App

```typescript
// types.ts
export type Todo = {
  id: string
  text: string
  completed: boolean
}

// store.ts
import { create } from 'zustand'
import { devtools, persist } from 'zustand/middleware'

type TodoState = {
  todos: Todo[]
  filter: 'all' | 'active' | 'completed'
}

type TodoActions = {
  addTodo: (text: string) => void
  toggleTodo: (id: string) => void
  deleteTodo: (id: string) => void
  setFilter: (filter: 'all' | 'active' | 'completed') => void
  clearCompleted: () => void
}

export const useTodoStore = create<TodoState & TodoActions>()(
  devtools(
    persist(
      (set) => ({
        // 狀態
        todos: [],
        filter: 'all',

        // Actions
        addTodo: (text: string) =>
          set((state) => ({
            todos: [
              ...state.todos,
              {
                id: Date.now().toString(),
                text,
                completed: false,
              },
            ],
          })),

        toggleTodo: (id: string) =>
          set((state) => ({
            todos: state.todos.map((todo) =>
              todo.id === id ? { ...todo, completed: !todo.completed } : todo
            ),
          })),

        deleteTodo: (id: string) =>
          set((state) => ({
            todos: state.todos.filter((todo) => todo.id !== id),
          })),

        setFilter: (filter: 'all' | 'active' | 'completed') =>
          set({ filter }),

        clearCompleted: () =>
          set((state) => ({
            todos: state.todos.filter((todo) => !todo.completed),
          })),
      }),
      { name: 'todo-storage' }
    ),
    { name: 'TodoStore' }
  )
)

// Selectors（衍生資料）
export const useFilteredTodos = () => {
  const todos = useTodoStore((state) => state.todos)
  const filter = useTodoStore((state) => state.filter)

  return todos.filter((todo) => {
    if (filter === 'active') return !todo.completed
    if (filter === 'completed') return todo.completed
    return true
  })
}

// Component.tsx
import { useState } from 'react'

function TodoApp() {
  const addTodo = useTodoStore((state) => state.addTodo)
  const setFilter = useTodoStore((state) => state.setFilter)
  const filter = useTodoStore((state) => state.filter)
  const filteredTodos = useFilteredTodos()
  const [text, setText] = useState('')

  return (
    <div>
      <form
        onSubmit={(event) => {
          event.preventDefault()
          const trimmed = text.trim()
          if (!trimmed) return
          addTodo(trimmed)
          setText('')
        }}
      >
        <input
          value={text}
          onChange={(event) => setText(event.target.value)}
        />
        <button type="submit">Add</button>
      </form>
      {(['all', 'active', 'completed'] as const).map((option) => (
        <button
          key={option}
          onClick={() => setFilter(option)}
          disabled={filter === option}
        >
          {option}
        </button>
      ))}
      <ul>
        {filteredTodos.map((todo) => (
          <TodoItem key={todo.id} todo={todo} />
        ))}
      </ul>
    </div>
  )
}

function TodoItem({ todo }: { todo: Todo }) {
  // 只訂閱 actions，不訂閱狀態
  const toggleTodo = useTodoStore((state) => state.toggleTodo)
  const deleteTodo = useTodoStore((state) => state.deleteTodo)

  return (
    <li>
      <input
        type="checkbox"
        checked={todo.completed}
        onChange={() => toggleTodo(todo.id)}
      />
      <span>{todo.text}</span>
      <button onClick={() => deleteTodo(todo.id)}>Delete</button>
    </li>
  )
}
```

## 快速參考

### 建立 Store

```typescript
import { create } from "zustand";

const useStore = create((set, get) => ({
  // 狀態
  count: 0,
  // Actions
  increment: () => set((state) => ({ count: state.count + 1 })),
}));
```

### 在元件中使用

```typescript
// 選取狀態
const count = useStore((state) => state.count);

// 選取 action
const increment = useStore((state) => state.increment);

// 多個值（使用 useShallow）
import { useShallow } from "zustand/react/shallow";
const { count: selectedCount, increment: selectedIncrement } = useStore(
  useShallow((state) => ({ count: state.count, increment: state.increment })),
);
```

### 更新狀態

```typescript
// 簡單更新
set({ count: 5 });

// 函式更新
set((state) => ({ count: state.count + 1 }));

// 讀取目前狀態
const currentCount = get().count;

// 取代整個狀態
set(newState, true);
```

### React 外使用

```typescript
// 讀取狀態
const count = useStore.getState().count;

// 更新狀態
useStore.setState({ count: 5 });

// 訂閱
const unsubscribe = useStore.subscribe((state) => {
  console.log("State changed:", state);
});
```

### `set` 注意事項

- **回傳預期狀態形狀**：物件型 store 用 `set((state) => ({ count: state.count + 3 }))`；回傳 `undefined` 等於 no-op
- **不要用 async updater**：`set(async (state) => ...)` 無效，非同步工作完成後再呼叫 `set`
- **`set` 只更新狀態**：不要在其中呼叫其他 store action，直接呼叫即可
- **不要把 Promise 放進狀態**：先 resolve 再 `set`，否則會破壞序列化與 selector
- **`set` 是同步的，但重新渲染會批次化**：後續 action 需要絕對最新狀態時用 `get()`

## 相關筆記

- [Zustand vs Signals](./zustand-vs-signals.md)

## 資源

- [官方文件](https://zustand.docs.pmnd.rs/)
- [Flux-Inspired Practice Guide](https://zustand.docs.pmnd.rs/guides/flux-inspired-practice)
- [Zustand with Context API – An Advanced Pattern](https://www.youtube.com/watch?v=1Fi4hK7L1ec)
- [5 Zustand BEST Practices in 5 Minutes](https://www.youtube.com/watch?v=6tEQ1nJZ51w)
- [Zustand - Complete Tutorial](https://www.youtube.com/watch?v=_ngCLZ5Iz-0)
- [Working with Zustand (tkdodo)](https://tkdodo.eu/blog/working-with-zustand)
- [Zustand and React Context (tkdodo)](https://tkdodo.eu/blog/zustand-and-react-context)
- [Combining Zustand with React Query](https://www.youtube.com/watch?v=QTZTUrAbjeo)
