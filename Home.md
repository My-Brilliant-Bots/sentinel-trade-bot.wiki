# Unveiling the Sentinel Trade Bot: An Autonomous Financial Analysis System

## Introduction

In the rapidly evolving world of financial markets, having an edge can make all the difference. The `sentinel-trade-bot` is an automated financial analysis system designed to give you that edge. Built with **Microsoft AutoGen**, this project leverages the power of multi-agent collaboration to autonomously scan for high-probability mean-reversion setups using **Alpha Vantage** data. The bot provides instant alerts via email and SMS, ensuring you're always informed about potential trading opportunities.

## The Core Idea: RSI(2) Mean Reversion Strategy

The heart of the `sentinel-trade-bot` lies in its robust "RSI(2) Mean Reversion" trading strategy. This strategy is designed to identify short-term oversold conditions within a broader uptrend, signaling potential bounces. The bot meticulously scans for stocks that meet the following criteria:

*   **Trend Filter: Price above 200-day Simple Moving Average (SMA)**
    This fundamental filter ensures that we only consider assets that are in a long-term uptrend. Trading with the trend significantly increases the probability of successful mean-reversion trades, as the underlying momentum supports a bounce.
*   **Momentum Trigger: 2-period Relative Strength Index (RSI) below 10**
    The 2-period RSI is a highly sensitive momentum indicator. When it drops below 10, it indicates that a stock is significantly oversold in the very short term. This extreme oversold condition is the trigger for our mean-reversion setup, suggesting that the stock is likely to bounce back.

Once a stock meets these criteria, the system generates a detailed HTML report and sends immediate alerts, empowering you to act swiftly on these opportunities.

## Architecture: How the Agents Collaborate

The `sentinel-trade-bot`'s intelligence stems from its sophisticated multi-agent architecture, powered by AutoGen. This system employs several specialized agents that work together seamlessly to achieve its financial analysis and alerting goals.

### AutoGen and Multi-Agent System

1.  **StockAnalyst (AssistantAgent):** This LLM-powered agent is the brain of the operation. It orchestrates the entire analysis workflow. Its responsibilities include:
    *   Initiating web searches for trending S&P 500 stocks.
    *   Fetching comprehensive stock and options data.
    *   Applying the mean-reversion strategy to identify buy candidates.
    *   Generating detailed HTML reports for identified opportunities.
    *   Leveraging notification tools to send alerts.

2.  **WebSurfer (MultimodalWebSurfer):** This specialized agent is employed by the `StockAnalyst` to browse financial websites, such as TradingView, to identify and gather information on trending stocks. It acts as the bot's eyes on the web, collecting crucial market sentiment data.

The communication and collaboration between these agents are facilitated by a `RoundRobinGroupChat`, ensuring that tasks are efficiently distributed and processed.

### Key Tools and Their Functions

Beyond the core AutoGen agents, the system relies on two critical local Python tools:

1.  **`alphaVantageTool.py`**: This script is responsible for all data acquisition related to stock and options.
    *   It fetches real-time stock prices, 200-day Simple Moving Average (SMA), and 2-period Relative Strength Index (RSI) directly from **Alpha Vantage**.
    *   It also retrieves comprehensive options data from `yfinance`, including expiration dates, strike prices, option prices, and Greek values.
    *   Crucially, it incorporates intelligent retry mechanisms and strict API rate-limit protection to ensure smooth and uninterrupted data flow, preventing common issues with external APIs.

2.  **`notificattionTool.py`**: This script handles the multi-channel alerting system, ensuring that you receive timely notifications.
    *   It sends detailed HTML reports via **email** using **Resend (SMTP)**, providing a comprehensive overview of the identified trading opportunities.
    *   For immediate and concise updates, it sends **SMS alerts** via **Pushover**, keeping you informed even when you're on the go.

## Code Walkthrough (High-Level)

Let's take a quick look at how these components are structured in the codebase.

*   **`main.py`**: This is the entry point of the application. It's a concise script that primarily loads environment variables from a `.env` file and then initiates the `run_analysis` function from `stockAnalysiAgents.py` using `asyncio`.

    ```python
    import asyncio
    import os
    from dotenv import load_dotenv

    # New 0.4 Imports
    from autogen_agentchat.agents import AssistantAgent
    from autogen_agentchat.ui import Console
    from autogen_ext.models.openai import OpenAIChatCompletionClient
    from autogen_core.tools import FunctionTool

    # Import your local tools
    from notificattionTool import send_email, send_sms_text
    from alphaVantageTool import get_stock_data, get_sp500_symbols
    from stockAnalysiAgents import run_analysis

    if __name__ == "__main__":
        load_dotenv()
        asyncio.run(run_analysis())
    ```

*   **`stockAnalysiAgents.py`**: This file is where the AutoGen agents are defined and configured. It sets up the `StockAnalyst` and `WebSurfer` agents, along with their system messages and the tools they can utilize (like `get_stock_data_wrapper`, `get_options_data_wrapper`, `send_email`, and `send_sms_text`). The `run_analysis` function orchestrates the `RoundRobinGroupChat` to execute the trading strategy.

    ```python
    # ... imports ...
    from notificattionTool import send_email, send_sms_text
    from alphaVantageTool import get_stock_data, get_sp500_symbols , get_options_data

    USE_MOCK_DATA = False

    def get_stock_data_wrapper(symbol: str):
      return get_stock_data(symbol, use_mock_data=USE_MOCK_DATA)

    # ... other wrappers ...

    async def run_analysis():
      model_client = OpenAIChatCompletionClient(
      model="gpt-4.1",
      model_info=ModelInfo(vision=True, function_calling=True, json_output=True, family="unknown", structured_output=True),)

      stock_analyst_system_message="""
      # ... system message content ...
      """

      agent:AssistantAgent = AssistantAgent(
          name="StockAnalyst",
          model_client=model_client,
          system_message=stock_analyst_system_message,
          tools=[get_stock_data_wrapper,
          get_options_data_wrapper,
          send_email,
          send_sms_text
          ],
          reflect_on_tool_use=True)

      web_surfer_agent = MultimodalWebSurfer(
        name="WebSurfer",
        model_client=model_client,
        start_page="https://www.tradingview.com"
      )

      team = RoundRobinGroupChat(
        [agent, web_surfer_agent],
        max_turns=30)

      result = await team.run(task="Execute all the steps and send an email with the result")
      # ... message printing ...
    ```

*   **`alphaVantageTool.py`**: This file contains the functions responsible for interacting with the Alpha Vantage and yfinance APIs to retrieve financial data. It defines `get_stock_data` for price, SMA, and RSI, `get_sp500_symbols` for a list of S&P 500 tickers, and `get_options_data` for detailed options information.

    ```python
    import os
    import requests
    import time
    import yfinance as yf
    import yoptions as yo
    from datetime import datetime, timedelta

    # ... API key and global quote key definitions ...

    def get_stock_data(symbol: str, use_mock_data: bool = False):
        # ... logic for fetching current price, SMA, RSI ...

    def get_sp500_symbols(use_mock_data: bool = False):
        # ... logic for returning S&P 500 symbols ...

    def get_options_data(symbol: str, use_mock_data: bool = False):
        # ... logic for fetching options data and Greeks ...
    ```

*   **`notificattionTool.py`**: This script provides the functionality for sending out alerts. It includes `send_email` for sending HTML reports via Resend and `send_sms_text` for sending short messages via Pushover.

    ```python
    import smtplib
    from email.message import EmailMessage
    import os
    import requests

    def send_email(subject:str, report:str):
        # ... logic for sending email via Resend SMTP ...

    def send_sms_text(text_message:str):
        # ... logic for sending SMS via Pushover API ...
    ```

## Getting Started (Installation & Quick Start)

To get the `sentinel-trade-bot` up and running, follow these steps:

### Installation

This project uses **uv** for dependency management, a fast and efficient tool. If you don't have `uv` installed, you can get it via `curl`:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/My-Brilliant-Bots/sentinel-trade-bot.git
    cd sentinel-trade-bot
    ```

2.  **Install dependencies:**
    `uv` will automatically create a virtual environment if one isn't active.

    ```bash
    uv pip install -r requirements.txt
    ```

3.  **Set up Environment Variables:**
    Create a `.env` file in the project root directory with the following variables. Replace the placeholder values with your actual API keys and email addresses.

    ```
    OPENAI_API_KEY="YOUR_OPENAI_API_KEY"
    ALPHA_VANTAGE_API_KEY="YOUR_ALPHA_VANTAGE_API_KEY"
    RESEND_SERVER="smtp.resend.com"
    RESEND_USER="resend"
    RESEND_API_KEY="YOUR_RESEND_API_KEY"
    FROM_EMAIL="your_verified_resend_email@example.com"
    TO_EMAIL="recipient_email@example.com"
    PUSHOVER_USER="YOUR_PUSHOVER_USER_KEY"
    PUSHOVER_TOKEN="YOUR_PUSHOVER_API_TOKEN"
    PUSHOVER_URL="https://api.pushover.net/1/messages.json"
    ```

### Quick Start

Once your environment variables are set up and dependencies are installed, you can run the Sentinel Trade Bot by executing the `main.py` script:

```bash
python src/main.py
```

The bot will then perform its analysis, identify any buy candidates based on the RSI(2) Mean Reversion strategy, and if successful, you will receive a detailed report via email and a concise notification via SMS.

## Conclusion

The `sentinel-trade-bot` showcases the power of autonomous agents in automating complex financial workflows. By combining a proven trading strategy with robust data acquisition and multi-channel alerting, it provides a powerful tool for staying ahead in the market. The modular architecture, built on AutoGen, also allows for easy expansion and customization, opening doors for further enhancements and integration of more sophisticated strategies.
