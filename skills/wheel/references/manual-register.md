# 手動登記（腳本不在時）


```bash
mkdir -p ~/.wheel
[ -s ~/.wheel/registry.tsv ] && [ "$(tail -c1 ~/.wheel/registry.tsv)" = "" ] || echo >> ~/.wheel/registry.tsv
printf '%s\t%s\t%s\t%s\t%s\n' "$(date +%F)" "<裁決>" "<問題一句>" "<首選>" "<YYYY-MM-DD>" >> ~/.wheel/registry.tsv
```
