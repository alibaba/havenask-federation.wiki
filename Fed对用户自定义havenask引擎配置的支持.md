## 简介

Havenask完整的引擎配置介绍文档可参见：[引擎配置介绍](https://havenask.net/#/doc/v1-1-0/sql/petool/config/engine-config)

使用创建索引的API无法支持Havenask更多高级配置，可以通过如下API设置完整的Havenask引擎配置。

## API 介绍

fed支持用户自定义havenask引擎配置来生成索引。

如：用户可以自定义[cluster配置](https://havenask.net/#/doc/v1-1-0/sql/petool/config/clusterconfig)、[schema配置](https://havenask.net/#/doc/v1-1-0/sql/petool/config/schemaconfig)、[data\_table配置](https://havenask.net/#/doc/v1-1-0/sql/petool/config/data_table)。

API总体上与elastic search创建索引的API类似，增加了"cluster"、"shcema"以及"data\_table"三个参数，用户传入json格式的havenask引擎配置即可。

示例定义（注：不支持同时配置schema参数和mappings参数，如配置了schema参数，则无需再配置mappings参数）:

    #API示例
    PUT /_havenask/create/${index_name}
    {
      "settings": {
        // settings配置
      },
      "mappings":{
        // mappings配置
      }
      "alias":{
        // alias配置
      },
      "cluster":{
        // cluster.json配置
      },
      "schema":{
        // schema.json配置
      },
      "data_table":{
        // data_table.json配置
      }
    }

具体示例1：

    #e.g. 配置cluster.json
    PUT /_havenask/create/test
    {
      "settings": {
        "number_of_shards": 1,
        "number_of_replicas": 0
      },
      "mappings": {
        "properties": {
          "foo":{
            "type": "text"
          }
        }
      },
      "cluster":{
      	"build_option_config":{
      		"async_build":true,
      		"async_queue_size":50000,
      		"document_filter":true,
      		"max_recover_time":30,
      		"sort_queue_mem":4096,
      		"sort_queue_size":10000000
      	}
      }
    }

具体示例2：

    #e.g. 配置cluster.json,schema.json以及data_table.json
    PUT /_havenask/create/test
    {
      "settings": {
        "number_of_shards": 1,
        "number_of_replicas": 0
      },
      "cluster":{
      	"build_option_config":{
      		"async_build":true,
      		"async_queue_size":50000,
      		"document_filter":true,
      		"max_recover_time":30,
      		"sort_queue_mem":4096,
      		"sort_queue_size":10000000
      	}
      },
      "schema":{
      	"fields":[{
      		"analyzer":"simple_analyzer",
      		"binary_field":false,
      		"field_name":"foo",
      		"field_type":"TEXT"
      	}],
      	"indexs":[{
      		"doc_payload_flag":1,
      		"index_fields":"foo",
      		"index_name":"foo",
      		"index_type":"TEXT",
      		"position_list_flag":1,
      		"position_payload_flag":1,
      		"term_frequency_flag":1
      	}],
      	"settings":{
      		"enable_all_text_field_meta":true
      	}
      },
      "data_table":{
      	"data_descriptions":[],
      	"processor_chain_config":[
      		{
      			"clusters":[
      				"test"
      			],
      			"document_processor_chain":[
      				{
      					"class_name":"TokenizeDocumentProcessor",
      					"module_name":"",
      					"parameters":{}
      				}
      			],
      			"modules":[]
      		}
      	],
      	"processor_config":{
      		"processor_queue_size":2000,
      		"processor_thread_num":30
      	},
      	"processor_rule_config":{
      		"parallel_num":1,
      		"partition_count":1
      	}
      }
    }

## API 参数说明

|  参数 |  说明 |
| --- | --- |
|  settings  |  同es创建索引的settings配置  |
| mapping | 同es创建索引的mapping配置 |
|  alias  |  同es创建索引的alias配置  |
|  cluster  |  havenask的cluster配置，具体见[cluster配置](https://havenask.net/#/doc/v1-1-0/sql/petool/config/clusterconfig)  |
|  schema  |  havenask的schema配置，具体见[schema配置](https://havenask.net/#/doc/v1-1-0/sql/petool/config/schemaconfig)  |
|  data\_table  |  havenask的data\_table配置，具体见[data\_table配置](https://havenask.net/#/doc/v1-1-0/sql/petool/config/data_table)  |

## API 返回格式

调用该API创建索引，返回值同创建索引的API返回值，示例如下:

    {
      "acknowledged" : true,
      "shards_acknowledged" : true,
      "index" : "${index_name}"
    }

## 查看设置内容

通过如下命令，可以查看到设置的cluster、schema、data\_table参数内容：

    GET /${index_name}/_settings?flat_settings

## 注意事项

自定义的参数如果设置异常，会导致索引无法正常创建成功，出现索引RED的情况，需要结合searcher、qrs日志进一步确认错误原因。

### cluster：

具体的参数配置信息见：[cluster配置](https://havenask.net/#/doc/v1-1-0/sql/petool/config/clusterconfig)

#### 参数校验：

对于cluster.json，fed会对一些必须参数做校验,这些参数是使用fed创建索引的固定参数，如果用户配置了这些参数且有误，fed会抛出异常。建议用户不要配置这些参数，fed会自行配置。

这些参数如下:

    {
    	"cluster_config":{
    		"cluster_name":"${index}",
    		"builder_rule_config":{
    			"partition_count":${number_of_shards}
    		},
            "hash_mode":{
    			"hash_function":"HASH"
    		},
    		"table_name":"${index}"
    	},
    	"direct_write":true,
    	"wal_config":{
    		"sink":{
    			"queue_name":"${index}"
    		},
    		"strategy":"queue"
    	}
    }

对这些参数的详细说明:

##### cluster\_config

*   "cluster\_name"：值必须与索引名相同；
    
*   "table\_name"：值必须与索引名相同；
    
*   "hash\_mode"：
    
    *   "hash\_function"：值必须为"HASH"
        
*   "builder\_rule\_config"：
    
    *   "partition\_count"：值必须与"settings"中的"number\_of\_shards"值相同；
        

##### direct\_write

*   "direct\_write"：值必须为true；
    

##### "wal\_config"

*   "sink"：
    
    *   "queue\_name"：值必须与索引名相同；
        
*   "strategy"：值必须为"queue"
    

#### 设置默认值：

fed在settings中新增了一些配置如下并为其设置了默认值，因此，如果用户没有配置这些参数，fed会将这些参数的默认值写入到schema中，这些参数如下：

|  settings中参数名  |  schema.json中参数名（以'.'分隔层次）  |  默认值  |
| --- | --- | --- |
|  "index.havenask.build\_config.max\_doc\_count"  |  "online\_index\_config.build\_config.max\_doc\_count"  |  10000  |
|  "index.havenask.wal\_config.sink.queue\_size"  |  "wal\_config.sink.queue\_size"  |  5000  |
|  ""index.havenask.hash\_mode.hash\_field""  |  "cluster\_config.hash\_mode.hash\_field"  |  "\_id"  |

#### 示例：

下面展示创建一个索引名为test，没有定义filed（对于es来说，即mapping为空）的索引时，fed生成的cluster.json文件，我们通过这个具体的例子展示fed对用户传入的cluster做了哪些额外的校验与默认值配置。

    {
    	"cluster_config":{
      		"cluster_name":"test",
    		"builder_rule_config":{
    			"partition_count":1
    		},
    		"hash_mode":{
    			"hash_field":"_id",
    			"hash_function":"HASH"
    		},
    		"table_name":"test"
    	},
    	"direct_write":true,
    	"online_index_config":{
    		"build_config":{
    			"max_doc_count":10000
    		}
    	},
    	"wal_config":{
    		"sink":{
    			"queue_name":"test",
    			"queue_size":"5000"
    		},
    		"strategy":"queue"
    	}
    }

### schema：

#### 参数校验：

*   配置中的"table\_name"值必须与索引名相同；
    

#### 注意事项：

*   目前不支持同时配置schema和mappings参数，如果同时配置这两个参数，fed会抛出异常提示，用户只配置其中一个参数即可。
    
*   用户配置schema后，fed会在用户配置的schema中配置es相关的内容（\_seq\_no, \_id, \_version, \_primary\_term, \_routing, \_source等）。

*   如果需要配置多值，需要将`multi_value`的值配置为`true`,并将`separator`的值配置为`,`(注:如果需要使用多值，separator必须配置为`,`),示例如下：

```
# 创建带多值字段的索引
PUT /_havenask/create/havenask_schema_test
{
  "settings": {
    "index.engine":"havenask",
    "number_of_shards": 1,
    "number_of_replicas": 0
  },
  "schema":{
  	"attributes":["score"],
  	"fields":[{
  	    "binary_field":false,
  	    "field_name":"score",
  	    "field_type":"INTEGER",
  	    "multi_value": true, 
  	    "separator": ","
  	}],
  	"indexs":[{
  		"index_fields":"score",
  		"index_name":"score",
  		"index_type":"NUMBER"
  	}],
  	"table_name":"havenask_schema_test",
  	"table_type":"normal"
  }
}

# 写入数据
POST havenask_schema_test/_doc
{
  "score":[1,2,3]
}

# 查询
GET havenask_schema_test/_search
{
  "query":{
    "match":{
      "score":1
    }
  }
}

GET havenask_schema_test/_search
{
  "query":{
    "match":{
      "score":2
    }
  }
}

GET havenask_schema_test/_search
{
  "query":{
    "match":{
      "score":3
    }
  }
}
```

#### fed相关schema介绍：

以下展示fed配置的与es相关的内容，fed会将这些参数与用户配置的schema做合并生成最终的schema，用户只需关注自己的schema即可。

    {
        "settings":{
            "enable_all_text_field_meta":true
        },
        "summarys":{
            "compress":true,
            "summary_fields":[
                "_routing",
                "_source",
                "_id"
            ]
        },
        "indexs":[
            {
                "index_fields":"_routing",
                "index_name":"_routing",
                "index_type":"STRING"
            },
            {
                "index_fields":"_seq_no",
                "index_name":"_seq_no",
                "index_type":"NUMBER"
            },
            {
                "has_primary_key_attribute":true,
                "index_fields":"_id",
                "is_primary_key_sorted":false,
                "index_name":"_id",
                "index_type":"PRIMARYKEY64"
            }
        ],
        "attributes":[
            "_seq_no",
            "_id",
            "_version",
            "_primary_term"
        ],
        "fields":[
            {
                "binary_field":false,
                "field_type":"STRING",
                "field_name":"_routing"
            },
            {
                "binary_field":false,
                "field_type":"INT64",
                "field_name":"_seq_no"
            },
            {
                "binary_field":false,
                "field_type":"STRING",
                "field_name":"_source"
            },
            {
                "binary_field":false,
                "field_type":"STRING",
                "field_name":"_id"
            },
            {
                "binary_field":false,
                "field_type":"INT64",
                "field_name":"_version"
            },
            {
                "binary_field":false,
                "field_type":"INT64",
                "field_name":"_primary_term"
            }
        ],
        "table_name":"test",
        "table_type":"normal"
    }

### data\_table：

#### 参数校验：

*   配置中的"processor\_chain\_config"下的"clusters"的值必须包含索引名；
    

#### 注意事项：

*   如果用户没有配置`processor_chain_config`，fed会配置一个最基本的`TokenizeDocumentProcessor`（具体可见下面的示例）。
    
*   如果用户需要，可以自行修改配置。注意，如果用户自行配置`processor_chain_config`那么需要完整地配置`processor_chain_config`的所有值，即需要用户配置`"clusters"`, `"document_processor_chain"`以及`"modules"`。
    

#### 示例：

fed配置的默认data\_table.json如下：

由于`processor_config`以及`processor_rule_config`中的参数必须设置，因此fed默认配置了参数值如下，用户可以自行更改。

    {
    	"data_descriptions":[],
    	"processor_chain_config":[
    		{
    			"clusters":[
    				"test"
    			],
    			"document_processor_chain":[
    				{
    					"class_name":"TokenizeDocumentProcessor",
    					"module_name":"",
    					"parameters":{}
    				}
    			],
    			"modules":[]
    		}
    	],
    	"processor_config":{
    		"processor_queue_size":2000,
    		"processor_thread_num":30
    	},
    	"processor_rule_config":{
    		"parallel_num":1,
    		"partition_count":1
    	}
    }