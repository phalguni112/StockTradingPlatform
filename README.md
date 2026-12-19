# StockTradingPlatform
Java Spring Boot Stock Trading Platform
# CodeAlpha Stock Trading Platform

Java 21 + Spring Boot + Thymeleaf + Spring Data JPA + MySQL stock trading **simulation**.

## Features
- Sample market watchlist
- Simulated BUY and SELL operations
- Virtual investor cash balance (₹100,000 initial demo balance)
- Portfolio holdings, market value and estimated unrealized profit/loss
- Transaction history
- Sample market price updates
- Validation for positive quantity, available cash and owned shares
- MySQL persistence

## Important
Educational simulation only. It does not connect to a real exchange, use live prices, execute real trades, or provide investment advice. A single demo investor is seeded automatically; authentication and multi-user support are not included.

## Requirements
JDK 21+, VS Code, Java and Spring extensions, Maven or Maven Daemon, MySQL Server 8.x.

## Run in VS Code
1. Create database: `CREATE DATABASE codealpha_stock_trading;`
2. Open this folder (containing `pom.xml`) in VS Code.
3. In PowerShell set your local DB password: `$env:DB_PASSWORD="YOUR_MYSQL_PASSWORD"`
4. Run `mvnd spring-boot:run` (or `mvn spring-boot:run`).
5. Open http://localhost:8081

The application creates `investors`, `stocks`, and `trade_transactions` tables and inserts one demo investor and six sample stocks on first run.

## Pages
- `/` Dashboard
- `/market` Market watch and sample price update
- `/trade` Buy / sell
- `/portfolio` Holdings and estimated P/L
- `/transactions` Transaction history

## Demo
Buy 2 TCS shares, check Portfolio, sell 1 share, then inspect Transactions. Try selling more shares than owned to test validation.

Suggested GitHub repository: `CodeAlpha_StockTradingPlatform`.
