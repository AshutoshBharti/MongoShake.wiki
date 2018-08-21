If you have a question that isn't listed below, please create an issue and we will do response and then add in this document if necessary.

### Q: Does MongoShake support MongoDB version 2.4?
**A**: No. MongoDB version under 3.0 is not supported.

### Q: Will MongoShake synchronize the admin collection?
**A**: No. Both the "admin" and "local" will not be synchronized.

### Q: Does MongoShake support full backup?
**A**: No. MongoShake only fetches oplog and do sync which is an incremental replication.

### Q: How to monitor the MongoShake?
**A**: MongoShake supplies restful api(default is 9100 in the configuration named `http_profile`) to monitor internal status in serveral aspect:

*  `worker`: display internal worker status including `worker_id`, `jobs_in_queue`, `jobs_unack_buffer`, `last_unack`, `last_ack`, `count`.
*  `sentinel`: display sentinel configuration: `OplogDump`(dump oplog journal, "0" means no journal, "1" means sampling, "2" means dump all), `DuplicatedDump`(write duplicate oplog into log if enable), `Pause`(the whole mongoshake synchronization will be paused if enable), `TPS`(control the speed of data synchronization).
*  `repl`: display overall status: `logs_get`(how many oplog we get), `logs_repl`(how many oplog we replay), `logs_success`(how many oplog we replay successfully), `lsn`(last sent), `lsn_ack`(the minimum ack value in all worker queue except 0), `lsn_ckpt`(checkpoint), `now`, `replset`, `tag`, `who`.
*  `conf`: display configuration.

User can use `curl` command to visit this port. Besides, we offer `mongoshake-stat` script to monitor MongoShake through the restful api in the following realtime way. <br>
```
vinllen@ ~/code/mongo-shake-github/mongo-shake/bin$ ./mongoshake-stat --port=9100
|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|
|        logs_get/sec |       logs_repl/sec |    logs_success/sec |            lsn.time |        lsn_ack.time |       lsn_ckpt.time |            now.time |             replset |
|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|
|                none |                none |                none | 2018-07-29 23:10:41 | 2018-07-29 23:10:41 | 2018-07-29 23:10:41 | 2018-07-31 11:55:03 |zz-mgset-source-20180711 |
|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|
|                   0 |                   0 |                   0 | 2018-07-29 23:10:41 | 2018-07-29 23:10:41 | 2018-07-29 23:10:41 | 2018-07-31 11:55:04 |zz-mgset-source-20180711 |
|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|
|                   1 |                   0 |                   0 | 2018-07-29 23:10:41 | 2018-07-29 23:10:41 | 2018-07-29 23:10:41 | 2018-07-31 11:55:05 |zz-mgset-source-20180711 |
|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|
|                   0 |                   0 |                   0 | 2018-07-29 23:10:41 | 2018-07-29 23:10:41 | 2018-07-29 23:10:41 | 2018-07-31 11:55:06 |zz-mgset-source-20180711 |
|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|
|                   0 |                   0 |                   0 | 2018-07-29 23:10:41 | 2018-07-29 23:10:41 | 2018-07-29 23:10:41 | 2018-07-31 11:55:07 |zz-mgset-source-20180711 |
|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|
|                   0 |                   0 |                   0 | 2018-07-29 23:10:41 | 2018-07-29 23:10:41 | 2018-07-29 23:10:41 | 2018-07-31 11:55:08 |zz-mgset-source-20180711 |
|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|---------------------|
```
The result will be clear every second.
*  `logs_get`: how many oplog we get in one second.
*  `logs_repl`: how many oplog we replay in one second.
*  `logs_success`: how many oplog we replay successfully in one second which is TPS.

### Q: How to build active-active replication(双活) in the current opensource version without `gid` support?
**A**: User can use filter(`filter.namespace.white` and `filter.namespace.black`) to fulfill this function. Currently, the granularity of filter is collection.<br>
For example, I have three databases in one mongodb replicaSet named `a`, `b` and `c`. Assume source replicaSet is `source-mongo` and target replicaSet is `target-mongo`, so we build two MongoShakes to fetch oplog from `source-mongo` and `target-mongo` respectively. And in the first MongoShake we only filter database name is equal to `a` or `b` while in the second MongoShake we only filter `c`. I draw a figure to make explanation clearly.<br>
![active_active](https://github.com/aliyun/mongo-shake/blob/master/resources/active_active_example.png)
Users can use their own `proxy` program to distribute data so that writing of `a` and `b` will go to the source database while `c` goto the target. 

### Q: How to verify that the replication result is correct?
**A**: User can use `comparision.py` script to do verification which fetches and compares data from the source database and the target database. But pay attention, it only compares the outline information like database number, collection number, documents number, same "_id" exist on both sides. So, if there is an entry `{"_id":1, "a":1}` in the source database and another entry `{"_id":1, "a":2}` in the target database, this comparison code is unable to verify.<br>
In the coming version, maybe `v1.6.0`, we will offer the exact match program that can solve the above question.

### Q: How to solve the duplicate key error?
**A**: Set `replayer.executor.insert_on_dup_update` and `replayer.executor.upsert` to true.