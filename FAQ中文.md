本文主要记录一些运行报错的信息以及解决情况，别的详细信息请阅读[英文版FAQ](https://github.com/aliyun/mongo-shake/wiki/FAQ)。

## Q: 报错"Oplog Tailer initialize failed"
**A**: 请查看具体报错细节，如果是关于源端mongodb的，请检测源端mongodb的连通性。如果是关于worker的，请检测tunnel的配置，tunnel地址是否可连通。

## Q: 报错"Oplog Tailer initialize failed: no reachable servers"
**A**: 请先检查mongodb的连通性；如果源端是单节点配置比如hidden结点，但是`mongo_connect_mode`是默认的那么也会报错，此时需要改为`standalone`，我们建议把整个集群都配置上以防止切换情况发生。

## Q: 报错"error type[*mgo.QueryError] error[no such cmd: applyOps]"
**A**: 这表明拉取的oplog里面有applyOps信息，但目前applyOps对于目的是集群版的暂未支持。

## Q: 报错"Oplog Tailer initialize failed: no oplog ns in mongo"
**A**: 通常，这个是权限不够；此外，还需要检查一下oplog是否存在，尤其单节点的情况；另外，如果是sharding，给的地址需要是shard的地址而不是mongos，连接串格式需要按照如下进行配置：`mongodb://user1:passwd1@10.1.1.1:20011,10.1.1.2:20112;mongodb://user2:passwd2@10.1.2.1:20011,10.1.2.2:20112`。
此外，如果是单节点，但是同步模式是document全量同步，那么v2.0.6以后的版本不会抛这个错误。

## Q: 报错"oplog syncer internal error: current starting point[6672853605600460800] is bigger than the newest"
**A**: 这表明checkpoint地址比目前mongodb有的最新的oplog还新，这是不允许的。

## Q: <span id="duplicate_key">报错"duplicate key"</span>
**A**: 可以启用`replayer.executor.upsert`和`replayer.executor.insert_on_dup_update`。但通常，用户最好先检查一下这个原因，mongoshake同步不会产生这个问题。另外，对于sharding的情况，不建议开启这个参数，将可能会引发[错误](https://github.com/alibaba/MongoShake/issues/196)。

## Q: 报错"ns {xx yy} to be synced already exists in dest mongodb"
**A**: 这个错误发生在全量同步阶段，表示表已经在目的库存在了，这个时候用户要么自己删除表，要么启用`replayer.collection_drop`参数进行删除。

## Q: 报错"An upsert on a sharded collection must contain the shard key"
**A**: 请参考[duplicate key](#duplicate_key)

## Q: 运行对比脚本报错"Reserved characters such as ':' must be escaped according RFC 2396. An IPv6 address literal must be enclosed in '[' and ']' according to RFC 2732."
**A**: `--src`和`--dest`需要以`mongodb://`开头：`--src=mongodb://username:password@primaryA,secondaryB,secondaryC`