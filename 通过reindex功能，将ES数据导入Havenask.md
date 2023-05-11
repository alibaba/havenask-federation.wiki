# 通过reindex功能，将ES数据导入Havenask

# 功能说明

在fed创建的实时模式索引，可以支持index、bulk接口。reindex功能获取源端数据后，使用bulk接口将数据写入目标索引，所以可以通过redinex功能将ES的数据导入Havenask。

由于目前Havenask不支持search、scroll接口，所以无法将Havenask数据导入ES，只支持单项的的从ES导入Havenask。

# 功能介绍

创建一个名为test\_es的ES索引：

    PUT test_es
    {
        "mappings": {
            "properties": {
                "foo": {
                    "type": "keyword"
                }
            }
        }
    }

对test\_es写入若干数据：

    POST _bulk
    { "index" : { "_index" : "test_es", "_id" : "1" } }
    { "foo" : "value1" }
    { "index" : { "_index" : "test_es", "_id" : "2" } }
    { "foo" : "value2" }
    { "index" : { "_index" : "test_es", "_id" : "3" } }
    { "foo" : "value3" }
    { "index" : { "_index" : "test_es", "_id" : "4" } }
    { "foo" : "value4" }

然后创建havenask索引，索引mapping跟es索引保持一致：

    PUT test_ha3
    {
        "settings": {
            "index.engine": "havenask",
            "index.havenask.realtime.enable" : true,
            "index.havenask.realtime.topic_name" : "xxx",
            "index.havenask.realtime.bootstrap.servers" : "xxx:9092"
        },
        "mappings": {
            "properties": {
                "foo": {
                    "type": "keyword"
                }
            }
        }
    }

此时需要准备好kafka环境，以及一个新的topic（如果topic有数据，test\_ha3会先加载这些数据，导致test\_ha3和test\_es数据不一致，如果其他索引也配置了相同的topic，则其他索引也会写入test\_es的数据）

然后执行reindex命令：

    POST _reindex
    {
      "source": {
        "index": "test_es"
      },
      "dest": {
        "index": "test_ha3"
      }
    }

命令执行完成后，通过sql接口可以看到test\_ha3导入了这4条记录：

    GET /_havenask/sql?query=select * from test_ha3
    
    USE_TIME: 5.058ms, ROW_COUNT: 4
    
    ------------------------------- TABLE INFO ---------------------------
            _routing(multi_char) |              _seq_no(int64) |             foo(multi_char) |             _id(multi_char) |             _version(int64) |        _primary_term(int64) |
                            null |                          -2 |                      value1 |                           1 |                          -1 |                           0 |
                            null |                          -2 |                      value2 |                           2 |                          -1 |                           0 |
                            null |                          -2 |                      value3 |                           3 |                          -1 |                           0 |
                            null |                          -2 |                      value4 |                           4 |                          -1 |                           0 |
    
    ------------------------------- SEARCH INFO ---------------------------
    runSqlTimeInfo { sqlPlanStartTime: 1683775467496850 sqlPlanTime: 3344 sqlPlan2GraphTime: 77 sqlRunGraphTime: 1582 } exchangeInfos { kernelName: "ExchangeKernel" nodeName: "2" hashKey: 10002 totalAccessCount: 1 searcherUseTime: 1188 fillResultUseTime: 124 rowCount: 4 poolSize: 512 tablePoolSize: 49152 } scanInfos { kernelName: "ScanKernel" nodeName: "0" tableName: "test_ha3" hashKey: 10000 parallelNum: 1 totalOutputCount: 4 totalScanCount: 4 totalUseTime: 194 totalSeekTime: 11 totalEvaluateTime: 6 totalOutputTime: 11 totalComputeTimes: 1 totalInitTime: 165 totalSeekCount: 4 } rpcInfos { totalRpcCount: 1 useTime: 1188 beginTime: 1683775467500443 rpcNodeInfos { isReturned: true specStr: "172.17.0.2:39300" rpcUseTime: 1014 callUseTime: 1117 rpcBegin: 1683775467500554 rpcEnd: 1683775467501568 netLatency: 227.000061 } }
    
    ------------------------------- TRACE INFO ---------------------------
    

# 将远端集群的es索引同步到本地集群的haveask索引

reindex还支持将远端集群的es索引同步到本地集群的haveask索引，假设test\_es在远端集群。在目的集群config/havenask.yml配置：

    reindex.remote.whitelist: "xxx:9200"

然后reindex命令调整如下命令即可：

    POST _reindex
    {
      "source": {
        "remote": {
          "host": "http://xxx:9200",
          "username": "xxx",
          "password": "xxx"
        },
        "index": "test_es"
      },
      "dest": {
        "index": "test_ha3"
      }
    }