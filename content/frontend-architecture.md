# Frontend Architecture

Working notes on React state, component boundaries, and frontend system design.

## React State and Hooks

### `useState`

- Owns state inside a component.
- Exposes a setter so external events can update the state.
- Can drive derived values and reactive chains; keep derived values computed where possible.

### `useReducer`

- Good when several related actions update the same state.
- Pairs well with discriminated unions for actions and state transitions.

### `useEffect`

- Synchronizes a component with external systems: network, subscriptions, browser APIs.
- Not a general data-flow tool; derived values usually belong in render.
- Often replaced by event handlers, query libraries, or store subscriptions.

### `useLayoutEffect`

- Runs after DOM mutation but before the browser paints.
- Use for measurements or layout adjustments needed to avoid visual glitches.

### `useRef`

- Stores a mutable value without triggering re-renders.
- Can reference a DOM element or hold an imperative handle.
- Mutate `.current`; assignment replaces the stored value.

## Component Composition

### Sharing state

- Local state update -> owner component and its descendants re-render.
- Share state upward with lifted state, or expose an imperative handle with `useRef` and `useImperativeHandle`.
- Share state downward with props for one or a few layers.
- Deep prop drilling is a signal to consider composition, Context, or a store.
- Server state and client state are different problems:
  - TanStack Query for remote server cache.
  - Zustand for shared client state.
  - React Hooks for component-local state.
- Zustand selectors avoid subscribing a component to the whole store.
- Context is useful for low-frequency values (theme, locale, session) and scoped providers.
- Context can be nested and overridden; global stores are shared singletons.

### `children`

```tsx
import type { ReactNode } from 'react'

function Parent({ children }: { children: ReactNode }) {
  return <section>{children}</section>
}

// Usage
<Parent>
  <Child />
</Parent>
```

### Context example

```tsx
import {
  createContext,
  useContext,
  useMemo,
  useState,
  type Dispatch,
  type ReactNode,
  type SetStateAction,
} from 'react'

type CountContextValue = {
  count: number
  setCount: Dispatch<SetStateAction<number>>
}

const CountContext = createContext<CountContextValue | null>(null)

function CountProvider({ children }: { children: ReactNode }) {
  const [count, setCount] = useState(0)
  const value = useMemo(() => ({ count, setCount }), [count])

  return (
    <CountContext.Provider value={value}>
      {children}
    </CountContext.Provider>
  )
}

function ChildComponent() {
  const context = useContext(CountContext)
  if (!context) {
    throw new Error('ChildComponent must be used within CountProvider')
  }

  return <span>{context.count}</span>
}
```

Context is a dependency-injection mechanism, not automatically a state manager. A global service or logger can live in
a module; a Context value is useful when a component tree needs a scoped or replaceable implementation.

### Controlled vs uncontrolled inputs

- Controlled inputs: React state is the source of truth; useful for validation and cross-field behavior.
- Uncontrolled inputs: the DOM owns the value; read it with a ref or form submission.
- For bulk submission and validation, choose one model deliberately instead of mixing both.

## Frontend Engineering Challenges

- Uncontrolled runtime environment: browsers, devices, network conditions, and extensions vary.
- Non-engineering requirements matter: visual design, UX, copy, accessibility, and stakeholder taste.
- Fast-moving ecosystem: CRA -> Vite, React/Vue/Angular, hooks/Redux/Zustand, changing testing tools.
- Frontend code is event-driven and integrated with server interfaces, so end-to-end verification is hard.
- Automated tests often cover less of the UI than backend tests and are slower than unit tests.
- Much frontend advice is shallow or tool-specific; good architecture discussion is harder to find.
- AI-assisted development shifts effort toward workflow definition, requirements, and review:
  - define the system flow first;
  - expand technical and non-technical requirements before coding;
  - review generated work at both workflow and implementation levels.

## Technology Stack

- UI framework: React
- State and data:
  - React Hooks for local state
  - Zustand for shared client state
  - TanStack Query for server state
- Localization: i18next
- UI libraries: Ant Design, AG Grid
- Testing: Jest, Testing Library
- Bundler and dev server: Vite
- Styling: CSS-in-JS (JSS), Sass, CSS Modules, modern CSS
- Static analysis: TypeScript, ESLint, Prettier
- Automation: Husky

## Architecture Concerns

- Constraints: make the right way easier than adding ad hoc patterns.
- State boundaries: decide what is component state, shared client state, or remote server cache.
- Domain boundaries: group by feature/domain; separate business rules from UI rendering.
- Props and hooks: define what belongs in a component and what belongs in a custom hook.
- Testing strategy: business-logic tests, component tests, and end-to-end flows.
- Maintainability: keep feature code local; avoid unnecessary global abstractions.
- UI component boundaries: keep components readable and focused on rendering and interaction.

## Working Rules

- Keep components reasonably small and easy to scan; split rendering helpers or hooks when a component becomes hard
  to follow.
- Prefer explicit data flow over hidden global coupling.
- Keep server state in a query cache; do not mirror it into a global store without a clear reason.
- Use store selectors narrowly to avoid over-subscription.
- Prefer composition over deep prop drilling.
- Use controlled inputs when validation or cross-field logic depends on the value.
- Model interdependent state transitions explicitly with a reducer or store actions.

## LLM-Assisted Engineering

- Use a blueprint-first structure: define types/contracts and a high-level component flow before implementation details.
- Keep sub-rendering helpers and custom hooks after the main component when practical to preserve top-down readability.
- Ask for the component contract and failure modes before asking for the full implementation.
- Review generated UI against the state model, accessibility, loading, empty, and error states.

## References

<https://github.com/enaqx/awesome-react>

<https://frontendatscale.com/courses/frontend-architecture/foundations/introduction/>

<https://github.com/alan2207/bulletproof-react?tab=readme-ov-file>

<https://stackoverflow.com/questions/61280400/defining-a-sub-render-function-in-render-vs-a-react-component>
