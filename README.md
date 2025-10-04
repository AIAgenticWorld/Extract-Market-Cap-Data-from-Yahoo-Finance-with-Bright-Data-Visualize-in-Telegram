<img width="712" height="206" alt="image" src="https://github.com/user-attachments/assets/5f940088-09da-498a-a0d5-4c7dc4aa9e41" />

# 📈 Financial Data Automation Workflow with n8n

This project automates the retrieval, processing, and visualization of financial data using **n8n**, **Bright Data**, **Google Sheets**, and **Telegram**. It allows users to trigger a workflow via a simple form, fetch real-time financial data from Yahoo Finance, store it in Google Sheets, and receive visual summaries directly on Telegram.

---

## 🚀 How It Works

This workflow operates through a streamlined three-zone process:

### 1. Data Input & Trigger
- User submits a keyword (e.g., `"AI"`, `"Crypto"`, `"MSFT"`) through a form trigger.
- This input triggers the data collection process.

### 2. Data Scraping & Processing
- Bright Data API scrapes financial data from Yahoo Finance.
- Data includes: market cap, stock prices, PE ratio, 52-week range, sector, etc.

### 3. Visualization & Delivery
- Generates interactive market cap charts.
- Saves data to **Google Sheets**.
- Sends visual charts as **PNG** images via **Telegram**.

---

## ⚙️ Setup Steps

### ⏱️ Estimated Setup Time: 15-20 minutes

### ✅ Prerequisites

- Active **n8n** instance (self-hosted or cloud)
- **Bright Data** account with Yahoo Finance dataset access
- **Google** account for Sheets integration
- **Telegram** bot token and chat ID

---

### 🔧 Step-by-Step Configuration

#### 1. Import the Workflow
- Copy the JSON workflow code.
- In **n8n**: `Workflows → + Add Workflow → Import from JSON`.
- Paste and import.

#### 2. Configure Bright Data
- In **n8n**: `Credentials → + Add Credential → HTTP Header Auth`.
- Set `Authorization: Bearer BRIGHT_DATA_API_KEY`.
- Use dataset ID: `gd_lmrpz3vxmz972ghd7`.

#### 3. Set Up Google Sheets
- Create a new Google Sheet named `Financial Data Tracker`.
- Copy the Sheet ID from the URL.
- In **n8n**: `Credentials → + Add Credential → Google Sheets OAuth2 API`.
- Update the Sheet ID in the node `📊 Filtered Output & Save to Sheet`.

#### 4. Set Up Telegram Bot
- Create bot via [@BotFather](https://t.me/BotFather).
- Save the bot token and chat ID.
- In **n8n**: `Credentials → + Add Credential → Telegram API`.
- Update the node `📤 Send Chart on Telegram` with your chat ID.

#### 5. Test and Activate
- Trigger the workflow with a test keyword (e.g., `"AAPL"`).
- Check execution logs, Google Sheet updates, and Telegram chart delivery.
- Activate the workflow to run via its webhook URL.

---

## 📋 Key Features

- 🔍 **Keyword-Based Search**: Query by keyword, ticker, or industry.
- 💰 **Comprehensive Financial Data**: Market cap, prices, earnings, etc.
- 📊 **Auto Chart Generation**: Interactive market cap charts.
- 📱 **Telegram Delivery**: Visual insights to your device.
- 💾 **Google Sheets Storage**: Historical data archiving.
- ⚡ **Real-time Data**: Fast processing via Bright Data.

---

## 📊 Output Data Fields

| Field           | Description                        | Example              |
|----------------|------------------------------------|----------------------|
| Company Name    | Full company name                  | `Apple Inc.`         |
| Stock Ticker    | Trading symbol                     | `AAPL`               |
| Market Cap      | Total market capitalization        | `$2.89T`             |
| Current Price   | Latest stock price                 | `$189.25`            |
| Exchange        | Stock exchange                     | `NASDAQ`             |
| Sector          | Business sector                    | `Technology`         |
| PE Ratio        | Price to earnings ratio            | `28.45`              |
| 52 Week Range   | Annual high and low stock prices   | `$164.08 - $199.62`  |

---

## ❗ Troubleshooting

| Issue                     | Resolution                                                                 |
|--------------------------|----------------------------------------------------------------------------|
| Bright Data Connection   | Verify API key, dataset permissions, and credit availability              |
| Google Sheets Errors     | Re-authenticate, check sharing settings and Sheet ID                      |
| Telegram Not Receiving   | Verify bot token/chat ID, ensure bot is in chat, test credentials         |

---

## 💡 Performance Tips

- Use **specific keywords** for better results.
- Monitor **Bright Data usage** to avoid overages.
- Add **error handling** for failed steps.
- Use **rate limiting** if scaling the workflow.

---

## 🎯 Use Cases

- 📊 **Investment Research**: Analyze company or industry data.
- 🔍 **Market Monitoring**: Observe real-time price & cap changes.
- 🧮 **Competitive Analysis**: Compare multiple companies' metrics.
- 💼 **Portfolio Management**: Track and monitor investments.
- 📉 **Financial Reporting**: Generate insights for teams or clients.

---

## 🧾 License

MIT License

---
