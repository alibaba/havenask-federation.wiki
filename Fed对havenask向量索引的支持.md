## 简介
havenask向量索引功能介绍文档：[向量索引](https://havenask.net/#/doc/v1-1-0/sql/indexes/vector)

fed的向量字段类型使用兼容ES的方式
* 向量字段类型使用参见：
[https://www.elastic.co/guide/en/elasticsearch/reference/current/dense-vector.html](https://www.elastic.co/guide/en/elasticsearch/reference/current/dense-vector.html)
* 向量查询使用参见：[https://www.elastic.co/guide/en/elasticsearch/reference/current/knn-search.html](https://www.elastic.co/guide/en/elasticsearch/reference/current/knn-search.html)

### 使用示例：
```
# 创建索引
PUT image_index
{
  "settings": {
    "index.engine": "havenask",
    "number_of_replicas": 0
  },
  "mappings": {
    "properties": {
      "image_vector": {
        "type": "vector",
        "dims": 3,
        "similarity": "l2_norm"
      },
      "title_vector": {
        "type": "vector",
        "dims": 5,
        "similarity": "l2_norm"
      },
      "title": {
        "type": "text"
      },
      "file_type": {
        "type": "keyword"
      }
    }
  }
}

#写入数据
POST image_index/_bulk
{ "index": { "_id": "1" } }
{ "image_vector": [1, 5, -20], "title_vector": [12, 50, -10, 0, 1], "title": "moose family", "file_type": "jpg" }
{ "index": { "_id": "2" } }
{ "image_vector": [42, 8, -15], "title_vector": [25, 1, 4, -12, 2], "title": "alpine lake", "file_type": "png" }
{ "index": { "_id": "3" } }
{ "image_vector": [15, 11, 23], "title_vector": [1, 5, 25, 50, 20], "title": "full moon", "file_type": "jpg" }

#查询数据
POST image_index/_search
{
  "knn": {
    "field": "image_vector",
    "query_vector": [-5, 9, -12],
    "k": 10,
    "num_candidates": 100
  },
  "fields": [ "title", "file_type" ]
}
```
### 使用knn filter进行带过滤条件的向量检索
fed目前支持使用knn filter来按照过滤条件进行向量检索
示例如下：
```
# 创建索引
PUT image_index
{
  "settings": {
    "index.engine": "havenask",
    "number_of_replicas": 0
  },
  "mappings": {
    "properties": {
      "image_vector": {
        "type": "vector",
        "dims": 3,
        "similarity": "l2_norm"
      },
      "title_vector": {
        "type": "vector",
        "dims": 5,
        "similarity": "l2_norm"
      },
      "title": {
        "type": "keyword"
      },
      "file_type": {
        "type": "keyword"
      }
    }
  }
}

#写入数据
POST image_index/_bulk
{ "index": { "_id": "1" } }
{ "image_vector": [1, 5, -20], "title_vector": [12, 50, -10, 0, 1], "title": "moose family", "file_type": "jpg" }
{ "index": { "_id": "2" } }
{ "image_vector": [42, 8, -15], "title_vector": [25, 1, 4, -12, 2], "title": "alpine lake", "file_type": "png" }
{ "index": { "_id": "3" } }
{ "image_vector": [15, 11, 23], "title_vector": [1, 5, 25, 50, 20], "title": "green tree", "file_type": "jpg" }
{ "index": { "_id": "4" } }
{ "image_vector": [-5, 9, -12], "title_vector": [1, 5, 25, 50, 20], "title": "full moon", "file_type": "png" }
{ "index": { "_id": "5" } }
{ "image_vector": [11, 9, 27], "title_vector": [1, 5, 25, 50, 20], "title": "full moon", "file_type": "jpg" }
{ "index": { "_id": "6" } }
{ "image_vector": [-4, 8, -11], "title_vector": [1, 5, 25, 50, 20], "title": "full moon", "file_type": "jpg" }
{ "index": { "_id": "7" } }
{ "image_vector": [-1, 27, -18], "title_vector": [1, 5, 25, 50, 20], "title": "full moon", "file_type": "png" }
{ "index": { "_id": "8" } }
{ "image_vector": [-17, -11, 25], "title_vector": [1, 5, 25, 50, 20], "title": "full moon", "file_type": "jpg" }
{ "index": { "_id": "9" } }
{ "image_vector": [-7, -7, -7], "title_vector": [1, 5, 25, 50, 20], "title": "full moon", "file_type": "png" }
{ "index": { "_id": "10" } }
{ "image_vector": [31, 0, 21], "title_vector": [1, 5, 25, 50, 20], "title": "full moon", "file_type": "jpg" }

# 使用knn filter带过滤条件召回数据
GET image_index/_search
{
  "knn": {
    "field": "image_vector",
    "query_vector": [-5, 9, -12],
    "k": 10,
    "num_candidates": 100,
    "filter":[
      {
        "term": {
          "file_type": "png"
        }
      }
    ]
  },
  "size":10
}
```

### 带过滤条件的向量索引（使用sql语句进行查询）
引入过滤条件的目的是为了支持按照过滤条件进行向量检索，比如一个图片有不同的类别，如果不指定过滤条件构建向量索引，只是对检索出来的向量进行过滤很可能会出现无结果的情况。查询时需要指定待检索的过滤条件。

如果想要使用带过滤条件的向量索引，只需要为category参数配置想要指定的过滤条件字段即可。


注：

如果向量索引类型为l2_norm，则打分公式为`((1/(1+vector_score('image_vector')))) as _score`，

如果向量索引类型为dot_product，则打分公式为`(((1+vector_score('image_vector'))/2)) as _score`，

具体可以参考文档 https://www.elastic.co/guide/en/elasticsearch/reference/8.10/dense-vector.html#dense-vector-similarity 中similarity部分的说明
#### 使用示例
```
# 创建索引
PUT image_index_category
{
  "settings": {
    "index.engine": "havenask",
    "number_of_replicas": 0
  },
  "mappings": {
    "properties": {
      "image_vector": {
        "type": "vector",
        "dims": 3,
        "similarity": "l2_norm",
        "category": "file_type"
      },
      "title_vector": {
        "type": "vector",
        "dims": 5,
        "similarity": "l2_norm"
      },
      "title": {
        "type": "text"
      },
      "file_type": {
        "type": "keyword"
      }
    }
  }
}

# 写入数据
POST image_index_category/_bulk
{ "index": { "_id": "1" } }
{ "image_vector": [1, 5, -20], "title_vector": [12, 50, -10, 0, 1], "title": "moose family", "file_type": "jpg"}
{ "index": { "_id": "2" } }
{ "image_vector": [42, 8, -15], "title_vector": [25, 1, 4, -12, 2], "title": "alpine lake", "file_type": "png" }
{ "index": { "_id": "3" } }
{ "image_vector": [15, 11, 23], "title_vector": [1, 5, 25, 50, 20], "title": "full moon", "file_type": "BMP" }

# 查询数据
# 目前仅支持使用sql查询
# 注：带过滤条件的情况下，参数值中需要指定过滤条件的值以及要查询的向量，过滤条件和向量之间使用'#'分隔，多个过滤条件之间使用逗号分隔，多个向量之间以分号分隔。

# 单个过滤条件的查询语句，查询file_type为jpg的向量
GET /_havenask/sql
{
  "query":"select _id, file_type, ((1/(1+vector_score('image_vector')))) as _score from `image_index_category` where MATCHINDEX('image_vector', 'jpg#-5.0,9.0,-12.0&n=10') order by _score desc limit 10 offset 0"
}

# 多个过滤条件的查询语句，同时查询file_type为jpg和png的向量
GET /_havenask/sql
{
  "query":"select _id, file_type, ((1/(1+vector_score('image_vector')))) as _score from `image_index_category` where MATCHINDEX('image_vector', 'jpg,png#-5.0,9.0,-12.0&n=10') order by _score desc limit 10 offset 0"
}
```

### fed对向量filter能力的支持（使用sql语句进行查询）
fed的带过滤条件的向量索引仅支持配置一个过滤条件，如果需要关联多个过滤条件，通过在查询时指定hint来实现，使用filter来过滤。

使用filter进行过滤时，只需要创建普通的向量索引即可。

hint格式为：
`/*+ SCAN_ATTR(forbidIndex='${field_name1},${field_name2}')*/`，field_name为过滤条件需要设置的过滤条件


注：

如果向量索引类型为l2_norm，则打分公式为`((1/(1+vector_score('image_vector')))) as _score`，

如果向量索引类型为dot_product，则打分公式为`(((1+vector_score('image_vector'))/2)) as _score`，

具体可以参考文档 https://www.elastic.co/guide/en/elasticsearch/reference/8.10/dense-vector.html#dense-vector-similarity 中similarity部分的说明

示例如下：
```
# 创建索引
PUT image_index
{
  "settings": {
    "index.engine": "havenask",
    "number_of_replicas": 0
  },
  "mappings": {
    "properties": {
      "image_vector": {
        "type": "vector",
        "dims": 3,
        "similarity": "l2_norm"
      },
      "title_vector": {
        "type": "vector",
        "dims": 5,
        "similarity": "l2_norm"
      },
      "title": {
        "type": "keyword"
      },
      "file_type": {
        "type": "keyword"
      }
    }
  }
}

#写入数据
POST image_index/_bulk
{ "index": { "_id": "1" } }
{ "image_vector": [1, 5, -20], "title_vector": [12, 50, -10, 0, 1], "title": "moose family", "file_type": "jpg" }
{ "index": { "_id": "2" } }
{ "image_vector": [42, 8, -15], "title_vector": [25, 1, 4, -12, 2], "title": "alpine lake", "file_type": "png" }
{ "index": { "_id": "3" } }
{ "image_vector": [15, 11, 23], "title_vector": [1, 5, 25, 50, 20], "title": "green tree", "file_type": "jpg" }
{ "index": { "_id": "4" } }
{ "image_vector": [-5, 9, -12], "title_vector": [1, 5, 25, 50, 20], "title": "full moon", "file_type": "png" }
{ "index": { "_id": "5" } }
{ "image_vector": [11, 9, 27], "title_vector": [1, 5, 25, 50, 20], "title": "full moon", "file_type": "jpg" }
{ "index": { "_id": "6" } }
{ "image_vector": [-4, 8, -11], "title_vector": [1, 5, 25, 50, 20], "title": "full moon", "file_type": "jpg" }
{ "index": { "_id": "7" } }
{ "image_vector": [-1, 27, -18], "title_vector": [1, 5, 25, 50, 20], "title": "full moon", "file_type": "png" }
{ "index": { "_id": "8" } }
{ "image_vector": [-17, -11, 25], "title_vector": [1, 5, 25, 50, 20], "title": "full moon", "file_type": "jpg" }
{ "index": { "_id": "9" } }
{ "image_vector": [-7, -7, -7], "title_vector": [1, 5, 25, 50, 20], "title": "full moon", "file_type": "png" }
{ "index": { "_id": "10" } }
{ "image_vector": [31, 0, 21], "title_vector": [1, 5, 25, 50, 20], "title": "full moon", "file_type": "jpg" }

# 希望召回title='full moon'且file_type='jgp'的前3条数据
# 不带过滤条件的情况，只能召回1条数据
GET /_havenask/sql
{
  "query":"select _id, title, file_type, ((1/(1+vector_score('image_vector')))) as _score from `image_index` where title='full moon' and file_type='jpg' and MATCHINDEX('image_vector','-5.0,9.0,-12.0&n=3') order by _score desc limit 20 offset 0"
}

# 带上两个过滤条件，召回期望的3条数据
GET /_havenask/sql
{
  "query":"select /*+ SCAN_ATTR(forbidIndex='title,file_type')*/ _id, title, file_type, ((1/(1+vector_score('image_vector')))) as _score from `image_index` where title='full moon' and file_type='jpg' and MATCHINDEX('image_vector','-5.0,9.0,-12.0&n=3') order by _score desc limit 20 offset 0"
}
```

### 参数说明：
ES只支持hnsw算法，而havenask支持更多能力，所以在兼容ES配置字段的情况下，fed扩展了更多字段来支持havenask向量索引的完整能力。
vector支持以下参数：

| 参数名称 | 是否必须 | 字段类型 | 默认值 | 参数说明 | havenask对应字段 |
| --- | --- | --- | --- | --- | --- |
| type | 是 | String | | 向量索引type设置为vector | 
| dims | 是 | Integer | | 向量的维度 | dimension |
| similarity | 否 | String | l2_norm | 向量相似度参数。<br>支持l2_norm（欧式距离）、dot_product（内积）,默认为l2_norm | distance_type |
| category | 否 | String | | 向量的过滤条件，不配置则默认为不带过滤条件的向量。配置的过滤条件必须是mapping中定义的字段,且类型必须是keyword或者整型（long、integer、short、byte）。 |  |
| index_options | 否 | Map | | 向量索引的自定义参数<br>不配置index_options参数时，默认使用hnsw算法| 

#### Valid values for similarity
```shell
l2_norm(欧式距离)
	基于欧氏距离来计算向量间的相似度。doc的_socre值基于以下公式计算
	_score = 1/(1 + l2_norm(query, vector)^2)
	欧氏距离计算两点之间的直线距离，距离值越小越相似

dot_product(内积)
	计算两个向量间的内积。
	注意，如果选择了该选项，则所有的向量都必须被归一化为单位向量，包括写入以及查询的向量。
	doc的_score由以下公式计算
	_score = (1 + dot_product(query, vector)) / 2
	内积距离计算的是两个向量在方向上的差距，夹角越小越相似，因此内积越大越相似。
	内积更适合计算向量的方向而不是大小，通常用于推荐场景。
```
## 配置index_options
### 使用示例
```
PUT vector_index
{
  "settings": {
    "index.engine": "havenask"
  },
  "mappings": {
    "properties": {
      "vector_field": {
        "type": "vector",
        "dims": 128,
        "index_options":{
          "type":"qc",
          "embedding_delimiter": ",",
          "enable_recall_report": "true",
          "min_scan_doc_cnt":"20000",
          "linear_build_threshold": "10000",
          "build_index_params": {},
          "search_index_params": {
          	"proxima.qc.searcher.scan_ratio":0.10
          }
        }
      }
    }
  }
}
```
### index_options参数说明
| 参数名称 | 是否必须 | 字段类型 | 默认值 | 参数说明 |
| --- | --- | --- | --- | --- |
| type | 是 | String | hnsw | 向量索引类型，包括hnsw、linear、qc，<br>设置index_options则必须设置此项。|
| embedding_delimiter | 否 | String | , | 向量分隔符，默认是"," |
| major_order | 否 | String | row | 数据存储方式，目前支持如下两种<br>* col （按列存, 对dimension有要求，必须是2的幂次方, 性能更优）<br>* row（按行存，默认使用）|
| ignore_invalid_doc | 否 | Boolean | true | 是否忽略有问题的向量数据，true忽略异常数据，false不忽略。<br>忽略异常数据时，异常数据的其他字段可以正常检索，只是无法通过向量索引进行召回。 |
| enable_recall_report | 否 | Boolean | false | 是否开启召回率指标汇报 |
| is_embedding_saved | 否 | Boolean | false | 是否保存原始向量,默认关闭。<br>如果开启INT8/FP16量化且开启实时检索，务必开启该选项，否则会导致批次增量构建失败 |
| min_scan_doc_cnt | 否 | Integer | 10000 | 召回候选集的个数最小值,默认是10000。<br>和proxima.qc.searcher.scan_ratio的概念类似。两者都配置的情况下，取两者的最大值.<br>scan_ratio&min_scan_doc_cnt不是越大越好，太大的话，会极大影响性能&延迟。<br>一般而言, 若召回topk个向量，min_scan_doc_cnt的建议大小为max(10000, 100 * topk)，scan_ratio为max(10000, 100 * topk)/total_doc_cnt, 具体的还得结合数据规模、召回率以及性能等参数。<br>之所以存在两个类似参数，主要是由于实时以及多类目场景下的需求。一般用户只需要配置scan_ratio即可<br>proxima.qc.searcher.scan_ratio参数详情见qc索引search_index_params参数。
| linear_build_threshold | 否 | Integer | 10000 | 线性构建的阈值，若文档数量低于该阈值，则会使用线性构建。<br>默认是10000，用线性构建可以保证召回结果无损, 但是若数据规模较大时，性能极差。 |
| rt_index_params | 否 | Map | 无 | 实时索引参数，当enable_rt_build为true时生效，具体见下文rt_index_params参数。 |
| build_index_params | 否 | Map | 无 | 索引构建参数，与index_options设置的type类型相关，具体见下文各索引的build_index_params参数。 |
| search_index_params | 否 | Map | 无 | 索引检索参数，与index_options设置的type类型相关，具体见下文各索引的search_index_params参数。 |

### 参数模板
用户可以根据实际需求自行调整部分参数

- FP32
```json
"vector_field": {
  "type": "vector",
  "dims": 128,
  "similarity":"dot_product",
  "index_options":{
    "type":"qc",
    "enable_recall_report": "true",
    "min_scan_doc_cnt":"10000",
    "linear_build_threshold": "10000",
    "build_index_params": {},
    "search_index_params": {
      "proxima.qc.searcher.scan_ratio":0.05
    }
  }
}
```

- INT8量化
```json
"vector_field": {
  "type": "vector",
  "dims": 128,
  "similarity":"dot_product",
  "index_options":{
    "type":"qc",
    "enable_recall_report": "true",
    "min_scan_doc_cnt":"10000",
    "linear_build_threshold": "10000",
    "build_index_params": {
      "proxima.qc.builder.quantize_by_centroid":true,
      "proxima.qc.builder.quantizer_class":"Int8QuantizerConverter"
    },
    "search_index_params": {
      "proxima.qc.searcher.scan_ratio":0.05
    }
  }
}
```

### 实时索引参数
实时索引参数，当enable_rt_build为true时生效。
| **参数名** | **类型** | **默认值** | **说明** |
| --- | --- | --- | --- |
| proxima.oswg.streamer.segment_size | Integer | 2 * 1024 * 1024(2Mb) | 当向量配置了带过滤字段时建议配置：{ "proxima.oswg.streamer.segment_size": 2048}，防止实时内存过大。 |

### hnsw索引
HNSW是Hierarchical Navigable Small World的简称，是一种基于分层小世界图检索算法的向量索引。HNSW与QC相比，不需要经过多次调参即可获得比较好的召回率和查询性能。但是HNSW的索引大小要远大于Qc，内存的开销也远大于Qc。HNSW索引需要将type参数设置为hnsw。
#### hnsw索引build_index_params参数
| **参数名** | **类型** | **默认值** | **说明** |
| --- | --- | --- | --- |
| proxima.hnsw.builder.max_neighbor_count | Integer | 100 | 指定图中节点最大邻居数。该值越大，代表图的连通性越好，相应的构图成本和索引size也会增加。一般不超过特征维度。最大为65535个。 |
| proxima.hnsw.builder.efconstruction | Integer | 500 | 指控制图构建过程中近邻扫描区域大小，该值越大，离线构图质量越好，索引构建越慢。 |
| proxima.hnsw.builder.thread_count | Integer | 0 | 构建时开启线程数量，设置为0时为cpu核数 |

#### hnsw索引search_index_params参数
| **参数名** | **类型** | **默认值** | **说明** |
| --- | --- | --- | --- |
| proxima.hnsw.searcher.ef | Integer | 500 | 用于控制在线检索时考察的子图范围大小。该值越大，召回越高，性能越差，建议取值[100,1000]。 |

### linear索引
线性扫描算法（Linear Scan Algorithm），也称为暴力搜索算法（Brute Force Search Algorithm）。它是一种简单直接的向量检索方法，适用于小规模数据集和简单的相似度度量。线性扫描算法的基本思想是逐个比较查询向量与数据库中的每个向量，然后根据相似度度量方法计算它们之间的相似度，并返回最相似的向量作为检索结果。用线性构建可以保证召回结果无损。但该算法的计算复杂度较高，在数据规模较大时，性能极差。
#### linear索引build_index_params参数
| **参数名** | **类型** | **默认值** | **说明** |
| --- | --- | --- | --- |
| proxima.linear.builder.column_major_order | String | false | 构建的时候特征用行排（false）/列排（true） |

#### linear索引search_index_params参数
无
### qc索引
QC(Quantized Clustering)是Proxima开发的基于kmeans聚类的向量检索算法。先利用向量文档聚类n个中心点，并将每个文档归属到离其最近的中心点下，进而构建出n个倒排链。n个中心点及其对应的倒排链就是QC索引的主要内容。检索时，请求先和部分中心点进行距离计算，并从中挑选距离最近的多个中心点，接着，请求和中心点对应倒排链下的文档进行距离计算，最终返回距离最近的topk个文档结果。
<br>特别的, QC支持了数值fp16/int8量化功能，可以减少索引大小、提升检索性能。但是，对召回效果可能有损。用户可以根据业务需要，权衡是否需要配置。
<br>QC算法适用实时数据场景，亦或者有GPU资源，且对延迟要求较高的场景。
#### qc索引build_index_params参数
| **参数名** | **类型** | **默认值** | **说明** |
| --- | --- | --- | --- |
| proxima.qc.builder.train_sample_count | Integer | 0 | 指定训练数据量，如果为0则使用全部数据 |
| proxima.qc.builder.thread_count | Integer | 0 | 构建时开启线程数量，设置为0时为cpu核数 |
| proxima.qc.builder.centroid_count | String | 可选 | 聚类中心点参数，支持层次聚类。层之间用“*”分隔。<br>一层聚类示例：1000<br>两层示例：100\*100<br>如果使用两层中心点，一般第一次中心点数量比第二层多，效果更好。经验值是第一层是第二层10倍。<br>未配置时，系统会自动推导出合适的中心点个数，建议由系统自动推导。 |
| proxima.qc.builder.cluster_auto_tuning | Boolean | false | 指定是否开启中心点数目自适应 |
| proxima.qc.builder.optimizer_class | String | HcBuilder | 针对中心点部分的优化器，用于提升分类时的精度，后续在线候选中心点部分的查询均基于此方法进行。比如此处配置了HcBuilder，在线部分候选中心点查询时会用HcSearcher来进行查询，目前该参数可选择HcBuilder、HnswBuilder、SsgBuilder和LinearBuilder等方法 |
| proxima.qc.builder.optimizer_params | Map | - | optimize方法对应的构建和检索参数。<br>比如optimizer配置了Hnswbuilder，那么该处参数可配置为:<br>proxima.hnsw.builder.max_neighbor_count: 100,proxima.hnsw.searcher.max_scan_ratio: 0.1 |
| proxima.qc.builder.quantizer_class | String | - | 配置量化器，默认不使用量化器。<br>可选有 Int8QuantizerConverter, HalfFloatConverter, DoubleBitConverter。一般配置量化器可提升性能，减少索引大小，召回视情况有所损失 |
| proxima.qc.builder.quantize_by_centroid | Boolean | False | 使用proxima.qc.builder.quantizer_class时，是否按中心点进行量化。<br>目前仅支持 proxima.qc.builder.quantizer_class 为 Int8QuantizerConverter 的情况 |
| proxima.qc.builder.store_original_features | Boolean | False | 是否保留原始特征。<br>使用proxima.qc.builder.quantizer_class 时，IndexProvider 获取的特征是量化后的，需要开始此选项，才能获取原始特征 |
| proxima.qc.builder.train_sample_ratio | Float | 1 | 每个segment聚类文档的比例，取train_sample_ratio比例的文档与train_sample_count取最大值为聚类的文档数 |

#### qc索引search_index_params参数
| **参数名** | **类型** | **默认值** | **说明** |
| --- | --- | --- | --- |
| proxima.qc.searcher.scan_ratio | Float | 0.01 | 用于计算max_scan_num数量，总doc数量\*scan_ratio |
| proxima.qc.searcher.optimizer_params | Map | - | 指定Build时指定的optimizer对应的在线检索参数，比如离线构建时的optimizer指定为HnswBuilder，那么此处可指定HnswSearcher对应的检索参数：proxima.hnsw.searcher.max_scan_ratio: 0.1 |
| proxima.qc.searcher.brute_force_threshold | Integer | 1000 | 如果总doc数少于此值，则走线性检索 |

