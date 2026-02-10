"""
Professional Telegram Bot
-------------------------
Features:
- Start command
- Echo user messages
- Save messages to file
"""

from telegram import Update
from telegram.ext import (
    ApplicationBuilder,
    CommandHandler,
    MessageHandler,
    ContextTypes,
    filters,
)

DATA_FILE = "messages.txt"
TOKEN = "PUT_YOUR_BOT_TOKEN_HERE"


# -------- Commands -------- #

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Send welcome message."""
    await update.message.reply_text(
        "Hello 👋\n"
        "I am your Telegram bot.\n"
        "Send me any message and I will save it."
    )


# -------- Message Handler -------- #

async def save_message(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Save user message to file and echo back."""
    user = update.message.from_user.username or "unknown"
    text = update.message.text

    with open(DATA_FILE, "a", encoding="utf-8") as f:
        f.write(f"{user}: {text}\n")

    await update.message.reply_text("Message saved ✅")


# -------- Main -------- #

def main():
    """Run the bot."""
    app = ApplicationBuilder().token(TOKEN).build()

    app.add_handler(CommandHandler("start", start))
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, save_message))

    print("Bot is running...")
    app.run_polling()


if __name__ == "__main__":
    main()
