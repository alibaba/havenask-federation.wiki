# Havenask SQL API介绍

# API介绍

fed支持将SQL直接转发到Havenask的计算进程Qrs，API示例如下：

    GET /_havenask/sql?query=select * from test
    
    USE_TIME: 16.437ms, ROW_COUNT: 0
    
    ------------------------------- TABLE INFO ---------------------------
            _routing(multi_char) |              _seq_no(int64) |             _id(multi_char) |              f1(multi_char) |             _version(int64) |        _primary_term(int64) |
    
    ------------------------------- SEARCH INFO ---------------------------
    runSqlTimeInfo { sqlPlanStartTime: 1683709939798746 sqlPlanTime: 7475 sqlPlan2GraphTime: 137 sqlRunGraphTime: 8730 } exchangeInfos { kernelName: "ExchangeKernel" nodeName: "2" hashKey: 10002 totalAccessCount: 1 searcherUseTime: 8133 fillResultUseTime: 171 poolSize: 416 } scanInfos { kernelName: "ScanKernel" nodeName: "0" tableName: "test" hashKey: 10000 parallelNum: 1 totalUseTime: 356 totalEvaluateTime: 6 totalOutputTime: 25 totalComputeTimes: 1 totalInitTime: 325 } rpcInfos { totalRpcCount: 1 useTime: 8133 beginTime: 1683709939806572 rpcNodeInfos { isReturned: true specStr: "172.17.0.2:39300" rpcUseTime: 7762 callUseTime: 8051 rpcBegin: 1683709939806873 rpcEnd: 1683709939814635 netLatency: 1572 } }
    
    ------------------------------- TRACE INFO ---------------------------
    

# API参数说明

|  **参数名**  |  **取值范围**  |  **默认值**  |  **参数说明**  |
| --- | --- | --- | --- |
|  query  |  SQL语句  |  无，必传参数  |  传递SQL语句，为必传参数  |
|  trace  |  DISABLE, FATAL,ERROR,WARN,INFO,DEBUG, TRACE1, TRACE2, TRACE3, SCHEDULE, NOTSET  |  DISABLE  |  在前端输出查询过程中的相关信息  |
|  format  |  string, json，full\_json, flatbuffers  |  string  |  返回结果类型，详情, json建议使用full\_json格式，速度快建议为flatbuffers  |
|  timeout  |  ulimit  |  由sql配置决定  |  query查询超时限制，单位ms  |
|  searchInfo  |  true, false  |  false  |  是否返回search info信息  |
|  sqlPlan  |  true, false  |  false  |  是否返回sql plan信息  |
|  forbitMergeSearchInfo  |  true, false  |  false  |  qrs不合并各列search返回的searchInfo, 用于查各列的详细信息  |
|  resultReadable  |  true, false  |  false  |  在format为json/full\_json时，json中会加一些换行增加可读性  |
|  parallel (Ha3 < 3.8.0适用)  |  1-16  |  1  |  searcher上开启多路并行优化Ha3 >= 3.8.0版本请使用新的实现: 详情注意: 新老实现不兼容，请勿同时启用  |
|  parallelTables (Ha3 < 3.8.0适用)  |   |   |  多个table间用'\|'分隔，配合并行使用，表示哪些table可以支持拆分并行，主要用于join场景  |
|  databaseName  |   |   |  指定默认dbName，用于qrs访问对应的search，qrs也可以同时访问多个search，需要在query子句的table前拼上dbName.tableName  |
|  lackResultEnable  |  true, false  |  false  |  允许结果缺列，例如一列rpc超时  |
|  iquan.optimizer.debug.enable  |  true/false  |  false  |  是否开启优化阶段的debug功能  |
|  iquan.optimizer.sort.limit.use.together  |  true/false  |  true  |  是否强制要求order by后一定要有limit  |
|  iquan.optimizer.force.limit.num  |  ulimit  |  100  |  如果开启了iquan.optimizer.force.limit.enable， iquan将这个选项的值作为limit的大小  |
|  iquan.optimizer.join.condition.check  |  true/false  |  true  |  是否强制要求join的字段为hash字段  |
|  iquan.optimizer.force.hash.join  |  true/false  |  false  |  是否强制让所有的join节点都变为hash join  |
|  iquan.plan.format.type  |  json  |  json  |  iquan产出的执行计划的格式。目前只支持json。  |
|  iquan.plan.prepare.level  |  rel.post.optimizejni.post.optimize  |  jni.post.optimize  |  和cache或者动态参数配合使用。推荐jni.post.optimize.当用户开启了  |
|  iquan.plan.cache.enable  |  true / false  |  false  |  是否将当前的结果放入cache中。  |
|  exec.source.id  |   |  ""  |  指定串访问特定行，多exchange时有用，默认按时间生成  |
|  exec.source.spec  |   |  ""  |  指定业务方来源，请按照指定格式填写TPP推荐场景: tpp-appid-abid-solutionid-ip其他场景: 产品名-系统名-IP  |
|  dynamic\_params  |  二维数组  |  无  |  参考  |
|  urlencode\_data  |  true / false  |  false  |  如果对dynamic\_params的内容做了urlencode，需要设置为true  |

# API返回格式

API默认是string的返回格式，如果要使用其他返回格式，则加上format参数，示例如下：

    GET /_havenask/sql?query=select count(*) from test&format=full_json
    
    {"total_time":5.493,"covered_percent":1.0,"row_count":0,"format_type":"full_json","search_info":{},"trace":[],"sql_result":{"data":[],"column_name":["COUNT(*)"],"column_type":["uint64"]},"error_info":{"ErrorCode":0,"Error":"ERROR_NONE","Message":""}}

具体格式内容说明，请参见：[查询结果解析](https://github.com/alibaba/havenask/wiki/%E6%9F%A5%E8%AF%A2%E7%BB%93%E6%9E%9C%E8%A7%A3%E6%9E%90)

# SQL语法
Havenask SQL语法具体功能请参见：[SQL语法](https://havenask.net/#/doc/v1-1-0/sql/query_grammar/sql_grammar/select)

# 自定义函数
Havenask SQL在检索过程中支持 UDF 、 UDAF 、TVF 三种类型的自定义函数，具体功能请参见：[UDF](https://havenask.net/#/doc/v1-1-0/sql/query_grammar/custom_function/udf/intro) 、 [UDAF](https://havenask.net/#/doc/v1-1-0/sql/query_grammar/custom_function/udaf/intro) 、[《TVF》](https://havenask.net/#/doc/v1-1-0/sql/query_grammar/custom_function/tvf/buildin_tvf)

# 注意事项
* havenask SQL如果需要查询明细数据，则索引名称要带上_summary_后缀，并带上_id过滤条件查询，示例如下：
```
GET /_havenask/sql?query=select * from test_summary_ where _id = 'xxx'
GET /_havenask/sql?query=select * from test_summary_ where _id in ('xxx', 'xxx')
```