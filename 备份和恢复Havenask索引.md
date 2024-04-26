Fed现在可以对Havenask的索引进行备份和恢复来保证数据的可靠性。使用方式完全兼容Elasticsearch的API。并且Fed的备份仓库支持了阿里云OSS对象存储，下面具体介绍了下Fed的备份功能。

# 创建快照仓库

Fed默认支持文件仓库和阿里云OSS对象存储窗口，其他的hdfs仓库等，需要单独安装插件。

## 文件仓库

创建文件仓库的方式可参见：[https://www.elastic.co/guide/en/elasticsearch/reference/7.10/snapshots-register-repository.html](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/snapshots-register-repository.html)

下面是相关示例：

在config/havenask.yml配置文件中增加'path.repo'配置文件备份的路径：

    path:
      repo:
        - /mount/backups
        - /mount/long_term_backups

然后在dev\_tools中执行以下命令：

    PUT /_snapshot/my_backup
    {
      "type": "fs",
      "settings": {
        "location": "/mount/backups/my_fs_backup_location"
      }
    }

location中配置备份路径，前缀必须是path.repo中配置的地址。

## OSS仓库

在dev\_tools中执行以下命令：

    PUT _snapshot/my_backup/
    {
        "type": "oss",
        "settings": {
            "endpoint": "http://oss-cn-hangzhou-internal.aliyuncs.com",
            "access_key_id": "xxxx",
            "secret_access_key": "xxxxxx",
            "bucket": "xxxxxx",
            "compress": true,
            "chunk_size": "500mb",
            "base_path": "snapshot/"
        }
    }

参数说明：

|  **参数**  |  **说明**  |
| --- | --- |
|  **endpoint**  |  OSS Bucket的内网访问域名。获取方式，请参见[访问域名和数据中心](https://help.aliyun.com/zh/oss/user-guide/regions-and-endpoints#concept-zt4-cvy-5db)。  |
|  **access\_key\_id**  |  用于标识用户。获取方式，请参见[获取AccessKey](https://help.aliyun.com/document_detail/159975.html#task-354412)。  |
|  **secret\_access\_key**  |  用于验证用户的密钥。获取方式，请参见[获取AccessKey](https://help.aliyun.com/document_detail/159975.html#task-354412)。  |
|  **bucket**  |  OSS Bucket的名称，需要一个已经存在的Bucket。获取方式，请参见[控制台创建存储空间](https://help.aliyun.com/zh/oss/getting-started/create-buckets-6#task-u3p-3n4-tdb)。  |
|  **compress**  |  打开快照文件的压缩功能： *   **true**：打开压缩功能，仅应用于元数据文件（索引映射和设置）。      *   **false**（默认值）：不打开压缩功能，数据文件未压缩。       |
|  **chunk\_size**  |  当您上传的数据非常大时，配置此参数可以限制快照过程中分块的大小。超过这个大小，数据将会被分块上传到OSS中。  |
|  **base\_path**  |  仓库的起始位置，默认为根目录。可以指定具体快照的存放目录，例如snapshot/myindex/。  |

# 获取仓库信息

## 获取所有仓库的信息

    GET _snapshot

## 获取指定仓库的信息

    GET _snapshot/my_backup

# 创建快照

## 为全部索引创建快照

    PUT _snapshot/my_backup/snapshot_1

以上命令会为所有打开的索引创建名称为**snapshot\_1**的快照，并保存到**my\_backup**仓库中。该命令会立刻返回，并在后台执行备份任务。如果您希望任务执行完成后再返回，可通过添加**wait\_for\_completion**实现。该参数会阻塞调用直到备份完成，如果是大型快照，需要很长时间才能返回。

    PUT _snapshot/my_backup/snapshot_1?wait_for_completion=true

**说明**

*   一个仓库可以包含多个快照，每个快照中可以包含所有、部分或单个索引的备份数据。
    
*   第一次创建快照时，系统会备份所有的数据，后续所有的快照仅备份已存快照和新快照之间的增量数据。随着快照的不断进行，备份也在增量的添加和删除。这意味着后续备份会相当快速，因为它们只传输很小的数据量。
    

## 为指定索引创建快照

系统默认会备份所有打开的索引。如果您在使用Kibana，并且考虑到磁盘空间大小因素，不需要把所有诊断相关的`.kibana`索引都备份起来，那么可以在创建快照时，指定需要备份的索引。

    PUT _snapshot/my_backup/snapshot_2
    {
        "indices": "index_1,index_2"
    }

以上命令只会备份名称为**index\_1**和**index\_2**的索引。

更多的备份功能说明可参见：[https://www.elastic.co/guide/en/elasticsearch/reference/7.10/snapshots-take-snapshot.html](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/snapshots-take-snapshot.html)

# 查看快照信息

## 查看所有快照信息

    GET _snapshot/my_backup/_all

## 根据快照名查看指定快照的信息

    GET _snapshot/my_backup/snapshot_1

## 使用\_status API查看指定快照状态信息

    GET _snapshot/my_backup/snapshot_1/_status

\_status API可以查看快照的详细信息。不仅包括快照的总体状况，也包括每个索引和每个分片的统计值。

# 删除快照

删除指定的快照。如果该快照正在进行，执行以下命令，系统会中断快照进程并删除仓库中创建到一半的快照。

    DELETE _snapshot/my_backup/snapshot_1

**警告**

删除快照请使用DELETE API，而不能使用其他机制删除（例如手动删除可能会造成备份严重损坏）。因为快照是增量的，很多快照可能依赖于之前的备份数据。DELETE API能够过滤出还在被其他快照使用的数据，只删除不再被使用的备份数据。

# 从快照恢复

对于在本地集群恢复，可以直接使用restore接口进行索引恢复，对于将一个集群的快照数据恢复到另一个集群，只需在另一个集群加载相同的OSS仓库即可，在新集群执行跟原集群创建OSS仓库一样的命令：

    PUT _snapshot/my_backup/
    {
        "type": "oss",
        "settings": {
            "endpoint": "http://oss-cn-hangzhou-internal.aliyuncs.com",
            "access_key_id": "xxxx",
            "secret_access_key": "xxxxxx",
            "bucket": "xxxxxx",
            "compress": true,
            "chunk_size": "500mb",
            "base_path": "snapshot/"
        }
    }

即可将一个集群的数据快照恢复到另一个集群。

## 恢复指定索引

如果您需要在不替换现有数据的前提下，恢复旧版本的数据来验证内容，或者进行其他处理，可恢复指定的索引，并重命名该索引。

    POST /_snapshot/my_backup/snapshot_1/_restore
    {
     "indices": "index_1", 
     "rename_pattern": "index_(.+)", 
     "rename_replacement": "restored_index_$1" 
    }

|  **参数**  |  **说明**  |
| --- | --- |
|  **indices**  |  只恢复**index\_1**索引，忽略快照中的其他索引。  |
|  **rename\_pattern**  |  查找正在恢复的索引，该索引名称需要与提供的模板匹配。  |
|  **rename\_replacement**  |  重命名查找到的索引。  |

### 恢复所有索引（除`**.**`开头的系统索引）

    POST _snapshot/my_backup/snapshot_1/_restore 
    {"indices":"*,-.monitoring*,-.security*,-.kibana*","ignore_unavailable":"true"}

### 恢复所有索引（包含`**.**`开头的系统索引）

    POST _snapshot/my_backup/snapshot_1/_restore

*   假设**snapshot\_1**中包含5个索引，那么这5个索引都会被恢复到集群中。
    
*   \_restore API会立刻返回，恢复进程会在后台进行。如果您希望调用阻塞直到恢复完成，可以添加**wait\_for\_completion**参数。
    

    POST _snapshot/my_backup/snapshot_1/_restore?wait_for_completion=true

# 查看快照恢复信息

您可以通过\_recovery API来监控快照恢复的状态、进度等信息。

## 查看快照中指定索引的恢复状态

    GET restored_index_1/_recovery

## 查看集群中的所有索引的恢复信息

**说明**

获取的恢复信息可能包含跟您的恢复进程无关的其他分片的恢复信息。

    GET /_recovery/

预期结果如下：

    {
       "restored_index_1" : {
         "shards" : [ {
           "id" : 0,
           "type" : "snapshot",
           "stage" : "index",
           "primary" : true,
           "start_time" : "2014-02-24T12:15:59.716",
           "stop_time" : 0,
           "total_time_in_millis" : 175576,
           "source" : {
             "repository" : "my_backup",
             "snapshot" : "snapshot_3",
             "index" : "restored_index_3"
           },
           "target" : {
             "id" : "ryqJ5lO5S4-lSFbGnt****",
             "hostname" : "my.fqdn",
             "ip" : "10.0.**.**",
             "name" : "my_es_node"
           },
           "index" : {
             "files" : {
               "total" : 73,
               "reused" : 0,
               "recovered" : 69,
               "percent" : "94.5%"
             },
             "bytes" : {
               "total" : 79063092,
               "reused" : 0,
               "recovered" : 68891939,
               "percent" : "87.1%"
             },
             "total_time_in_millis" : 0
           },
           "translog" : {
             "recovered" : 0,
             "total_time_in_millis" : 0
           },
           "start" : {
             "check_index_time" : 0,
             "total_time_in_millis" : 0
           }
         } ]
       }
    }

输出结果会展示所有恢复中的索引，并列出这些索引中的所有分片。同时每个分片中会展示启动和停止时间、持续时间、恢复百分比、传输字节数等统计值。部分参数说明如下。

|  **参数**  |  **说明**  |
| --- | --- |
|  **type**  |  恢复的类型。**snapshot**表示这个分片是在从一个快照恢复。  |
|  **source**  |  待恢复的快照和仓库。  |
|  **percent**  |  恢复的进度。**94.5%**表示对应分片已经恢复了94.5%的数据。  |

# 删除正在进行快照恢复的索引

通过**DELETE**命令删除正在恢复的索引，取消恢复操作。

    DELETE /restored_index_1

如果**restored\_index\_1**正在恢复中，以上删除命令会停止恢复，同时删除所有已经恢复到集群中的数据。

更完整的功能可参看文档：[https://www.elastic.co/guide/en/elasticsearch/reference/7.10/snapshot-restore.html](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/snapshot-restore.html)