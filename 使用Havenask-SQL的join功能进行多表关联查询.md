# 背景

Elasticsearch多表关联的问题是讨论最多的问题之一，Elasticsearch提供了nested、parent-child等方式代替join来实现多表关联，但使用场景受限（只能支持1对多的场景，子doc更新，子doc数量上限等）。

fed完整支持Havenask SQL，实现了100%的语法兼容性，支持join和子查询SQL语法，使得用户能够执行跨多个索引表的复杂联合查询，havenask的join功能可查看havenask官方wiki的[JOIN](https://havenask.net/#/doc/v1-1-0/sql/query_grammar/sql_grammar/join)部分。

# Join

fed目前支持如下的join操作：

###  Left Outer Join
    

  *  可简写为 left join以左表为基础，根据 on 后给出的两表的条件将两表连接起来。结果会将左表所有的查询数据返回，而右表只返回 on 后条件与左表满足的部分。
    

###  Inner Join
    

  *  可简写为 join。同时将两表作为参考对象，根据 on 后给出的两表的条件将两表连接起来。结果则是两表同时满足 on 后的条件的部分才会返回。
    

###   Semi Join
    

  *   半连接，SEMI JOIN中，右表只用于过滤左表的数据而不出现在结果集中。
    
  *   当join条件成立时，返回左表中的数据。如果tj\_shop中某行的id在tj\_item的所有id中出现过，则此行保留在结果集中。
    

###   Anti Join
    

  *   反连接，Anti JOIN中，右表只用于过滤左表的数据而不出现在结果集中。
    
  *   当join条件不成立时，返回左表中的数据。如果tj\_shop中某行的id在tj\_item的所有id中不存在，则此行保留在结果集中。
    

###   多表 join
    

  *   支持通过括号指定 join 的优先级，括号内的 join 优先级较高。
    

# 示例

创建数据

    # 创建item索引
    PUT item
    {
      "settings":{
        "index.engine":"havenask",
        "number_of_replicas": 0
      },
      "mappings": {
        "properties": {
          "id":{
            "type":"integer"
          },
          "shop_id":{
            "type": "integer"
          },
          "price":{
            "type":"double"
          }
        }
      }
    }
    
    # 写入item表数据
    POST item/_bulk
    {"index":{"_id":"1"}}
    { "id":1, "shop_id":100, "price":100.1}
    {"index":{"_id":"2"}}
    { "id":2, "shop_id":100, "price":100.2}
    {"index":{"_id":"3"}}
    { "id":3, "shop_id":200, "price":100.3}
    {"index":{"_id":"4"}}
    { "id":4, "shop_id":200, "price":100.4}
    {"index":{"_id":"5"}}
    { "id":5, "shop_id":300, "price":100.5}
    {"index":{"_id":"6"}}
    { "id":6, "shop_id":1000, "price":99}
    
    # 创建shop索引
    PUT shop
    {
      "settings":{
        "index.engine":"havenask",
        "number_of_replicas": 0
      },
      "mappings": {
        "properties": {
          "id":{
            "type":"integer"
          },
          "name":{
            "type": "keyword"
          }
        }
      }
    }
    
    # 写入shop表数据
    POST shop/_bulk
    {"index":{"_id":"1"}}
    { "id":100, "name":"shop1"}
    {"index":{"_id":"2"}}
    { "id":200, "name":"shop2"}
    {"index":{"_id":"3"}}
    { "id":2000, "name":"shopx"}
    
    # 创建item的inventory索引
    PUT inventory
    {
      "settings":{
        "index.engine":"havenask",
        "number_of_replicas": 0
      },
      "mappings": {
        "properties": {
          "id":{
            "type":"integer"
          },
          "quantity":{
            "type": "integer"
          }
        }
      }
    }
    
    # 写入inventory表数据
    POST inventory/_bulk
    {"index":{"_id":"1"}}
    { "id":1, "quantity":11}
    {"index":{"_id":"2"}}
    { "id":2, "quantity":12}
    {"index":{"_id":"3"}}
    { "id":3, "quantity":13}
    {"index":{"_id":"4"}}
    { "id":4, "quantity":14}
    {"index":{"_id":"5"}}
    { "id":5, "quantity":15}
    {"index":{"_id":"6"}}
    { "id":6, "quantity":16}

## Left Outer Join 示例：

查询请求如下：

    # 由于表item和表shop中都有id列，因此在SELECT子句中使用别名进行区分。
    GET _havenask/sql?query=select item.id as id, shop_id, name from item left outer join shop on item.shop_id = shop.id

返回结果如下：（name的空行为null值）

```
------------------------------- TABLE INFO ---------------------------
total:6, rows:[0, 6), cols:3
             id (multi_char) |             shop_id (int32) |           name (multi_char) |
                           1 |                         100 |                       shop1 |
                           2 |                         100 |                       shop1 |
                           4 |                         200 |                       shop2 |
                           3 |                         200 |                       shop2 |
                           5 |                         300 |                             |
                           6 |                        1000 |                             |
```

## Inner Join 示例

查询请求如下

    # 由于表item和表shop中都有id列，因此在SELECT子句中使用别名进行区分。
    GET _havenask/sql?query=select item.id as id, shop_id, name from item inner join shop on item.shop_id = shop.id

返回结果如下：
```
------------------------------- TABLE INFO ---------------------------
total:4, rows:[0, 4), cols:3
             id (multi_char) |             shop_id (int32) |           name (multi_char) |
                           1 |                         100 |                       shop1 |
                           2 |                         100 |                       shop1 |
                           4 |                         200 |                       shop2 |
                           3 |                         200 |                       shop2 |
```

## Semi Join 示例

查询请求如下：

    GET _havenask/sql?query=select id from shop where id in (select shop_id from item)
    
    GET _havenask/sql?query=select id from shop where exists(select shop_id from item where shop.id = shop_id)

返回结果如下：
```
------------------------------- TABLE INFO ---------------------------
total:2, rows:[0, 2), cols:1
                  id (int32) |
                         100 |
                         200 |
```

## Anti Join 示例

查询请求如下：

    GET _havenask/sql?query=select id from shop where id not in (select shop_id from item)
    
    GET _havenask/sql?query=select id from shop where not exists (select shop_id from item where shop.id = shop_id)

返回结果如下：
```
------------------------------- TABLE INFO ---------------------------
total:1, rows:[0, 1), cols:1
                  id (int32) |
                        2000 |
```


## 多表 join 示例

查询请求如下：

    # 由于表item和表shop中都有id列，因此在SELECT子句中使用别名进行区分。
    
    # 多路连接
    GET _havenask/sql?query=select item.id as id, shop_id, name, quantity from item inner join shop on item.shop_id = shop.id inner join inventory on item.id = inventory.id

结果如下
```
------------------------------- TABLE INFO ---------------------------
total:4, rows:[0, 4), cols:4
             id (multi_char) |             shop_id (int32) |           name (multi_char) |            quantity (int32) |
                           1 |                         100 |                       shop1 |                          11 |
                           2 |                         100 |                       shop1 |                          12 |
                           3 |                         200 |                       shop2 |                          13 |
                           4 |                         200 |                       shop2 |                          14 |

```


## Join 与 Where 相结合

where子句放在join前和join后可能会产生不同的结果。如果业务允许，尽量把where子放在join前。

### 示例

如需要查询item表的所有数据，同时关联上shop表中name='shop2'的数据。

查询请求如下:

    GET _havenask/sql?query=select item.id as id, shop_id, name from item left join (select id, name from shop where name = 'shop2') shop on item.shop_id = shop_id

结果如下：
```
------------------------------- TABLE INFO ---------------------------
total:6, rows:[0, 6), cols:3
                  id (int32) |             shop_id (int32) |           name (multi_char) |
                           4 |                         200 |                       shop2 |
                           3 |                         200 |                       shop2 |
                           1 |                         100 |                             |
                           2 |                         100 |                             |
                           5 |                         300 |                             |
                           6 |                        1000 |                             |
```

错误的查询请求如下：

    GET _havenask/sql?query=select item.id as id, shop_id, name from item left join shop on item.shop_id = shop.id where shop.name = 'shop2'

结果如下：
```
------------------------------- TABLE INFO ---------------------------
total:2, rows:[0, 2), cols:3
                  id (int32) |             shop_id (int32) |           name (multi_char) |
                           4 |                         200 |                       shop2 |
                           3 |                         200 |                       shop2 |
```

# Join实现类型

fed的join实现类型有Nested Loop Join、Hash Join以及Lookup Join，详细可见[JOIN](https://havenask.net/#/doc/v1-1-0/sql/query_grammar/sql_grammar/join)的JOIN实现类型部分。

# 通过Hint优化SQL执行计划

关于Hint的定义可以查看Hint的[WIKI](https://en.wikipedia.org/wiki/Hint_(SQL)?spm=spma.spmb.0.0.57d42976trPM5d)。Havenask使用iquan来生成SQL执行计划，iquan是基于Calcite/Flink开发的SQL解析与执行计划优化模块。为了更加灵活地提升引擎的优化能力, Havenask SQL支持了 Hints。SQL 查询语句中可使用 Hints 来指导优化器进行优化, 生成更加符合用户预期的执行计划。本节介绍如何使用hint指定join类型。

## 使用Hint指定使用lookup join

### 示例

**说明**：在查询语句后添加可以查看该查询语句具体执行的查询计划

    # 原查询语句
    select item._id as id, shop_id, name from item join shop on item.shop_id = shop.id
    # 增加hint的查询语句
    select /*+ LOOKUP_JOIN(item,shop)*/ item._id as id, shop_id, name from item join shop on item.shop_id = shop.id
    
    # 通过kibana进行查询需要对Hint语句部分进行url编码，具体的查询语句如下:
    GET _havenask/sql?query=select %2F*%2B%20LOOKUP_JOIN(item%2Cshop)*%2F item._id as id, shop_id, name from item join shop on item.shop_id = shop.id&sqlPlan=true

查询结果如下：
![image](https://github.com/alibaba/havenask-federation/assets/141887897/88f5852c-4720-4b6e-99f2-4f9507834533)

可以在iquan的执行计划中看到，本次查询走的是LookupJoin


## 使用Hint指定使用hash join

### 示例

    # 原查询语句
    select item._id as id, shop_id, name from item join shop on item.shop_id = shop.id
    # 增加hint的查询语句
    select /*+ HASH_JOIN(item,shop)*/ item._id as id, shop_id, name from item join shop on item.shop_id = shop.id
    
    # 通过kibana进行查询需要对Hint语句部分进行url编码，具体的查询语句如下:
    GET _havenask/sql?query=select %2F*%2B%20HASH_JOIN(item%2Cshop)*%2F item._id as id, shop_id, name from item join shop on item.shop_id = shop.id&sqlPlan=true

查询结果如下：
![image](https://github.com/alibaba/havenask-federation/assets/141887897/53b7d9a7-31e3-4f89-836d-0064afd352b6)

可以在iquan的执行计划中看到，本次查询走的是HashJoin


更多的Hint参考havenask官方wiki的[Hint](https://havenask.net/#/doc/v1-1-0/sql/query_grammar/sql_grammar/hint)部分。