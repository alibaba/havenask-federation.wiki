本文介绍如何使用Elasticsearch SDK访问Havenask。本文给出的是Java语言示例代码。

## 准备工作

*   安装Java。
    
*   创建fed实例，参考[快速开始](https://github.com/alibaba/havenask-federation/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)。
    

## pom依赖

    <dependency>
        <groupId>org.elasticsearch.client</groupId>
        <artifactId>elasticsearch-rest-high-level-client</artifactId>
        <version>7.10.0</version>
    </dependency>
    <dependency>
        <groupId>org.apache.logging.log4j</groupId>
        <artifactId>log4j-core</artifactId>
        <version>2.20.0</version>
    </dependency>
    <dependency>
        <groupId>org.apache.logging.log4j</groupId>
        <artifactId>log4j-api</artifactId>
        <version>2.20.0</version>
    </dependency>

## 示例

fed暂不兼容es的search接口，因此使用havenask sql查询需要引入一个sqlResponse类。

我们在示例的开头展示了sqlResponse类的具体实现。

以下代码具体展示了：

*   Client的创建。
    
*   创建了一个索引并设置了相关的settings与mapping。
    
*   检索索引是否Green。
    
*   在索引变为Green后，写入一些doc数据。
    
*   使用sql语句查询相关数据。
    
*   删除创建的索引并关闭Client。
    

```
import org.apache.http.HttpHost;
import org.elasticsearch.action.admin.indices.delete.DeleteIndexRequest;
import org.elasticsearch.action.admin.cluster.health.ClusterHealthRequest;
import org.elasticsearch.action.admin.cluster.health.ClusterHealthResponse;
import org.elasticsearch.action.search.SearchRequest;
import org.elasticsearch.action.search.SearchResponse;
import org.elasticsearch.action.support.master.AcknowledgedResponse;
import org.elasticsearch.action.update.UpdateRequest;
import org.elasticsearch.action.update.UpdateResponse;
import org.elasticsearch.client.*;
import org.elasticsearch.cluster.health.ClusterHealthStatus;
import org.elasticsearch.action.index.IndexRequest;
import org.elasticsearch.action.bulk.BulkRequest;
import org.elasticsearch.action.bulk.BulkResponse;
import org.elasticsearch.client.indices.CreateIndexRequest;
import org.elasticsearch.client.indices.CreateIndexResponse;
import org.elasticsearch.common.CheckedRunnable;
import org.elasticsearch.common.settings.Settings;
import org.elasticsearch.common.xcontent.DeprecationHandler;
import org.elasticsearch.common.xcontent.NamedXContentRegistry;
import org.elasticsearch.common.xcontent.XContentParser;
import org.elasticsearch.common.xcontent.XContentType;
import org.elasticsearch.common.unit.TimeValue;
import org.elasticsearch.index.query.QueryBuilders;
import org.elasticsearch.search.SearchHits;
import org.elasticsearch.search.builder.SearchSourceBuilder;

import java.io.IOException;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.concurrent.TimeUnit;

class SqlResponse {
    private final double totalTime;
    private final boolean hasSoftFailure;
    private final double coveredPercent;
    private final int rowCount;
    private final SqlResult sqlResult;
    private final ErrorInfo errorInfo;

    public static class SqlResult {
        private final Object[][] data;
        private final String[] columnName;
        private final String[] columnType;

        public SqlResult(Object[][] data, String[] columnName, String[] columnType) {
            this.data = data;
            this.columnName = columnName;
            this.columnType = columnType;
        }

        public Object[][] getData() {
            return data;
        }

        public String[] getColumnName() {
            return columnName;
        }

        public String[] getColumnType() {
            return columnType;
        }
    }

    public static class ErrorInfo {
        private final int errorCode;
        private final String error;
        private final String message;

        public ErrorInfo(int errorCode, String error, String message) {
            this.errorCode = errorCode;
            this.error = error;
            this.message = message;
        }

        public int GetErrorCode() {
            return errorCode;
        }
    }

    public SqlResponse(
            double totalTime,
            boolean hasSoftFailure,
            double coveredPercent,
            int rowCount,
            SqlResult sqlResult,
            ErrorInfo errorInfo) {
        this.totalTime = totalTime;
        this.hasSoftFailure = hasSoftFailure;
        this.coveredPercent = coveredPercent;
        this.rowCount = rowCount;
        this.sqlResult = sqlResult;
        this.errorInfo = errorInfo;
    }

    public double getTotalTime() {
        return totalTime;
    }

    public boolean isHasSoftFailure() {
        return hasSoftFailure;
    }

    public double getCoveredPercent() {
        return coveredPercent;
    }

    public int getRowCount() {
        return rowCount;
    }

    public SqlResult getSqlResult() {
        return sqlResult;
    }

    public ErrorInfo getErrorInfo() {
        return errorInfo;
    }

    public static SqlResponse fromXContent(XContentParser parser) throws IOException {
        XContentParser.Token token;
        double totalTime = 0;
        boolean hasSoftFailure = false;
        double coveredPercent = 0;
        int rowCount = 0;
        SqlResult sqlResult = null;
        ErrorInfo errorInfo = null;
        while ((token = parser.nextToken()) != XContentParser.Token.END_OBJECT) {
            if (token == XContentParser.Token.FIELD_NAME) {
                String fieldName = parser.currentName();
                parser.nextToken();
                switch (fieldName) {
                    case "total_time":
                        totalTime = parser.doubleValue();
                        break;
                    case "has_soft_failure":
                        hasSoftFailure = parser.booleanValue();
                        break;
                    case "covered_percent":
                        coveredPercent = parser.doubleValue();
                        break;
                    case "row_count":
                        rowCount = parser.intValue();
                        break;
                    case "sql_result":
                        Object[][] data = null;
                        String[] columnName = null;
                        String[] columnType = null;
                        while ((token = parser.nextToken()) != XContentParser.Token.END_OBJECT) {
                            if (token == XContentParser.Token.FIELD_NAME) {
                                String sqlResultFieldName = parser.currentName();
                                parser.nextToken();
                                switch (sqlResultFieldName) {
                                    case "data":
                                        List<Object[]> dataList = new ArrayList<>();
                                        while ((token = parser.nextToken()) != XContentParser.Token.END_ARRAY) {
                                            if (token == XContentParser.Token.START_ARRAY) {
                                                List<Object> row = new ArrayList<>();
                                                while ((token = parser.nextToken()) != XContentParser.Token.END_ARRAY) {
                                                    switch (token) {
                                                        case VALUE_STRING:
                                                            row.add(parser.text());
                                                            break;
                                                        case VALUE_NUMBER:
                                                            row.add(parser.numberValue());
                                                            break;
                                                        case VALUE_BOOLEAN:
                                                            row.add(parser.booleanValue());
                                                            break;
                                                        case VALUE_NULL:
                                                            row.add(null);
                                                            break;
                                                        default:
                                                            break;
                                                    }
                                                }
                                                dataList.add(row.toArray());
                                            }
                                        }
                                        data = dataList.toArray(new Object[0][]);
                                        break;
                                    case "column_name":
                                        columnName = parser.list().toArray(new String[0]);
                                        break;
                                    case "column_type":
                                        columnType = parser.list().toArray(new String[0]);
                                        break;
                                    default:
                                        break;
                                }
                            }
                        }
                        sqlResult = new SqlResult(data, columnName, columnType);
                        break;
                    case "error_info":
                        int errorCode = 0;
                        String error = "";
                        String message = "";
                        while ((token = parser.nextToken()) != XContentParser.Token.END_OBJECT) {
                            if (token == XContentParser.Token.FIELD_NAME) {
                                String errorInfoFieldName = parser.currentName();
                                parser.nextToken();
                                switch (errorInfoFieldName) {
                                    case "ErrorCode":
                                        errorCode = parser.intValue();
                                        break;
                                    case "Error":
                                        error = parser.text();
                                        break;
                                    case "Message":
                                        message = parser.text();
                                        break;
                                    default:
                                        break;
                                }
                            }
                        }
                        errorInfo = new ErrorInfo(errorCode, error, message);
                        break;
                    default:
                        parser.skipChildren();
                        break;
                }
            }
        }
        return new SqlResponse(totalTime, hasSoftFailure, coveredPercent, rowCount, sqlResult, errorInfo);
    }

    public static SqlResponse parse(String strResponse) throws IOException {
        XContentParser parser = XContentType.JSON.xContent()
                .createParser(NamedXContentRegistry.EMPTY, DeprecationHandler.IGNORE_DEPRECATIONS, strResponse);
        return SqlResponse.fromXContent(parser);
    }
}

public class testJavaAPIs {
    public static void main(String[] args) throws Exception {
        // 创建RestClientBuilder实例, 通过builder创建rest client
        RestClientBuilder builder = RestClient.builder(
                new HttpHost("127.0.0.1", 9200, "http") //本地访问实例，若有远程集群则填远程集群的IP地址即可。
        );
        RestHighLevelClient client = new RestHighLevelClient(builder);

        // 创建一个CreateIndexRequest对象
        String indexName = "index_java_apis";
        CreateIndexRequest request = new CreateIndexRequest(indexName);

        // 设置索引的settings, index.engine默认使用lucene
        request.settings(Settings.builder()
                .put("index.engine", "havenask")
                .put("number_of_replicas", 0)
        );

        // 设置索引的mapping
        request.mapping("{\n" +
                "  \"properties\": {\n" +
                "    \"name\": {\n" +
                "      \"type\": \"keyword\"\n" +
                "    },\n" +
                "    \"idCode\": {\n" +
                "      \"type\": \"keyword\"\n" +
                "    },\n" +
                "    \"age\": {\n" +
                "      \"type\": \"integer\"\n" +
                "    }\n" +
                "  }\n" +
                "}", XContentType.JSON);

        // 发送请求并接收响应
        CreateIndexResponse response = client.indices().create(request, RequestOptions.DEFAULT);

        // 处理响应, 判断索引是否成功创建
        boolean acknowledged = response.isAcknowledged();
        if (acknowledged) {
            System.out.println("Successfully Create Index!");
        }

        // 等待索引green
        ClusterHealthStatus status = ClusterHealthStatus.GREEN;
        ClusterHealthRequest waitForGreenRequest = new ClusterHealthRequest(indexName);
        waitForGreenRequest.timeout(TimeValue.timeValueSeconds(8));
        waitForGreenRequest.waitForStatus(status);

        ClusterHealthResponse waitForGreenResponse = client.cluster().health(waitForGreenRequest, RequestOptions.DEFAULT);
        waitForGreenResponse.getStatus();
        ClusterHealthStatus indexStatus = waitForGreenResponse.getStatus();
        while (indexStatus != status) {
            System.out.println("Index status is now:" + indexStatus);
            waitForGreenResponse = client.cluster().health(waitForGreenRequest, RequestOptions.DEFAULT);
            indexStatus = waitForGreenResponse.getStatus();
        }
        System.out.println("Index status is now " + indexStatus);

        // 向index写入一些数据
        BulkRequest bulkRequest = new BulkRequest();
        bulkRequest.add(new IndexRequest(indexName).id("1")
                .source(Map.of("name", "Alice", "idCode", 111, "age", 17), XContentType.JSON));
        bulkRequest.add(new IndexRequest(indexName).id("2")
                .source(Map.of("name", "Bob", "idCode", 222, "age", 23), XContentType.JSON));
        bulkRequest.add(new IndexRequest(indexName).id("3")
                .source(Map.of("name", "Eve", "idCode", 333, "age", 37), XContentType.JSON));

        BulkResponse bulkResponse = client.bulk(bulkRequest, RequestOptions.DEFAULT);
        if (bulkResponse.hasFailures()) {
            System.out.println("Failed to create documents: " + bulkResponse.buildFailureMessage());
        } else {
            System.out.println("Successfully create documents!");
        }

        // update doc
        UpdateRequest updateRequest = new UpdateRequest(indexName, "1");
        updateRequest.doc(Map.of("name", "Alice", "idCode", 111, "age", 18), XContentType.JSON);
        UpdateResponse updateResponse = client.update(updateRequest, RequestOptions.DEFAULT);

        // sql接口查询数据
        String sqlSearchStr = "select * from " + indexName; //sql查询语句

        // havenask从写入到可被查询到，会有毫秒级的延迟，正常情况1s以内就可以被检索到，因此这里等待一段时间
        assertBusy(() -> {
            SqlResponse sqlResponse = searchWithSql(client, sqlSearchStr);
            assert (sqlResponse.getRowCount() == 3);
        }, 10, TimeUnit.SECONDS);

        SqlResponse sqlResponse = searchWithSql(client, sqlSearchStr);
        SqlResponse.SqlResult sqlResult = sqlResponse.getSqlResult();
        int rowCount = sqlResponse.getRowCount();
        System.out.println("rowCount :" + rowCount);

        // search接口查询数据
        SearchRequest searchRequest = new SearchRequest(indexName);
        SearchSourceBuilder searchSourceBuilder = new SearchSourceBuilder();
        searchSourceBuilder.query(QueryBuilders.matchAllQuery());
        searchRequest.source(searchSourceBuilder);
        SearchResponse searchResponse = client.search(searchRequest, RequestOptions.DEFAULT);
        SearchHits hits = searchResponse.getHits();
        long totalHits = hits.getTotalHits().value;
        System.out.println("totalHits :" + totalHits);

        // term查询
        SearchRequest termQuerySearchRequest = new SearchRequest(indexName);
        SearchSourceBuilder termQuerySearchSourceBuilder = new SearchSourceBuilder();
        termQuerySearchSourceBuilder.query(QueryBuilders.termQuery("name", "Alice"));
        termQuerySearchRequest.source(termQuerySearchSourceBuilder);
        SearchResponse termQuerySearchResponse = client.search(termQuerySearchRequest, RequestOptions.DEFAULT);
        SearchHits termQueryHits = termQuerySearchResponse.getHits();
        long termQueryTotalHits = termQueryHits.getTotalHits().value;
        System.out.println("termQueryTotalHits :" + termQueryTotalHits);

        // match查询
        SearchRequest matchQuerySearchRequest = new SearchRequest(indexName);
        SearchSourceBuilder matchQuerySearchSourceBuilder = new SearchSourceBuilder();
        matchQuerySearchSourceBuilder.query(QueryBuilders.matchQuery("name", "Bob"));
        matchQuerySearchRequest.source(matchQuerySearchSourceBuilder);
        SearchResponse matchQuerySearchResponse = client.search(matchQuerySearchRequest, RequestOptions.DEFAULT);
        SearchHits matchQueryHits = matchQuerySearchResponse.getHits();
        long matchQueryTotalHits = matchQueryHits.getTotalHits().value;
        System.out.println("matchQueryTotalHits :" + matchQueryTotalHits);
        
        // 删除索引
        DeleteIndexRequest deleteRequest = new DeleteIndexRequest(indexName);
        AcknowledgedResponse deleteRequestResponse = client.indices().delete(deleteRequest, RequestOptions.DEFAULT);
        boolean deleteIndexAcknowledged = deleteRequestResponse.isAcknowledged();
        if (deleteIndexAcknowledged) {
            System.out.println("successfully delete index！");
        } else {
            System.out.println("failed to delete index！");
        }

        //关闭RestHighLevelClient实例
        client.close();
        System.out.println("successfully close client!");
    }

    public static SqlResponse searchWithSql(RestHighLevelClient client, String sqlSearchStr) throws IOException {
        Request sqlSearchRequest = new Request("GET", "/_havenask/sql");
        sqlSearchRequest.addParameter("query", sqlSearchStr);
        sqlSearchRequest.addParameter("format", "full_json");
        Response SearchResponse = client.getLowLevelClient().performRequest(sqlSearchRequest);

        SqlResponse sqlResponse;
        try (XContentParser parser = XContentType.JSON.xContent().createParser(NamedXContentRegistry.EMPTY, DeprecationHandler.IGNORE_DEPRECATIONS, SearchResponse.getEntity().getContent())) {
            sqlResponse = SqlResponse.fromXContent(parser);
        }
        return sqlResponse;
    }

    /**
     * Runs the code block for the provided interval, waiting for no assertions to trip.
     */
    public static void assertBusy(CheckedRunnable<Exception> codeBlock, long maxWaitTime, TimeUnit unit) throws Exception {
        long maxTimeInMillis = TimeUnit.MILLISECONDS.convert(maxWaitTime, unit);
        // In case you've forgotten your high-school studies, log10(x) / log10(y) == log y(x)
        long iterations = Math.max(Math.round(Math.log10(maxTimeInMillis) / Math.log10(2)), 1);
        long timeInMillis = 1;
        long sum = 0;
        List<AssertionError> failures = new ArrayList<>();
        for (int i = 0; i < iterations; i++) {
            try {
                codeBlock.run();
                return;
            } catch (AssertionError e) {
                failures.add(e);
            }
            sum += timeInMillis;
            Thread.sleep(timeInMillis);
            timeInMillis *= 2;
        }
        timeInMillis = maxTimeInMillis - sum;
        Thread.sleep(Math.max(timeInMillis, 0));
        try {
            codeBlock.run();
        } catch (AssertionError e) {
            for (AssertionError failure : failures) {
                e.addSuppressed(failure);
            }
            throw e;
        }
    }
}

```


更完整的Java API请参考Elasticsearch Java客户端：[Elasticsearch Java API Client](https://www.elastic.co/guide/en/elasticsearch/client/java-rest/7.10/java-rest-high.html)

## 相关文档

其余语言通过API访问havenask流程与上述流程类似，具体可以参考下面的文档：

*   Elasticsearch GO客户端：[Elasticsearch Go Client](https://www.elastic.co/guide/en/elasticsearch/client/go-api/current/index.html?spm=a2c4g.11186623.0.0.395b43e6T50Jq1)
    
*   Elasticsearch PHP客户端：[Elasticsearch PHP Client](https://www.elastic.co/guide/en/elasticsearch/client/php-api/current/index.html)
    
*   Elasticsearch Python客户端：[Elasticsearch Python Client](https://www.elastic.co/guide/en/elasticsearch/client/python-api/current/index.html)
    
*   更多Elasticsearch客户端：[Elasticsearch Clients](https://www.elastic.co/guide/en/elasticsearch/client/index.html)