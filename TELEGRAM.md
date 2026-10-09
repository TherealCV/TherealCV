# Telegram alerts

The strategy can push BUY / SELL entries and trade exits straight to Telegram using a TradingView webhook — no relay server needed.

## 1. Create a bot
1. In Telegram, message **@BotFather**, send `/newbot`, and copy the bot token (e.g. `123456:ABC-DEF...`).
2. Send any message to your new bot (or add it to your group/channel as admin).
3. Get your chat ID: open `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates` and read `"chat":{"id": ...}`. Group/channel IDs start with `-100`.

## 2. Configure the strategy
In the strategy settings, **Telegram** group:
- **Enable Telegram Alerts**: on
- **Telegram Chat ID**: the ID from step 1.3
- **Notify On Exits**: on/off

## 3. Create the TradingView alert
1. Alerts → Create alert → Condition: *PH/PL Auto Fib Displacement Entry v6* → **alert() function calls only**.
2. Notifications → **Webhook URL**: `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/sendMessage`
3. Leave the message field as is — the script builds the JSON body (`{"chat_id": ..., "text": ...}`) itself.

Webhooks require TradingView 2‑factor authentication and a paid plan. Keep the bot token private: it lives only in the alert's webhook URL, never in the script.

## Example messages
```
BUY BTCUSDT (15)
Entry: 61234.50
Stop: 60980.00
TP: 62110.25
```
```
EXIT BTCUSDT (15)
Long Exit @ 62110.25
P/L: 175.30 USD
```
