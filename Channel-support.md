Only public channels are allowed, use it as a private username. 
For example, if your channel has public link "@Zabbix_in_Telegram", fill user's media "Telegram" with that nickname.

If you want to use private channels, you need to use tips and tricks from internet: https://www.google.com/search?q=telegram+bot+private+channel&oq=telegram+bot+private 

Shortly:
1. Get chatid of private channel
2. Save it manually to uids.txt with random username, for example, "123" 

`echo "name;private;-uidPrivateGroup" > uids.txt`

3. Use "123" as telegram media for any user

### Script won't be getting any info about chat_id if it finds chat_id in cache file