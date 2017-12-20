## PROBLEMS
Q: My bot is not answering in the group chat, what should I do? 

A: Mention your bot: "/start@MyBot" in the group chat, [test in command line](https://github.com/ableev/Zabbix-in-Telegram/wiki/How-to-test-script-in-command-line)

Q: It is still not answering, why is that?

A: Try to kick it and invite again, sometimes telegram platform is not working correctly with that

***

## First steps
1. Invite your bot to the group chat
2. Mention you bot in the group (for example, `@ZbxTgDevBot`)

## Test from command line
Run script from command line<br/>
`./zbxtg_group.py "Zabbix in Telegram" "test" "test"`<br/>
The first argument is the name of group.
In case of success you will receive test message in your group chat.

## Web interface, add media for users and create actions
1. Add new media type<br/>
<img src="http://i.imgur.com/OTq4aQd.png" width="400px">
2. Add new media for user with group name (if you don't have such user, you can create a new one)<br/>
<img src="https://i.imgur.com/TgcCqDf.png" width="400px">
3. Create new action or add new sending rule to existing
