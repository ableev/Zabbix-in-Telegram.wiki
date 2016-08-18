This plugin supports [usage of chat emojis](Emoji-in-messages). You can use this feature to visualize trigger severity right in the message from Zabbix.

# How to implement

## Prepare your "emoji_map"

You can find it in [zbxtg_settings.py](../blob/master/zbxtg_settings.example.py). 

Format: `"Severity_name": "some_emoji_symbol"`  
Make "Severity_name" match exactly the same name of trigger severity, so it would match Zabbix's `{TRIGGER.SEVERITY}`.

Example:

```
emoji_map = {
    "OK": "✅",
    "Not classified": "❕",
    "Information": "ℹ️",
    "Warning": "⚠️",
    "Average": "❗",
    "High": "❌",
    "Disaster": "🔥"
}
```

You can use any emoji you want! Just make sure Telegram supports it and renders it as a graphic icon.

## Change Zabbix Action

Add `{{{TRIGGER.SEVERITY}}}` as a prefix to the **message's subject**, so it would looks something like this:

`{{{TRIGGER.SEVERITY}}} FAIL: {TRIGGER.NAME} on {HOSTNAME}`

Then add `{{OK}}` to the **Recovery subject**:

`{{OK}} OK: {TRIGGER.NAME} on {HOSTNAME}`

# How it looks

Let's say you have default severity labels. That's how it would look:

### Not classified

![](http://i.imgur.com/XyMoD8t.png)

### Information

![](http://i.imgur.com/RHNdmka.png)

### Warning

![](http://i.imgur.com/0EcYSQy.png)

### Average

![](http://i.imgur.com/jaWxXFX.png)

### High

![](http://i.imgur.com/Z1nTabS.png)

### Disaster

![](http://i.imgur.com/dKtotIQ.png)
