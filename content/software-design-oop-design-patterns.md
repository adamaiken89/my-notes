# 軟件設計與 OOP

## 背景

軟件設計 → OOP → 最佳實踐與設計模式。

## 軟件設計的目的

良好設計讓系統改動量與需求大小成正比：新需求只需小幅改動；盡量擴展現有代碼，而非修改原有代碼。

## OOP 的定義（從人的角度理解）

OOP 概念有爭議。兩種主流觀點只是側重點不同，並不矛盾。

### 以四大支柱理解

重點：物件**包含**什麼（數據 + 方法），關注結構與重用。

- **封裝 (Encapsulation)** — 將數據與操作數據的方法綁在一起，禁止外部直接存取狀態。
- **抽象 (Abstraction)** — 隱藏實作細節，只暴露必要介面（講 what，不講 how）。
- **繼承 (Inheritance)** — 重用既有功能，同時不改動原有業務規則。
- **多型 (Polymorphism)** — 同一介面、不同行為；子類可替換父類而不影響呼叫者（支撐 Level 2 契約重用）。

### 以互動理解

OOP 核心（Alan Kay）：物件之間的**訊息傳遞**。

- 物件如何溝通，比物件包含什麼更重要。
- 物件 A 向物件 B 發送訊息（名稱 + 參數），由 B 決定如何回應。
- 呼叫者只知訊息格式，不知 B 的內部狀態與實作。
- 每個物件自行維護私有狀態，外部無法直接存取。
- 訊息接收者在執行期決定，行為取決於實際接收者。

同一訊息、不同接收者 → 不同行為，此即多型的本質。

### 我的理解

1. 容器（`class`）包含私有 `states`（屬性）與 `behaviours`（方法），方法負責讀取或操作這些狀態。
2. `object` 使用 class 的業務規則前，必須先定義 class 所指定的必要狀態。
3. 重用層級（由具體到抽象）：

   - **Level 0（無重用）：** 複製貼上。重複風險最高，沒有槓桿。

   - **Level 1 — 實作重用（綁定業務邏輯）：**
     重用單位是具體 class，代碼與行為一併重用。
     - 直接使用：原樣實例化既有 class
     - 組合：以成員方式委派給既有 class
     - 繼承：擴充 class，覆寫部分行為
       設計成本低、彈性低；業務邏輯已固化。
       相關模式：Adapter、Decorator、Composite。

   - **Level 2 — 契約重用（重用流程，不綁業務邏輯）：**
     重用單位是介面或抽象 class，重用結構與流程。
     - 定義契約：方法簽名、輸入輸出型別、方法數量
     - 各實作注入不同業務邏輯
     - 呼叫者依賴契約，而非具體實作
       設計成本較高、彈性高；執行期多型。
       支撐依賴反轉與開閉原則。
       相關模式：Strategy、Template Method、Observer、Command。

   | 面向     | Level 1            | Level 2               |
   | -------- | ------------------ | --------------------- |
   | 重用單位 | 具體 class         | 介面 / 抽象 class     |
   | 得到什麼 | 代碼 + 行為        | 僅結構 / 流程         |
   | 綁定時機 | 編譯期、具體       | 執行期、多型          |
   | 彈性     | 低（邏輯鎖死）     | 高（可自由替換實作）  |
   | 容忍改動 | 低 — 改動會擴散    | 高 — 呼叫者解耦       |
   | 設計成本 | 低 — 即時重用      | 較高 — 需前期設計契約 |
   | 減少     | 代碼量（寫得更少） | 耦合（改得更少）      |

4. 契約：若業務規則共用同一流程，靜態檢查可強制一致契約 — 輸入輸出的參數型別、方法數量與名稱。這種由編譯器保證的合規支撐 Level 2。

## SOLID 與比較

### SOLID 五大原則

- 單一職責原則 (Single Responsibility Principle)
- 開閉原則 (Open-Closed Principle)
- 里氏替換原則 (Liskov Substitution Principle)
- 介面隔離原則 (Interface Segregation Principle)
- 依賴反轉原則 (Dependency Inversion Principle)

### 兩個工作原則

- **控制複雜度**：減少不必要依賴，將基礎設施代碼與領域代碼分離。
- **重用業務規則**：透過更多重用，寫得更少。

### OOP vs FP：關鍵差異

| 面向     | OOP                                         | FP                             |
| -------- | ------------------------------------------- | ------------------------------ |
| 重用單位 | class / 介面（Level 1 & 2）                 | 純函數                         |
| 容忍改動 | 不平均 — 易變部分以介面隔離，穩定路徑被隱藏 | 平均 — 每次改動成本相近        |
| 流程可見 | 封裝在方法呼叫後，僅呼叫點明確              | 全程以數據管道明確表達         |
| 抽象成本 | 前期高（class / 契約設計），每次改動低      | 前期低，透過組合重複           |
| 命名慣例 | 方法按*用途 / 角色*命名（呼叫者需要什麼）   | 函數按*行為*命名（實際做什麼） |
| 適用時機 | 改動集中在特定區域                          | 改動平均分佈於整個系統         |

## 參考

- Software Design
  - (Article) [Design Stamina Hypothesis](https://martinfowler.com/bliki/DesignStaminaHypothesis.html)
- Object Oriented Programming
  - (Video) [Object Oriented Programming is not what I thought](https://www.youtube.com/watch?v=TbP2B1ijWr8)
  - (Video) [SOLID Object-Oriented Design](https://www.youtube.com/watch?v=v-2yFMzxqwU)
  - (Video) [Talk Session: Polly Want a Message](https://www.youtube.com/watch?v=YtROlyWWhV0)
  - (Book) [Clean Code](https://www.oreilly.com/library/view/clean-code-a/9780136083238)
  - (Book) [99 Bottles of OOP (Ruby Version)](https://sandimetz.com/99bottles), 2nd Edition
  - (Book) [Practical Object-Oriented Design, An Agile Primer Using Ruby, 2nd Edition](https://www.poodr.com)
  - (Book) [Simple Object-Oriented Design](https://www.goodreads.com/book/show/211990834) by Mauricio Aniche
    (Goodreads: 4.3/5)
  - Simple Object Design
  - Object Design Style Guide
- Design Patterns
  - (Book) [Head First Design Patterns, 2nd Edition](https://www.oreilly.com/library/view/head-first-design/9781492077992)
  - (Book) [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.oreilly.com/library/view/design-patterns-elements/0201633612)
  - (Website) [Refactoring Guru (Design Patterns)](https://refactoring.guru/design-patterns)

<https://www.baeldung.com/java-static-methods-use-cases>
