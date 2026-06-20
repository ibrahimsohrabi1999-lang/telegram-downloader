
import os
from flask import Flask
from telegram.ext import Updater, CommandHandler, MessageHandler, Filters
from yt_dlp import YoutubeDL

TOKEN = os.getenv("BOT_TOKEN")

app = Flask(__name__)

def start(update, context):
    update.message.reply_text("سلام ابراهیم! لینک ویدیو را بفرست تا برایت دانلود کنم.")

def download_video(url):
    ydl_opts = {
        "format": "mp4",
        "outtmpl": "video.mp4"
    }
    with YoutubeDL(ydl_opts) as ydl:
        ydl.download([url])
    return "video.mp4"

def handle_message(update, context):
    url = update.message.text
    update.message.reply_text("در حال دانلود... لطفاً صبر کن")

    try:
        file_path = download_video(url)
        update.message.reply_video(open(file_path, "rb"))
        os.remove(file_path)
    except Exception as e:
        update.message.reply_text("خطا در دانلود ویدیو")

@app.route("/")
def home():
    return "Bot is running"

def main():
    updater = Updater(TOKEN, use_context=True)
    dp = updater.dispatcher

    dp.add_handler(CommandHandler("start", start))
    dp.add_handler(MessageHandler(Filters.text, handle_message))

    updater.start_polling()
    updater.idle()

if __name__ == "__main__":
    main()
