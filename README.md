# Crypto-Arbitrage-Gap-Scanner


🚀 **Automated arbitrage detection for Wallex.ir** – Find profitable price gaps between ask prices and index/fair values, even when global internet is restricted.

## Why This Exists

In Iran, the economy and foreign exchange markets are extremely volatile. The price of the US dollar and other assets can change dramatically within minutes. Additionally, due to current sanctions and internet restrictions, **global internet access is limited** – many international crypto exchanges and price feeds are inaccessible. Only local Iranian platforms like [Wallex.ir](https://wallex.ir) remain reliably reachable.

This scanner was built to help traders **spot arbitrage opportunities** directly on Wallex.ir by comparing:
- The **lowest ask price** (what you can buy at right now)
- The **index / fair price** (theoretical market reference price)

When the index price is **higher than the ask price**, a positive gap appears – meaning you could potentially buy at a discount relative to the fair value. The larger the gap, the more attractive the arbitrage (after accounting for fees).

## Features

✅ **Full‑market scan** – Checks every trading pair on Wallex.ir  
✅ **Smart symbol matching** – Automatically finds the correct index price, even for non‑USDT pairs (BTC, ETH, IRT, TMN conversions)  
✅ **Real‑time gap calculation** – Shows percentage difference, profit per unit, and potential profit  
✅ **Telegram alerts** – Instant push notifications when gap exceeds a user‑defined threshold  
✅ **Sound alerts** – Audible warnings on Windows for critical gaps  
✅ **Configurable thresholds** – Set minimum gap, scan interval, alert cooldown, and more  
✅ **Multi‑threaded scanning** – Fast parallel requests (12+ workers)  
✅ **Persistent caching** – Reduces API load and speeds up consecutive scans  
✅ **Debug mode** – Test symbol matching, Telegram connection, and sound alerts  

## How It Works

1. Fetches **all market symbols** from Wallex API (`/v1/markets`).  
2. Fetches **all index/fair prices** from `/v1/all-fairPrice` and `/v1/fairPrice`.  
3. For each symbol:
   - Extracts the **lowest ask price** from order book depth.
   - Matches the symbol to an index price using flexible logic (exact match, USDT/BTC/ETH conversion, etc.).
   - Computes `Gap% = (Index - Ask) / Ask * 100`.
4. If `Gap% ≥ MIN_GAP_PERCENT`, the opportunity is recorded.  
5. If `Gap% ≥ ALERT_GAP_THRESHOLD`, a Telegram message and/or sound alert is triggered.  
6. Results are displayed in a clean Jupyter table and can be saved to CSV for later analysis.

## Installation & Setup

### Prerequisites
- Python 3.8+
- Jupyter Notebook (or JupyterLab)
- Windows (for sound alerts; can be disabled on other OS)
- Telegram bot token and chat ID (if Telegram alerts are desired)

### Install Required Packages

```bash
pip install requests pandas ipython
