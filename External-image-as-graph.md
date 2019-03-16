If you want to attach an image from a different source instead of zabbix's graph, you can place a special directive "external_image". 

E.g.
```
zbxtg;external_image:{ITEM.LASTVALUE2}
```

Where `{ITEM.LASTVALUE2}` contains a valid URL with an image. 