# Indian Stock Trading Platform (NSE/BSE Console Simulator)

An object-oriented console-based **Indian Stock Trading Simulator** built in Core Java. Designed around clean separation of domain entities, trading orchestration, `BigDecimal` financial precision, and durable CSV/text file persistence, it simulates an NSE/BSE market environment in **Indian Rupees (₹)** without external dependencies.

---

## Features

- **Simulated NSE/BSE Market (`Market` & `Stock`):** Pre-loaded with 5 major Indian equities priced in INR, supporting dynamic simulated price movements (`±3%` swings) with directional price change and percentage delta tracking.
- **Precision Trade Execution (`TradingEngine`):** Executes `BUY` and `SELL` market orders using `BigDecimal` arithmetic while strictly validating symbol existence, positive quantities, available cash balance, and owned share counts.
- **Mark-to-Market Portfolio Analytics (`Portfolio` & `Holding`):** Tracks weighted average cost per share, current market value, cost basis, unrealized P&L (₹), unrealized return (%), and total net worth (cash + holdings).
- **Complete Audit Trail (`Transaction` & `TransactionType`):** Records timestamped `BUY` and `SELL` transactions with auto-incrementing IDs and CSV serialization.
- **Durable File I/O Persistence (`PersistenceManager`):** Automatically saves after every executed trade and rehydrates the full user profile, holdings, and transaction history on startup using UTF-8 `BufferedReader` / `BufferedWriter`.
- **Resilient Console Input (`ConsoleInput` & `CurrencyFormatter`):** Guarded prompts prevent crashes on invalid tokens and format monetary amounts cleanly in INR (`₹`).

---

## Listed Market Instruments

New accounts start with a simulated cash balance of **₹5,00,000.00**.

| Symbol | Company | Initial Price (INR) |
| :--- | :--- | ---: |
| `RELIANCE` | Reliance Industries Ltd. | ₹1,425.80 |
| `TCS` | Tata Consultancy Services | ₹3,985.50 |
| `INFY` | Infosys Ltd. | ₹1,842.25 |
| `HDFCBANK` | HDFC Bank Ltd. | ₹1,688.40 |
| `ITC` | ITC Ltd. | ₹462.75 |

---

## Project Structure

```text
├── data/
│   ├── user_profile.txt        # Persisted username and cash balance
│   ├── portfolio.csv           # Persisted holdings (symbol, quantity, averageCost)
│   └── transactions.csv        # Persisted BUY/SELL transaction log
└── src/main/java/com/stocktrading/platform/
    ├── Main.java               # Interactive 8-option console UI & lifecycle controller
    ├── Market.java             # Simulated NSE/BSE exchange & tabular market formatter
    ├── Stock.java              # Equity model with BigDecimal price fluctuation logic
    ├── TradingEngine.java      # Trade validation and BUY/SELL order execution service
    ├── User.java               # Account balance, portfolio ownership & trade history
    ├── Portfolio.java          # Aggregate holdings, cost basis & unrealized P&L
    ├── Holding.java            # Single position with weighted average cost tracking
    ├── Transaction.java        # Immutable trade record with CSV serialize/parse helpers
    ├── TransactionType.java    # BUY / SELL enum
    ├── PersistenceManager.java # BufferedReader/BufferedWriter state persistence
    ├── ConsoleInput.java       # Validated menu, string, and numeric console readers
    └── CurrencyFormatter.java  # INR currency formatting utilities
```

---

## Getting Started

### Prerequisites

- **Java Development Kit (JDK) 17 or higher** (uses Java 14+ switch expressions and `java.nio.file`)

### Compile & Run

```bash
# 1. Clone the repository
git clone https://github.com/jayanthlanka22-art/Stock_Trading_Platform.git
cd Stock_Trading_Platform

# 2. Compile all Java sources
javac -d out src/main/java/com/stocktrading/platform/*.java

# 3. Launch the simulator
java -cp out com.stocktrading.platform.Main
```

**On Windows (PowerShell):**

```powershell
javac -d out src\main\java\com\stocktrading\platform\*.java
java -cp out com.stocktrading.platform.Main
```

---

## Main Menu Operations

1. **View Market Data** — Tabular view of symbols, company names, INR prices, and latest changes.
2. **Buy Shares** — Purchase shares at current market prices with automatic cash debit and disk save.
3. **Sell Shares** — Sell owned shares with share-count validation, cash credit, and auto-save.
4. **View Portfolio & Performance** — Position-by-position average cost, market value, unrealized P&L, and return %.
5. **View Transaction History** — Chronological log of all executed `BUY` and `SELL` orders.
6. **Refresh Market Prices** — Triggers a new round of simulated NSE/BSE price fluctuations.
7. **Save & Exit** — Persists all account state to `data/` and exits cleanly.
8. **Exit Without Saving** — Exits immediately without overwriting saved files.

---

*Built by [Jayanth Lanka](https://github.com/jayanthlanka22-art) as part of the CodeAlpha Java Programming Internship.*
