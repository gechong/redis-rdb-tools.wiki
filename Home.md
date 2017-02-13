Rdbtools 是一个Redis的快照文件解析器，可以根据快照文件导出JSON数据文件、分析Redis中每个键的占用空间情况等
rdb --command json /data/dump.rdb > dump.json
rdb -c memory /data/dump.rdb > dump.csv