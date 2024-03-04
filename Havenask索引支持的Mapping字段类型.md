
# 支持的Mappings

创建havenask索引，需要显示指定mapping，之后新增的字段无法自动生成mapping。

目前havenask索引支持的mapping字段如下：

|  字段名称  |  havenask对应类型  |  字段说明  |
| --- | --- | --- |
|  keyword  |  STRING  |  字符串类型  |
|  boolean  |  STRING  |  true和false  |
|  date  |  UINT64  |  64位无符号数字类型  |
|  double  |  DOUBLE  |  double类型（64位）的浮点  |
|  float  |  FLOAT  |  float类型（32位）的浮点  |
|  integer  |  INTEGER  |  32位有符号数字类型  |
|  long  |  INT64  |  64位有符号数字类型  |
|  byte  |  INT8  |  8位有符号数字类型  |
|  short  |  INT16  |  16位有符号数字类型  |
|  text  |  TEXT  |  文本类型，全文检索字段  |
|  object  |   |  默认会将字段打平，并将“.”替换成"\_"  |

havenask字段详细说明可参见：[字段类型介绍](https://havenask.net/#/doc/v1-1-0/sql/indexes/fieldmapping)

# 示例

    // index示例
    PUT mappings_example
    {
      "settings" : {
        "index.engine": "havenask"
      },
      "mappings" : { 
        "properties" : {
          "boolean": {
            "type": "boolean"
          },
          "byte": {
            "type": "byte"
          },
          "double" : {
            "type": "double"
          },
          "float" : {
            "type": "float"
          },
          "integer": {
            "type": "integer"
          },
          "keyword" : {
            "type": "keyword"
          },
          "long" : {
            "type": "long"
          },
          "short" : {
            "type": "short"
          },
          "text" : {
            "type": "text"
          }
        }
      }
    }

    // 数据示例
    POST mappings_example/_doc
    {
      "boolean": "true",
      "byte": "127",
      "date": "2023-08-30",
      "double": "3.14159265358979",
      "float": "3.14159",
      "integer": "-100",
      "keyword": "keyword",
      "long": "1e12",
      "short": "100",
      "text": "text"
    }

# 说明

如果有mapping中不支持的havenask字段类型，Fed支持使用havenask的schema语法创建索引的高级用法，具体可以参见：[《Fed对用户自定义havenask引擎配置的支持》](https://github.com/alibaba/havenask-federation/wiki/Fed%E5%AF%B9%E7%94%A8%E6%88%B7%E8%87%AA%E5%AE%9A%E4%B9%89havenask%E5%BC%95%E6%93%8E%E9%85%8D%E7%BD%AE%E7%9A%84%E6%94%AF%E6%8C%81)