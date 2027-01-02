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
| **Bundle** | Approx. 1 KB | Approx. 3 KB (signals-core + React adapter) |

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
  building a new project that can use the Babel transform
- **Both** — not uncommon. A signal-based derived value can read from a Zustand store via `subscribe`, and Zustand
  actions can write to signals.

---

## Zustand: Pros and Cons (with Examples)

### ✅ Pros

#### 1. Tiny Bundle, Zero Config

```text
// package.json size comparison (gzipped)
zustand:      ~1 KB
@reduxjs/toolkit: ~11 KB
recoil:       ~19 KB
@preact/signals-react: ~3 KB
```

Just `npm install zustand` — no providers, no Babel plugins, no `index.tsx` changes.

#### 2. Works Outside React

This is the single biggest differentiator vs hooks-based solutions:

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

You decide exactly what a component subscribes to — no magic:

```typescript
const useStore = create(() => ({
  user: { name: 'Alice', avatar: 'alice.png' },
  notifications: [],
  theme: 'dark',
}))

// ✅ Only re-renders when user.name changes
const name = useStore((s) => s.user.name)

// ✅ Only re-renders when notifications change
const unread = useStore((s) => s.notifications.filter((n) => !n.read).length)

// ✅ Never re-renders (stable reference)
const updateUser = useStore((s) => s.updateUser)

// ✅ Shallow compare multiple values
import { useShallow } from 'zustand/react/shallow'
const { name, theme } = useStore(
  useShallow((s) => ({ name: s.user.name, theme: s.theme }))
)
```

Compare to signals where `.value` reads are auto-tracked — convenient but can be surprising when you read a signal
inside a callback or an `effect()` and unintentionally subscribe to it.

#### 4. Middleware Ecosystem

Built-in middleware that works out of the box:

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

#### 5. Predictable, Explicit Updates

State only changes when you call `set()` — no proxy magic, no hidden mutations:

```typescript
// Zustand: you see exactly where state changes
set((state) => ({ count: state.count + 1 }))

// Valtio: mutation-based (proxied)
state.count++ // fine, but harder to trace who mutated what

// Signals: .value assignment
count.value++ // also mutation-based at the signal level
```

This makes Zustand easier to debug, test, and reason about in large codebases.

---

### ❌ Cons

#### 1. Manual Selector Optimization (Footgun)

Get selectors wrong and you cause infinite re-renders or over-subscription:

```typescript
// ❌ BAD: New object every render → infinite loop
const { count, text } = useStore((state) => ({
  count: state.count,
  text: state.text,
}))

// ❌ BAD: Pulling entire store → re-renders on ANY change
const store = useStore()

// ❌ BAD: Destructuring the hook result
const { count, increment } = useStore()

// ✅ Fix: atomic selectors
const count = useStore((s) => s.count)
const text = useStore((s) => s.text)

// ✅ Fix: shallow comparison with useShallow
import { useShallow } from 'zustand/react/shallow'
const { count, text } = useStore(
  useShallow((s) => ({ count: s.count, text: s.text }))
)
```

Signals avoid this entirely — auto-tracking guarantees you only re-run what reads the signal.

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
// ❌ Destructuring subscribes to the full object
const { name, ...rest } = useStore((s) => s.user)
// rest contains everything in user — any user prop change re-renders

// ✅ Fix: be explicit
import { useShallow } from 'zustand/react/shallow'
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
| Bundle size | ~1 KB | ~3 KB | Zustand |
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

**Bottom line:** Zustand is the pragmatic choice today for most React apps — zero-config, tiny, works everywhere, and
pairs well with TanStack Query. Signals offer fine-grained reactivity but may require Babel transforms or
`useSignals()` and are still evolving in the React ecosystem. The TC39 proposal is Stage 1 as of January 2027, so do not
plan around native signals yet.
