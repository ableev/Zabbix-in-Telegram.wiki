If you want to attach an image from a different source instead of zabbix's graph, you can place special directive "extimg". 

E.g.
```
zbxtg;extimg:{ITEM.LASTVALUE2}
```

Where `{ITEM.LASTVALUE2}` contains valid URL with an image. 