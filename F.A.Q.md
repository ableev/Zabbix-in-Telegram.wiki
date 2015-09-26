# F.A.Q
## How to send message to Group Chat
1. Add bot to group
2. Send somthing to Group Chat
3. Check **chat id** in getUpdates https://api.telegram.org/bot.../getUpdates
4. Add line to _/tmp/zbxtg/uids.txt_ like `groupChatName;user;<chatID>`. For example `noc;user;-12345`.
5. Add Media with _"Send to"_ `<groupChatName>`
