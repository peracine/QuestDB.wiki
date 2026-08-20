# QUESTDB

## I Presentation 
**[QuestDB](questdb.com)** is an open-source (Apache License 2.0) column-oriented time series database created in 2018, written in Java and C++.

4 protocols are supported:  
-**QWP** (QuestDB Wire Protocol): bi-directional protocol over WebSocket _(QuestDB >= 10.0.0)_  
-**ILP** (InfluxDB Line Protocol): Data ingestion via TCP _(QuestDB >= 7.3.9)_  
-**PGWire** (PostgresSQL Wire Protocol): Data querying _(QuestDB >= 4.2.1)_  
-**HTTP**: Data ingestion and querying (JSON, CSV), health checks...  

In addition to support ANSI SQL, QuestDB implements extensions for [time series](https://questdb.com/docs/concepts/deep-dive/sql-extensions), [resampling](https://questdb.com/docs/query/sql/sample-by) and [aggregation](https://questdb.com/docs/query/functions/aggregation).

QuestDB stores data in a [three-tier architecture](https://questdb.com/docs/architecture/questdb-architecture) (WAL and hot/cold storages) to improve performance and interoperability.  
It can run on your own infrastructure (BYOC).

Different benchmarks are available on this [blog](https://questdb.com/blog/?tag=comparison).

## II Demo presenting QuestDB with the new QWP protocol 
Based on this [notebook](https://github.com/peracine/QuestDB/blob/main/QuestDB_demo.ipynb) and the web interface.

## III Web console & AI
-Powerfull text editor with autocompletion.  
-Creating simple notebooks.  
-Real time dashboards.  
-A built-in [AI Assistant](https://questdb.com/docs/getting-started/web-console/questdb-ai) or your own model can be used to generate notebooks or to query the models.

## IV Open source vs Enterprise edition
For the [full comparison](https://questdb.com/enterprise).  
-Security: RBAC, user management, automatic incremental snapshot  
-Performance: Multi-host failover, replicas  
-Storage: Hot/cold tier (blob, parquet storage...), adavanced TTL policies

## V Conclusion
+Good doc  
+Clients available in different languages (Py, C#, Java...)  
+pandas/polars friendly  
+Data retention policies  

-Only string/symbol can be indexed  
-No TZ are preserved in timestamps  


