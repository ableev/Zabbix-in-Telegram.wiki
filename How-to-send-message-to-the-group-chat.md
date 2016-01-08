## First steps
1. Invite your bot to the group chat
2. Mention you bot in the group (for example, `@ZbxTgDevBot`)

## Test from command line
Run script from command line<br/>
`./zbxtg.py "Zabbix in Telegram" "test" "$(echo -e "zbxtg;chat")"`<br/>
The first argument is the name of group.
In the third argument you need to put "**zbxtg;chat**" to indicate that you need to send this message to group chat.<br/>
In case of success you will receive test message in your group chat.

## Web interface, add media for users and create actions
1. Add new media for user with group name (if you don't have such user, you can create a new one)<br/><img src="http://ableev.com/wp-content/uploads/zabbix-in-telegram-group-chat-new-media-for-user.png" width="500">
2. Create new action with "**zbxtg;chat**" in action's body<br/><img src="http://ableev.com/wp-content/uploads/zabbix-in-telegram-group-chat-new-action.png" width="500">
You need to add this keyword in both messages (about the problem and about the recovery)