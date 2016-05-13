You can add some emojis in your messages from zabbbix.

You should have `emoji_map` variable in `zbxtg_settings.py` configuration.
If you don't like default map, you can change it. 

<img src="https://i.imgur.com/j2Y0rXb.png" width="300px">

Add emoji to messages by using double braces:
```
{{problem}} Server is unreachable
```

Test from command line:
```
$ python zbxtg.py ableev "Test trigger with emoji" "Some {{info}} and {{ok}}. Omg, we have {{disaster}} in production. Looks like {{hankey}}, it's a {{problem}}. {{fire}} {{fire}} {{fire}}, {{bomb}}"
```

Result:

<img src="https://i.imgur.com/oNRBDRe.png" width="600px">