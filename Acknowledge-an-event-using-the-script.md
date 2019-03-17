I always say that the script should be safe for a non-experienced user. 

It should not harm in any way, especially if it is running inside some serious infrastructure.

But you can create an action with a quick URL to acknowledge an event.

Action example:

```
{{{TRIGGER.SEVERITY}}}{TRIGGER.NAME} on {HOSTNAME}
```
```
Last value: {ITEM.LASTVALUE1} ({TIME})
Started: {EVENT.TIME} {EVENT.DATE}
You can [acknowledge](http://192.168.56.102/zabbix/zabbix.php?action=acknowledge.edit&backurl=zabbix.php%3Faction%3Dproblem.view%26page%3D1%26uncheck%3D1&eventids%5B0%5D={EVENT.ID}) this event
zbxtg;markdown
zbxtg;graphs
zbxtg;graphs_period=10800
zbxtg;itemid:{ITEM.ID1}
zbxtg;title:{HOST.HOST} - {TRIGGER.NAME}
```

How it looks like:
![image](https://user-images.githubusercontent.com/238149/54483569-4c91d300-4866-11e9-856f-e862214332b0.png)
![image](https://user-images.githubusercontent.com/238149/54483571-51ef1d80-4866-11e9-8a48-83d596f3240f.png)

Pros:
1. You can quickly acknowledge
2. It is safe, you should be logged in
3. A bot cannot hurt your monitoring system

Cons:
1. You should be logged in, but it is safe
2. You need to open a browser