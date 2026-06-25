# Java Stock Trading Platform

Hey! This is a console-based stock trading simulator I built purely in Java. 

I wanted to build a solid backend project that focuses heavily on core Object-Oriented Programming (OOP) and data persistence, without getting distracted by frontend UI frameworks. It simulates a basic market, lets you execute trades, and actually saves your portfolio data locally so you don't lose your progress when you close the terminal.

## What It Does

* **Live Market Simulation:** Displays a list of mock stocks (like AAPL, TSLA, GOOGL) with dynamically fluctuating prices.
* **Buy/Sell Engine:** You can execute trades using a simulated cash balance. I added strict validation logic here so you can't spend money you don't have or sell shares you don't actually own.
* **Real-Time Portfolio Tracking:** Calculates your total portfolio value and shows your Profit/Loss (P&L) by comparing your original purchase prices against the current market rates.
* **File I/O Persistence:** This is the feature I focused on the most. Instead of wiping the data when the console closes, the app uses Java's native file handling (`BufferedReader`/`BufferedWriter`) to serialize your portfolio to a local `.csv` file. When you restart the app, it loads everything right back up.
* **Crash-Proof Inputs:** Wrote custom `try-catch` blocks for the scanner menu. If a user accidentally types a letter instead of a number, the app catches it instead of throwing an ugly exception and crashing.

## How I Built It (Architecture)

I structured the project to mimic a real backend system by cleanly separating the domain models from the business logic:

* **Models:** Created distinct classes for `Stock`, `User`, `Portfolio`, and `Transaction`.
* **Encapsulation & OOP:** Kept user balances and share counts strictly private. They can only be modified through secure transaction methods to maintain data integrity.
* **Storage:** Decoupled the file saving logic into its own `StorageService` so the main application loop doesn't get cluttered with file reading/writing code.

