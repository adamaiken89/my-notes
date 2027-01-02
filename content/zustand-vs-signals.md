# Zustand vs Signals

Snapshot: January 2027 (checked against Zustand 5.1.1). For core Zustand patterns, see
[Zustand - Guide](./zustand.md). Signals libraries and the TC39 proposal are evolving; verify package details against
current docs before relying on them.

## Preact Signals in React

Signals (via `@preact/signals-react`) take a different approach: **fine-grained reactivity at the value level**, not the
component level.

```typescript
// Signals approach
import { signal, computed } from '@preact/signals-react'

const count = signal(0)
const doubled = computed(() => count.value * 2)

function Counter() {
  // No selector — auto-tracked at the .value read site
  return <p>{doubled.value}</p>
}

function Controls() {
  return <button onClick={() => count.value++}>+1</button>
}
```

```typescript
// Zustand equivalent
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

## Key Differences

| Aspect | Zustand | Preact Signals |
| --- | --- | --- |
| **Reactivity model** | Subscribe + selector (component-level) | Push-based granular (value-level) |
| **Re-render scope** | Whole component re-renders | Pinpoint DOM updates (with Babel transform) |
| **Setup** | Zero config | Requires Babel transform or `useSignals()` call |
| **Outside React** | `getState()` / `subscribe()` | `.value` read + `effect()` |
| **Derived state** | Manual selector or `get` + computed | `computed()` — auto-tracking, no deps array |
| **Middleware** | persist, devtools, immer, etc. | None (bring your own) |
| **DevTools** | Redux DevTools via `devtools()` | None built-in |
| **Bundle** | Small core; depends on imports | Signals core plus React integration |

## TC39 Signals proposal

As of January 2027, the [TC39 Signals proposal](https://github.com/tc39/proposal-signals) is **Stage 1** and
experimental. It is not part of ECMAScript and the API may change. The syntax below is illustrative, not production API:

```typescript
// Illustrative proposal syntax only — not a stable standard API
const count = new Signal.State(0)
const doubled = new Signal.Computed(() => count.get() * 2)

new Signal.Effect(() => console.log('count:', count.get()))
```

The proposal is intended as a primitive for frameworks rather than a direct end-user API. It is too early to assume
how or when React or Zustand will adopt it.

**What changes for Zustand users?** Nothing required today. The API you write (`create`, `set`, `get`) stays the same.

## When to use which

- **Zustand** — global app state, cross-component shared state, state with side-effect middleware (persist, devtools),
  vanilla JS modules
- **Signals** — high-frequency updates (animations, real-time data), you want automatic fine-grained reactivity,
  and your app can adopt the library's React integration (`useSignals()` or the Babel transform)
- **Both** — not uncommon. A signal-based derived value can read from a Zustand store via `subscribe`, and Zustand
  actions can write to signals.

---

## Zustand trade-offs (with examples)

### Strengths

#### 1. Small Core, Minimal Setup

Zustand has a small core and does not require a provider or Babel plugin. Actual bundle impact depends on the version,
imports, and tree-shaking, so measure it for your app (for example with Bundlephobia or packagephobia against the
installed versions) rather than relying on fixed figures.

#### 2. Works Outside React

Zustand state can be read and updated outside React through `getState()`, `setState()`, and actions:

```typescript
// ✅ Zustand: Read/write from anywhere
import { useAuthStore } from './stores/auth'

// In an API interceptor
api.interceptors.response.use(
  (res) => res,
  (err) => {
    if (err.status === 401) {
      useAuthStore.getState().logout() // works outside React
      navigate('/login')
    }
    return Promise.reject(err)
  }
)

// In a WebSocket handler
ws.onmessage = (event) => {
  const data = JSON.parse(event.data)
  useChatStore.getState().addMessage(data) // no component needed
}
```

Signals can do this too (.value outside React), but Preact Signals for React needs the component to call `useSignals()`
or use the Babel transform to track dependencies.

#### 3. Selector-Based Re-render Control

Components can subscribe to specific values or actions:

```typescript
import { create } from 'zustand'
import { useShallow } from 'zustand/react/shallow'

type Store = {
  user: { name: string; avatar: string }
  notifications: { read: boolean }[]
  theme: 'light' | 'dark'
  updateUser: (name: string) => void
}

const useStore = create<Store>()((set) => ({
  user: { name: 'Alice', avatar: 'alice.png' },
  notifications: [],
  theme: 'dark',
  updateUser: (name) =>
    set((state) => ({ user: { ...state.user, name } })),
}))

// Only re-renders when user.name changes
const userName = useStore((s) => s.user.name)

// Only re-renders when the unread count changes
const unread = useStore(
  (s) => s.notifications.filter((n) => !n.read).length
)

// Stable action reference — does not trigger re-renders by itself
const updateUser = useStore((s) => s.updateUser)

// Shallow compare multiple selected values
const { name, theme } = useStore(
  useShallow((s) => ({ name: s.user.name, theme: s.theme }))
)
```

Signals auto-track `.value` reads, which reduces selector boilerplate, but reads inside callbacks or `effect()` can
still create subscriptions you did not intend.

#### 4. Middleware Ecosystem

Built-in middleware options include:

```typescript
import { create } from 'zustand'
import { persist, devtools, subscribeWithSelector } from 'zustand/middleware'
import { immer } from 'zustand/middleware/immer'

const useStore = create(
  devtools(
    persist(
      immer((set) => ({
        todos: [],
        addTodo: (text) =>
          set((state) => {
            state.todos.push({ id: Date.now(), text, done: false })
            // Immer allows "mutative" syntax
          }),
      })),
      { name: 'todos' }
    ),
    { name: 'TodoStore' }
  )
)
```

With signals, you'd need to wire up persistence, devtools, and immer manually.

#### 5. Explicit Update Boundary

Updates normally go through `set()` inside actions, which gives a clear place to trace and test changes. If you opt into
the `immer` middleware, mutative syntax is available inside the `set()` callback, but it is scoped to that middleware
and update:

```typescript
// Plain Zustand: return the next state
set((state) => ({ count: state.count + 1 }))

// With immer middleware: mutation syntax inside set()
immer((set) => ({
  todos: [],
  addTodo: (text) =>
    set((state) => {
      state.todos.push({ text, done: false })
    }),
}))
```

This can make state transitions easier to trace and test, but it does not eliminate proxy or mutation mechanisms when
Immer or similar tools are used.

---

### Limitations

#### 1. Manual Selector Optimization (Footgun)

Get selectors wrong and you cause infinite re-renders or over-subscription:

```typescript
import { create } from 'zustand'

const useStore = create(() => ({
  count: 0,
  text: 'hello',
  increment: () => {},
}))

// ❌ BAD: New object every render → infinite loop
const { count: badCount, text: badText } = useStore((state) => ({
  count: state.count,
  text: state.text,
}))

// ❌ BAD: Subscribes to entire store → re-renders on any change
const store = useStore()

// ❌ BAD: Destructures the whole store
const { count, increment } = useStore()
```

```typescript
// ✅ Fix: atomic selectors
const count = useStore((s) => s.count)
const text = useStore((s) => s.text)

// ✅ Fix: shallow comparison with useShallow
import { useShallow } from 'zustand/react/shallow'
const { count: shallowCount, text: shallowText } = useStore(
  useShallow((s) => ({ count: s.count, text: s.text }))
)
```

Signals remove this manual selector footgun: reads are auto-tracked. React integration still has its own trade-offs,
such as requiring `useSignals()` or the Babel transform for optimal updates.

#### 2. No Built-in Derived State

Zustand has no `computed()` equivalent. You must DIY:

```typescript
// Zustand: manual derived state (two approaches)

// Approach A: Compute in selector (⚠️ expensive if called many times)
const useFilteredTodos = () => {
  const todos = useStore((s) => s.todos)
  const filter = useStore((s) => s.filter)
  return useMemo(() => todos.filter((t) => matches(t, filter)), [todos, filter])
}

// Approach B: Store computed values manually (⚠️ must keep in sync)
const useStore = create((set) => ({
  todos: [],
  filter: 'all',
  filteredTodos: [],
  setFilter: (filter) =>
    set((state) => ({
      filter,
      filteredTodos: state.todos.filter((t) => matches(t, filter)),
    })),
  addTodo: (text) =>
    set((state) => ({
      todos: [...state.todos, { id: Date.now(), text, done: false }],
      filteredTodos: [...state.todos, { id: Date.now(), text, done: false }]
        .filter((t) => matches(t, state.filter)),
    })),
}))

// Signals / Jotai: computed is built-in
const count = signal(0)
const doubled = computed(() => count.value * 2) // auto-derived, auto-cached
```

With Zustand's `subscribeWithSelector` middleware you can build your own reactivity, but it's not ergonomic.

#### 3. Multiple Stores Can Create Coordination Pain

Zustand encourages small stores, but cross-store logic requires manual wiring:

```typescript
import { subscribeWithSelector } from 'zustand/middleware'

// Two stores that need to coordinate
const useCartStore = create(
  subscribeWithSelector(() => ({ items: [], total: 0 }))
)
const useAuthStore = create(
  subscribeWithSelector(() => ({ user: null }))
)

// Action that depends on both stores
const checkout = () => {
  const user = useAuthStore.getState().user
  if (!user) throw new Error('Not logged in')

  const items = useCartStore.getState().items
  // ... submit order
}

// subscribeWithSelector allows selecting the slice to watch:
useCartStore.subscribe(
  (s) => s.items,
  (items) => console.log('cart changed', items)
)
useAuthStore.subscribe(
  (s) => s.user,
  (user) => console.log('user changed', user)
)
```

With signals, you'd create a `computed(() => ...)` that reads from both — auto-tracking handles the cross-store
dependency for free.

#### 4. Selectors Break with Destructuring / Rest

```typescript
import { create } from 'zustand'
import { useShallow } from 'zustand/react/shallow'

const useStore = create(() => ({
  user: { name: 'Alice', email: 'alice@example.com', avatar: 'alice.png' },
}))

// ❌ Destructuring subscribes to the full object
const { name: fullName, ...fullRest } = useStore((s) => s.user)
// fullRest contains email and avatar — any user prop change re-renders

// ✅ Fix: be explicit
const name = useStore((s) => s.user.name)
const rest = useStore(
  useShallow((s) => {
    const { name, ...rest } = s.user
    return rest
  })
)
```

This is tedious and error-prone. Signals don't have this problem — each `.value` read is independently tracked.

#### 5. No Built-in Async / Suspense Support

Zustand is synchronous. Async flows are manual:

```typescript
// Zustand: async action
const useStore = create((set) => ({
  data: null,
  loading: false,
  error: null,
  fetchData: async () => {
    set({ loading: true })
    try {
      const data = await api.get('/data')
      set({ data, loading: false })
    } catch (error) {
      set({ error, loading: false })
    }
  },
}))

// TanStack Query: handles caching, dedup, refetch, suspense, etc.
function useData() {
  return useQuery({
    queryKey: ['data'],
    queryFn: () => api.get('/data'),
  })
}
```

Zustand's docs explicitly recommend **TanStack Query for server state** and Zustand for client state. Signals don't
solve this either — you'd still reach for TanStack Query or a similar tool.

#### 6. No Context-Like Scoping (Without Extra Work)

Zustand stores are global singletons. To get scoped instances (e.g., one store per form, per feature, per user session),
you must use React Context:

```typescript
// Scoped Zustand store with Context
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

With signals, you can scope them by declaring them in the right closure/module — no Context needed. But for React, you'd
still need some mechanism to tie signal lifecycle to component lifecycle.

---

## Summary Table

| Concern | Zustand | Signals | Winner |
| --- | --- | --- | --- |
| Bundle size | Small core; depends on imports | Signals core plus React integration | Measure per app |
| Re-render granularity | Component | Value/DOM | Signals |
| Learning curve | Low | Medium (Babel, auto-tracking) | Zustand |
| Outside React | Excellent | Good | Zustand |
| Middleware | Built-in | None | Zustand |
| DevTools | Redux DevTools | None | Zustand |
| Derived state | Manual | `computed()` built-in | Signals |
| Selector correctness | Manual (footgun) | Auto-tracked | Signals |
| Scoped/Context stores | Extra work | Natural | Signals |
| Async server state | Not its job | Not its job | Tie (use TanStack Query) |
| Ecosystem maturity | Battle-tested (5+ years) | Evolving | Zustand |
| TC39 proposal status | Adapter possible | Stage 1 experimental | Uncertain |

**Bottom line:** Choose Zustand for shared client state when you want a small API, explicit actions, middleware, and
use outside React; pair it with TanStack Query for server state. Choose Signals for fine-grained updates when your app
can adopt the library's React integration (`useSignals()` or the Babel transform) and the team is comfortable with
auto-tracking. Many apps can use either. The TC39 proposal is Stage 1 as of January 2027, so do not plan around native
signals yet.
