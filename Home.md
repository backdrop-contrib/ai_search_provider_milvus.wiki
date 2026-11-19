## AI Search Provider Milvus

Store AI Search embeddings in a Milvus server or Zilliz Cloud. Backdrop sends vectors to the service and retrieves similar content for semantic searches.

## Requirements and setup

1. Use Backdrop CMS 1.x and PHP 8.2 or later. Ensure Backdrop can reach your Milvus instance or [Zilliz Cloud](https://zilliz.com/) endpoint. Enable AI Search, [Key](https://backdropcms.org/project/key), and this module. [Backdrop module installation guide](https://backdropcms.org/user-guide/modules)
2. If your service requires authentication, store the token in **Configuration → System → Keys** (`admin/config/system/keys`). Zilliz Cloud requires credentials.
3. Open **Configuration → Search and Metadata → Search API** (`admin/config/search/search_api`). Add a server and select **Milvus**.
4. Set **Server** to the hostname or URL. For Zilliz Cloud, use the full `https://` endpoint and port `443`. For a typical local Milvus installation, use port `19530`. Select your **API Key** entry if required and set **Database** if you use a database other than `default`.
5. Leave **Collection** blank to derive the name from the Search API index machine name. The backend creates the collection if needed. Choose **Metric Type** (`COSINE` by default, `IP`, or `L2)) and an **Embeddings Engine**. Check that the model dimension and metric match an existing collection.
6. Create an index on this server, configure its **Embeddings** fields, and index content.

## Test and troubleshoot

Try a query with [AI Search Explorer](https://github.com/backdrop-contrib/ai_search/wiki/AI-Search-Explorer). If the service fails to connect, check the URL scheme, port, token, and network access from Backdrop. If requests connect but queries return no matches, check the selected database and collection and ensure indexing wrote vectors. If a collection was built with a different vector dimension or metric, use a compatible collection and reindex.
