# havenask-federation相关配置介绍

# havenask-federation集群级别配置

参考[快速开始](https://github.com/alibaba/havenask-federation/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)拉起集群、进入容器后，可以进行fed的集群配置。

## havenask.yml配置文件

进入容器后，havenask.yml文件位于config目录下，havenask.yml的各项配置可以参考elastic search的elasticsearch.yml:[Configuring Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/settings.html)。

这里说明一些和havenask相关的参数：
<table>
  <tr>
    <th>配置模块</th>
    <th>配置项目</th>
    <th>默认值</th>
    <th>配置含义</th>
  </tr>
  <tr>
    <td rowspan="2" align="center">Path(路径)</td>
    <td>path.data</td>
    <td>与bin目录同级的data目录。</td>
    <td>数据路径，默认在bin同级创建data目录。该目录会存放havenask相关的data数据。</td>
  </tr>
  <tr>
    <td>path.log</td>
    <td>与bin目录同级的logs目录。</td>
    <td>日志路径，默认在bin同级创建logs目录。该目录会存放havenask相关的log数据。</td>
  </tr>
  <tr>
    <td rowspan="6" align="center">Network(网络)</td>
    <td>node.attr.havenask.searcher.http.port</td>
    <td>39200</td>
    <td>searcher的http端口，默认为39200</td>
  </tr>
  <tr>
    <td>node.attr.havenask.searcher.tcp.port</td>
    <td>39300</td>
    <td>searcher的tcp端口，默认为39300</td>
  </tr>
  <tr>
    <td>node.attr.havenask.searcher.grpc.port</td>
    <td>39400</td>
    <td>searcher的grpc端口，默认为39400</td>
  </tr>
  <tr>
    <td>node.attr.havenask.qrs.http.port</td>
    <td>49200</td>
    <td>qrs的http端口，默认为49200</td>
  </tr>
  <tr>
    <td>node.attr.havenask.qrs.tcp.port</td>
    <td>49300</td>
    <td>qrs的tcp端口，默认为49300</td>
  </tr>
  <tr>
    <td>http.max_initial_line_length</td>
    <td>4kb</td>
    <td>http请求url参数的长度，默认是4kb，havenask SQL通过url参数传递，过长的SQL会导致请求出错，此参数建议配大，可配置为100mb</td>
  </tr>
  <tr>
    <td rowspan="2" align="center">Havenask相关</td>
    <td>havenask.engine.enabled</td>
    <td>false</td>
    <td>可选值为true或false。为true时会拉起和havenask相关的进程，确保可以使用havenask引擎。</td>
  </tr>
  <tr>
    <td>havenask.engine.set_default_engine</td>
    <td>false</td>
    <td>可选值为true或false。设置创建索引时的默认引擎，true时为havenask，false为lucene。</td>
  </tr>
</table>


# havenask-federation索引级别配置

## Havenask相关settings参数介绍

为了支持havenask引擎，除了elastic search相关的settings参数以外，fed还自定义了一些havenask相关的settings参数。

### 示例

如果需要修改havenask相关的settings参数，在创建索引时的settings参数中进行设置即可，示例如下：

    PUT test
    {
      "settings": {
        "index.engine": "havenask",	//设置引擎为havenask
        "index.havenask.hash_mode.hash_field": "foo",	//指定路由字段为foo
        "index.havenask.build_config.max_doc_count": 20000,
        "index.havenask.wal_config.sink.queue_size": 100000,
        "number_of_replicas": 0
      },
      "mappings": {
        "properties": {
          "foo": {
            "type": "keyword"
          }
        }
      }
    }

### 参数说明

|  参数名称  |  取值范围  |  默认值  |  参数说明  |
| --- | --- | --- | --- |
|  index.engine  |  lucene, havenask  |  lucene  |  指定使用havenask引擎或lucene引擎，可选参数为"havenask"或"lucene"。  |
|  index.havenask.build\_config.max\_doc\_count  |  大于0  |  10000  |  配置havenask flush的行为，当一个分片中的写入文档数量超过该值后，havenask会执行flush操作，将该分片内存中的索引数据写入磁盘。  |
|  index.havenask.wal\_config.sink.queue\_size  |  大于0  |  5000  |  文档写入队列长度，用户写入文档时，会写入该队列中，havenask从该队列中读取文档进行处理。当写入文档数量超过写入队列长度时，写入会失败，触发write retry。  |
|  index.havenask.hash\_mode.hash\_field  |   |  "\_id"  |  havenask采用的路由算法和es有所不同，因此如果需要指定其他字段进行路由，需要在setting中指定该字段。  |

# havenask的日志数据

## fed日志

fed的日志保存在logs目录下，默认在bin同级的logs目录下。

容器中默认的绝对路径为`/usr/share/havenask/logs/`

## havenask日志

qrs的相关日志在`/usr/share/havenask/data/havenask/local_search_12000/qrs/logs`

searcher的相关日志在`/usr/share/havenask/data/havenask/local_search_12000/general_p0_r0/logs`目录下