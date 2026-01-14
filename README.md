# Crypto Trader Behavior Insights

This project analyzes the relationship between **crypto trader performance** and **market sentiment** (the "Fear & Greed Index"). We want to see if traders make better or worse decisions when the market is feeling scared or greedy.

## What's Inside?

- **`analysis.ipynb`**: The main data science notebook. It contains all the charts, data cleaning, and findings.
- **`historical_data.csv`**: A list of thousands of actual crypto trades, including profit/loss (PnL) and trade sizes.
- **`fear_greed_index.csv`**: Daily data showing the market's mood, from "Extreme Fear" to "Extreme Greed".

## Key Findings (The "Big Picture")

After looking at over 200,000 trades, here is what we found:

1.  **Extreme Greed = Easier Profits**: Surprisingly, traders make the most money during "Extreme Greed" phases. It's often easier to profit by following a strong trend than by trying to "buy the dip" during a crash.
2.  **The Panic Trap**: Traders have the lowest win rates during "Extreme Fear". Trying to buy when everyone is panicking is very risky.
3.  **The Crowd is Contrarian**: When the market is scared, most traders try to "buy the dip" (Long). When the market is greedy, they start betting on a crash (Short).
4.  **"Smart Money" Exists**: A small group (top 5%) of traders manages to make massive profits even during the most fearful market conditions.

## How to Run This Project

### 1. Prerequisites
You need Python installed on your computer.

### 2. Setup
Open your terminal and run these commands to set up your environment and install the necessary tools:

```bash
# Create a virtual environment
python -m venv venv

# Activate it (Windows)
.\venv\Scripts\activate

# Install the required libraries
pip install pandas matplotlib seaborn jupyter
```

### 3. Open the Analysis
Once the setup is done, launch the notebook:
```bash
jupyter notebook analysis.ipynb
```

## Future Ideas
- Analyze sentiment by the hour to catch sudden market moves.
- Compare "Whales" (big accounts) vs. "Fish" (small accounts) to see who handles fear better.
