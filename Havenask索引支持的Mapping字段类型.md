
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

havenask字段详细说明可参见：[字段类型介绍](https://github.com/alibaba/havenask/blob/main/docs/havenask_docs/%E5%BC%95%E6%93%8E%E5%86%85%E7%BD%AE%E5%AD%97%E6%AE%B5%E7%B1%BB%E5%9E%8B.md)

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