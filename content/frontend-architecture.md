# 前端架構

React 狀態、元件邊界與前端系統設計的工作筆記。

## React 狀態與 Hooks

### `useState`

- 管理元件內部狀態。
- 暴露 setter，讓外部事件更新狀態。
- 可驅動衍生值與響應式鏈；衍生值盡量即時計算。

### `useReducer`

- 適合多個相關動作更新同一狀態。
- 配合 discriminated union 描述動作與狀態轉移。

### `useEffect`

- 同步元件與外部系統：網絡、訂閱、瀏覽器 API。
- 不是通用數據流工具；衍生值通常應在 render 計算。
- 常被事件處理器、query 庫或 store 訂閱取代。

### `useLayoutEffect`

- 在 DOM 變更後、瀏覽器繪製前執行。
- 用於量測或版面調整，避免視覺閃爍。

### `useRef`

- 儲存可變值而不觸發重新渲染。
- 可引用 DOM 元素或保存 imperative handle。
- 直接修改 `.current`；賦值會取代所存值。

## 元件組合

### 狀態共享

- 本地狀態更新 → 擁有該狀態的元件及其子孫重新渲染。
- 向上共享：提升狀態 (lifted state)，或以 `useRef` + `useImperativeHandle` 暴露 imperative handle。
- 向下共享：一至數層用 props 傳遞。
- 深層 prop drilling 是訊號：考慮 composition、Context 或 store。
- 伺服器狀態與客戶端狀態是不同問題：
  - TanStack Query：遠端伺服器快取。
  - Zustand：共享客戶端狀態。
  - React Hooks：元件本地狀態。
- Zustand selector 避免元件訂閱整個 store。
- Context 適合低頻值（主題、語系、session）與局部 provider。
- Context 可嵌套與覆寫；global store 是共享 singleton。

### `children`

```tsx
import type { ReactNode } from "react";

function Parent({ children }: { children: ReactNode }) {
  return <section>{children}</section>;
}

// Usage
<Parent>
  <Child />
</Parent>;
```

### Context 範例

```tsx
import {
  createContext,
  useContext,
  useMemo,
  useState,
  type Dispatch,
  type ReactNode,
  type SetStateAction,
} from "react";

type CountContextValue = {
  count: number;
  setCount: Dispatch<SetStateAction<number>>;
};

const CountContext = createContext<CountContextValue | null>(null);

function CountProvider({ children }: { children: ReactNode }) {
  const [count, setCount] = useState(0);
  const value = useMemo(() => ({ count, setCount }), [count]);

  return (
    <CountContext.Provider value={value}>{children}</CountContext.Provider>
  );
}

function ChildComponent() {
  const context = useContext(CountContext);
  if (!context) {
    throw new Error("ChildComponent must be used within CountProvider");
  }

  return <span>{context.count}</span>;
}
```

Context 是依賴注入機制，不自動等於狀態管理器。全域服務或 logger 可放在 module；Context 適合元件樹需要局部或可替換實作的場景。

### 受控 vs 非受控輸入

- 受控：React state 為唯一真實來源；適合驗證與跨欄位行為。
- 非受控：DOM 持有值；透過 ref 或表單提交讀取。
- 大量提交與驗證時，明確選定一種模型，不要混用。

## 前端工程挑戰

- 執行環境不可控：瀏覽器、裝置、網絡條件、擴充功能各異。
- 非工程需求同樣重要：視覺設計、UX、文案、無障礙、利害關係人品味。
- 生態快速演變：CRA → Vite、React/Vue/Angular、hooks/Redux/Zustand、測試工具更替。
- 前端由事件驅動並整合伺服器介面，端到端驗證困難。
- 自動化測試覆蓋通常少於後端，且比單元測試慢。
- 大量前端建議流於表面或綁定工具；優質架構討論難找。
- AI 輔助開發將重心轉向流程定義、需求與審查：
  - 先定義系統流程；
  - 寫碼前擴充技術與非技術需求；
  - 同時審查流程與實作層面。

## 架構關注點

- 約束：令正確做法比臨時模式更容易。
- 狀態邊界：決定元件狀態、共享客戶端狀態、遠端伺服器快取。
- 領域邊界：按功能 / 領域分組；業務規則與 UI 渲染分離。
- Props 與 hooks：界定什麼屬於元件、什麼屬於 custom hook。
- 測試策略：業務邏輯測試、元件測試、端到端流程。
- 可維護性：功能代碼保持局部；避免不必要全域抽象。
- UI 元件邊界：元件保持可讀，專注渲染與互動。

## 工作規則

- 元件保持合理細小、易於掃讀；難以理解時拆分渲染輔助或 hooks。
- 偏好明確數據流，避免隱性全域耦合。
- 伺服器狀態留在 query cache；無明確理由不要鏡像到 global store。
- 狹窄使用 store selector，避免過度訂閱。
- 優先 composition，避免深層 prop drilling。
- 驗證或跨欄位邏輯依賴值時，使用受控輸入。
- 以 reducer 或 store actions 明確建模相互依賴的狀態轉移。

## LLM 輔助工程

- 藍圖優先：先定義型別 / 契約與高階元件流程，再談實作細節。
- 實務上把 sub-rendering helper 與 custom hook 放在主元件之後，維持由上而下可讀性。
- 先要求元件契約與失敗模式，再要求完整實作。
- 對照狀態模型、無障礙、載入、空狀態與錯誤狀態審查生成的 UI。

## 參考

<https://github.com/enaqx/awesome-react>

<https://frontendatscale.com/courses/frontend-architecture/foundations/introduction/>

<https://github.com/alan2207/bulletproof-react?tab=readme-ov-file>

<https://stackoverflow.com/questions/61280400/defining-a-sub-render-function-in-render-vs-a-react-component>
