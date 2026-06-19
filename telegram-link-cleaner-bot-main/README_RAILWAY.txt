RAILWAY HOSTING STEPS

1. Create your Telegram bot with BotFather and copy BOT_TOKEN.

2. Get API_ID and API_HASH:
   - Go to https://my.telegram.org
   - Open API development tools
   - Create an app
   - Copy API_ID and API_HASH

3. Add the bot to your Telegram group as admin.
   Enable:
   - Delete Messages
   - Ban Users / Restrict Members

4. Upload this folder to GitHub:
   - bot.py
   - requirements.txt
   - railway.json
   - README.txt
   - README_RAILWAY.txt

5. In Railway, create a new project from your GitHub repo.

6. In Railway Variables, add:
   - API_ID = your Telegram API ID
   - API_HASH = your Telegram API hash
   - BOT_TOKEN = your BotFather token

7. Optional Railway Variables:
   - BOT_SPAM_ACTION = ban
   - USER_SPAM_ACTION = mute
   - ALLOW_CHANNEL_POSTS = true
   - ALLOW_ANONYMOUS_ADMIN_COMMENTS = true
   - ALLOW_CHANNEL_IDENTITY_COMMENTS = true
   - ALLOW_LINKED_CHANNEL_FORWARDS = true
   - ALLOW_CHANNEL_MEDIA_WITH_LINKS = true
   - TRUSTED_CHANNEL_IDS = comma-separated channel IDs, optional, accepts -100 IDs
   - ADMIN_CACHE_TTL = 300
   - ADMIN_MISS_REFRESH_SECONDS = 5
   - FLOOD_MESSAGE_LIMIT = 8
   - SIMILAR_MESSAGE_LIMIT = 3
   - SIMILARITY_THRESHOLD = 0.72
   - LOG_LEVEL = INFO

   The bot automatically checks Telegram permissions before running spam
   filters. Group chat owners and admins can post anything in the group chat,
   including hidden links, button links, URL links, and promotional text.
   Anonymous admins and linked channel posts are also allowed. The Telegram
   admin list is cached for ADMIN_CACHE_TTL seconds, then refreshed. If a newly
   added admin is not in the cache yet, the bot can force a refresh every
   ADMIN_MISS_REFRESH_SECONDS seconds. No admin IDs need to be added manually.
   Every delete prints an audit log with delete reason, function/caller, sender
   ID, sender_chat ID, chat ID, message text, and message entities. Set
   LOG_LEVEL = DEBUG if you want extra low-level queue traces in Railway logs.
   Allowed protected messages are logged as "Allowed Owner", "Allowed Admin",
   "Allowed Anonymous Admin", "Allowed sender_chat", or "Allowed Linked Channel".

8. Start command:
   python bot.py

IMPORTANT
- Do not generate a domain. This is a worker bot, not a website.
- Keep BOT_TOKEN and API_HASH private.
- If spam still appears, confirm the bot has Delete Messages and Ban Users permission.
