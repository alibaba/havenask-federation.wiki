havenask内置了jieba分析器、简单分析器以及单字分析器，本文介绍如何在fed上使用这些分析器。

# jieba分析器(jieba\_analyzer)

*   Jieba分析器（jieba\_analyzer）基于开源的jieba分词器实现，在创建索引时将对应字段的analyzer指定为jieba\_analyzer； 
    
*   注意事项：该分析器只适用于TEXT类型字段；
    

### 示例：

    # 创建索引并配置jieba分析器
    PUT jieba_test
    {
      "settings": {
        "index.engine":"havenask",
        "number_of_replicas": 0
      },
      "mappings": {
        "properties": {
          "foo":{
            "type":"text",
            "analyzer": "jieba_analyzer"
          }
        }
      }
    }
    
    # 写入数据
    PUT jieba_test/_doc/1
    {
      "foo":"你好世界"
    }
    
    # 查询数据
    GET jieba_test/_search
    {
      "query":{
        "match":{
          "foo":"世界"
        }
      }
    }
    
    # SQL查询
    GET _havenask/sql
    {
      "query":"select _id, bm25_score() as _score from `jieba_test` where MATCHINDEX('foo', '你好世界', 'default_op:OR') order by _score desc limit 10 offset 0"
    }

想要查看jieba分析器的分析结果，可以在对应的sql查询语句后面添加来查看分析器的分析结果：

    GET _havenask/sql?trace=DEBUG
    {
      "query":"select _id, bm25_score() as _score from `jieba_test` where MATCHINDEX('foo', '你好世界', 'default_op:OR') order by _score desc limit 10 offset 0"
    }

可以在TRACE INFO中看到如下的内容，即jieba分析器将"你好世界"tokenize为"你好"、"世界":

    [8dc7c65-7584-c7ed8904] [2024-03-11 14:20:29.423897] [DEBUG] [1851412,aios/sql/ops/scan/udf_to_query/UdfToQuery.cpp -- tokenizeQuery(0x7f44f374ec00):151] [node graph 1 scan_iterator_creator_r@kernel_0 kernel navi.r_create] [before tokenize query:TermQuery$1:[Term:[foo||你好世界|100|]]] []
    [8dc7c65-7584-c7ed8904] [2024-03-11 14:20:29.423932] [DEBUG] [1851412,aios/sql/ops/scan/udf_to_query/UdfToQuery.cpp -- tokenizeQuery(0x7f44f374ec00):162] [node graph 1 scan_iterator_creator_r@kernel_0 kernel navi.r_create] [after tokenized query:OrQuery:[TermQuery$1:[Term:[foo||你好|100|]], TermQuery$1:[Term:[foo||世界|100|]], ]] []

# 单字分析器(singlews\_analyzer)

单字分析器按照单字/单词分词，适合非语义的中文搜索场景。

注意事项：

*   该分析器只适用于TEXT类型字段，在创建索引时将对应字段的analyzer指定为；
    
*   该分析器不支持分词干预。
    

### 示例：

    # 创建索引并配置单字分析器
    PUT singlews_test
    {
      "settings": {
        "index.engine":"havenask",
        "number_of_shards": 1, 
        "number_of_replicas": 0
      },
      "mappings": {
        "properties": {
          "foo":{
            "type":"text",
            "analyzer": "singlews_analyzer"
          }
        }
      }
    }
    
    # 写入数据
    PUT singlews_test/_doc/1
    {
      "foo":"你好世界"
    }
    # 查询数据
    GET singlews_test/_search
    {
      "query":{
        "match":{
          "foo":"你好"
        }
      }
    }
    
    # SQL查询
    GET _havenask/sql?query=select _id, bm25_score() as _score from `singlews_test` where MATCHINDEX('foo', '你好世界', 'default_op:OR') order by _score desc limit 10 offset 0

查看单字分析器的分析结果：

    GET _havenask/sql?query=select _id, bm25_score() as _score from `singlews_test` where MATCHINDEX('foo', '你好世界', 'default_op:OR') order by _score desc limit 10 offset 0&trace=DEBUG

可以在TRACE INFO中看到如下的内容，即单字分析器将"你好世界"tokenize为"你"、"好"、"世"、"界":

    [8dc7c65-7645-c7ed8904] [2024-03-11 14:45:09.505897] [DEBUG] [1924421,aios/sql/ops/scan/udf_to_query/UdfToQuery.cpp -- tokenizeQuery(0x7f4490131b00):151] [node graph 1 scan_iterator_creator_r@kernel_0 kernel navi.r_create] [before tokenize query:TermQuery$1:[Term:[foo||你好世界|100|]]] []
    [8dc7c65-7645-c7ed8904] [2024-03-11 14:45:09.505947] [DEBUG] [1924421,aios/sql/ops/scan/udf_to_query/UdfToQuery.cpp -- tokenizeQuery(0x7f4490131b00):162] [node graph 1 scan_iterator_creator_r@kernel_0 kernel navi.r_create] [after tokenized query:OrQuery:[TermQuery$1:[Term:[foo||你|100|]], TermQuery$1:[Term:[foo||好|100|]], TermQuery$1:[Term:[foo||世|100|]], TermQuery$1:[Term:[foo||界|100|]], ]] []

# 简单分析器(simple\_analyzer)

简单分析器使用空格“ ”对字段内容（或查询词）进行分隔，适合特殊场景下系统自带无法解决的搜索场景，可以实现完全用户控制的效果。

注意事项：

*   不配置分词器时，默认使用simple\_analyzer
    
*   该分析器只适用于TEXT类型字段，在创建索引时将对应字段的analyzer指定为simple\_analyzer;
    
*   该分析器不支持分词干预。
    

### 示例：

    # 创建索引并配置简单分析器
    PUT simple_test
    {
      "settings": {
        "index.engine":"havenask",
        "number_of_shards": 1, 
        "number_of_replicas": 0
      },
      "mappings": {
        "properties": {
          "foo":{
            "type":"text",
            "analyzer": "simple_analyzer"
          }
        }
      }
    }
    
    # 写入数据
    PUT simple_test/_doc/1
    {
      "foo":"你好世界"
    }
    
    # 查询数据
    GET simple_test/_search
    {
      "query":{
        "match":{
          "foo":"你好世界"
        }
      }
    }
    
    # SQL查询
    GET _havenask/sql?query=select _id, bm25_score() as _score from `simple_test` where MATCHINDEX('foo', '你好世界', 'default_op:OR') order by _score desc limit 10 offset 0

查看简单分析器的分析结果：

    GET _havenask/sql?query=select _id, bm25_score() as _score from `simple_test` where MATCHINDEX('foo', '你好世界', 'default_op:OR') order by _score desc limit 10 offset 0&trace=DEBUG

可以在TRACE INFO中看到如下的内容，即简单分析器将"你好世界"tokenize为"你好世界"，这是因为简单分析器是用空格" "来对字段内容进行分隔的，因此对于不含空格的一个中文句子，简单分析器不会做任何分词。:

    [8dc7c65-7656-c7ed8904] [2024-03-11 14:47:35.589863] [DEBUG] [1926285,aios/sql/ops/scan/scan_visitor/ScanIteratorCreatorR.cpp -- createQueryExecutor(0x7f44ddaf4980):758] [node graph 1 normal_scan_r@kernel_0 kernel navi.r_create] [create query executor, table name [simple_test], query [TermQuery$1:[Term:[foo||你好世界|100|]]]] []
    [8dc7c65-7656-c7ed8904] [2024-03-11 14:47:35.589904] [DEBUG] [1926285,aios/sql/ops/scan/scan_visitor/ScanIteratorCreatorR.cpp -- createQueryExecutors(0x7f44ddaf4980):729] [node graph 1 normal_scan_r@kernel_0 kernel navi.r_create] [create query executor, query executor [你好世界]] []