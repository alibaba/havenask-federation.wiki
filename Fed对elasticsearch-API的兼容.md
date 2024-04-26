Fed支持两种索引模式，默认创建的是lucene索引，支持所有非xpack的API：[https://www.elastic.co/guide/en/elasticsearch/reference/7.10/rest-apis.html](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/rest-apis.html)

如果创建的是havenask索引，即通过如下示例命令创建的索引：

    PUT test
    {
      "settings": {
        "index.engine": "havenask"
      },
      "mappings": {
        "properties": {
          "foo": {
            "type": "keyword"
          }
        }
      }
    }

havenask索引目前能支持的elasticsearch API如下：

### Document相关API

支持：

*   Index API：[https://www.elastic.co/guide/en/elasticsearch/reference/7.10/docs-index_.html](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/docs-index_.html)
    
*   Delete API：[https://www.elastic.co/guide/en/elasticsearch/reference/7.10/docs-delete.html](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/docs-delete.html)
    
*   Bulk API：[https://www.elastic.co/guide/en/elasticsearch/reference/7.10/docs-bulk.html](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/docs-bulk.html)

*   Update API：[https://www.elastic.co/guide/en/elasticsearch/reference/7.10/docs-update.html](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/docs-update.html)
    
*   Get API：[https://www.elastic.co/guide/en/elasticsearch/reference/7.10/docs-get.html](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/docs-get.html)

*   Multi Get API：[https://www.elastic.co/guide/en/elasticsearch/reference/7.10/docs-multi-get.html](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/docs-multi-get.html)


### Search相关API

havenas目前已经支持search API，支持了部分DSL。

另外访问havenask索引数据，可使用Havenask SQL API，具体见： [Havenask SQL API介绍](https://github.com/alibaba/havenask-federation/wiki/havenask-sql-API%E4%BB%8B%E7%BB%8D)

### Index相关API

#### 索引管理相关

支持：

*   [Create index](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-create-index.html)
    
*   [Delete index](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-delete-index.html)
    
*   [Get index](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-get-index.html)
    
*   [Index exists](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-exists.html)
    
*   [Clone index](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-clone-index.html)
    

不支持：

*   [Close index](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-close.html)
    
*   [Open index](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-open-close.html)
    
*   [Shrink index](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-shrink-index.html)
    
*   [Split index](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-split-index.html)
    
*   [Rollover index](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-rollover-index.html)
    
*   [Freeze index](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/freeze-index-api.html)
    
*   [Unfreeze index](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/unfreeze-index-api.html)
    
*   [Resolve index](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-resolve-index-api.html)
    

#### mapping管理相关

支持：

*   [Get mapping](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-get-mapping.html)
    
*   [Get field mapping](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-get-field-mapping.html)
    
*   [Type exists](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-types-exists.html)
    

不支持

*   [Put mapping](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-put-mapping.html)
    

#### 别名管理相关

支持：

*   [Add index alias](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-add-alias.html)
    
*   [Delete index alias](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-delete-alias.html)
    
*   [Get index alias](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-get-alias.html)
    
*   [Index alias exists](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-alias-exists.html)
    
*   [Update index alias](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-aliases.html)
    

#### 索引setting相关

支持：

*   [Update index settings](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-update-settings.html)
    
*   [Get index settings](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-get-settings.html)
    
*   [Analyze](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-analyze.html)
    

#### 索引模板相关

支持：

*   [Put index template](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-put-template.html)
    
*   [Get index template](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-get-template.html)
    
*   [Delete index template](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-delete-template.html)
    
*   [Put component template](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-component-template.html)
    
*   [Get component template](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/getting-component-templates.html)
    
*   [Delete component template](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-delete-component-template.html)
    
*   [Simulate index](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-simulate-index.html)
    
*   [Simulate template](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-simulate-template.html)
    

#### 指标相关接口

支持：

*   [Index stats](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-stats.html)
    
*   [Index segments](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-segments.html)
    
*   [Index recovery](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-recovery.html)
    
*   [Index shard stores](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-shards-stores.html)
    
以上接口功能上支持，但是segment相关的文档、存储信息暂时无法获取。

#### Snapshot相关接口

支持：

*   [Repository API](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/snapshot-restore-apis.html#snapshot-restore-repo-apis)
    
*   [Snapshot And Restore API](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/snapshot-restore-apis.html#snapshot-management-apis)

#### 索引状态相关

以下接口，havenask从功能上暂不支持

*   [Clear cache](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-clearcache.html)
    
*   [Refresh](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-refresh.html)
    
*   [Flush](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-flush.html)
    
*   [Synced flush](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-synced-flush-api.html)
    
*   [Force merge](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/indices-forcemerge.html)
    

#### dangling索引接口

支持：

*   [List dangling indices](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/dangling-indices-list.html)
    
*   [Import dangling index](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/dangling-index-import.html)
    
*   [Delete dangling index](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/dangling-index-delete.html)
    

### 集群相关API

支持：

*   [Cluster allocation explain](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/cluster-allocation-explain.html)
    

*   [Cluster get settings](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/cluster-get-settings.html)
    
*   [Cluster health](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/cluster-health.html)
    
*   [Cluster reroute](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/cluster-reroute.html)
    
*   [Cluster state](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/cluster-state.html)
    
*   [Cluster stats](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/cluster-stats.html)
    
*   [Cluster update settings](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/cluster-update-settings.html)
    
*   [Nodes feature usage](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/cluster-nodes-usage.html)
    
*   [Nodes hot threads](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/cluster-nodes-hot-threads.html)
    
*   [Nodes info](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/cluster-nodes-info.html)
    
*   [Nodes reload secure settings](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/cluster-nodes-reload-secure-settings.html)
    
*   [Nodes stats](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/cluster-nodes-stats.html)
    
*   [Pending cluster tasks](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/cluster-pending.html)
    
*   [Remote cluster info](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/cluster-remote-info.html)
    
*   [Task management](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/tasks.html)
    
*   [Voting configuration exclusions](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/voting-config-exclusions.html)
    

### Compact and aligned text (CAT) API

havenask索引支持全部cat接口：[https://www.elastic.co/guide/en/elasticsearch/reference/7.10/cat.html](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/cat.html)。

### Ingest API

支持：

*   [Put pipeline](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/put-pipeline-api.html) to add or update a pipeline
    
*   [Get pipeline](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/get-pipeline-api.html) to return a specific pipeline
    
*   [Delete pipeline](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/delete-pipeline-api.html) to delete a pipeline
    
*   [Simulate pipeline](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/simulate-pipeline-api.html) to simulate a call to a pipeline