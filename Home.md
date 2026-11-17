# QUESTDB

## I Presentation 
**[QuestDB](https://questdb.com)** is an open-source (Apache License 2.0) column-oriented time series database created in 2018, written in Java and C++.

### 4 protocols  
-**QWP** (QuestDB Wire Protocol): bi-directional protocol over WebSocket _(QuestDB >= 10.0.0)_  
-**ILP** (InfluxDB Line Protocol): Data ingestion via TCP _(QuestDB >= 7.3.9)_  
-**PGWire** (PostgresSQL Wire Protocol): Data querying _(QuestDB >= 4.2.1)_  
-**HTTP**: Data ingestion and querying (JSON, CSV), health checks...  

### 3-tier storage
QuestDB stores data in a [three-tier architecture](https://questdb.com/docs/architecture/questdb-architecture) to improve performance and interoperability. It can run on your own infrastructure (BYOC).  

<img alt="QuestDb_tier_storages" src="https://github.com/user-attachments/assets/929a5e58-3c23-437c-b0f1-2484d494e73b" />

-**WAL**: One log per table, values are ordered by the _Sequencer_.  
-**Local Table Storage** (hot storage): The _TableWriter_ stores data by column (native binary format or Parquet). Duplicated values can be removed at this stage.  
-**Remote Object Storage** (cold storage): Uploading historical data to Parquet files on cloud/premise.

### Querying
In addition to support ANSI SQL, QuestDB implements extensions for [time series](https://questdb.com/docs/concepts/deep-dive/sql-extensions), [resampling](https://questdb.com/docs/query/sql/sample-by) and [aggregation](https://questdb.com/docs/query/functions/aggregation).  
Different benchmarks are available on this [blog](https://questdb.com/blog/?tag=comparison).

## II Demo presenting QuestDB with the new QWP protocol 
- Browser-based SQL client: [Web console](http://localhost:9000/index.html) 
- Python: [notebook](https://github.com/peracine/QuestDB/blob/main/QuestDB_demo.ipynb)  
- C#: [Demo tests](https://github.com/peracine/QuestDB/tree/main/BackEnd/QuestDB)  
 
**Web console**  
-Auto completion  
-Real time  
-Basique notebook/dashboard  
-AI friendly  

**Python**  
-Easy  
-Well integrated with Py eco-system (Pandas, Polars...)  

**C#**  
-Faster (2x write, >4x read than py)  
-Bigger ingestion capacity than arrow DF (>15x in our case)  
-Requires more coding, timestamps must be handled with care  

## III Open source vs Enterprise edition
For the [full comparison](https://questdb.com/enterprise).  
-Security: RBAC, user management, automatic incremental snapshot  
-Performance: Multi-host failover, replicas  
-Storage: Hot/cold tier (blob, parquet storage...), adavanced TTL policies

## IV Conclusion
+Good doc  
+Clients available in different languages (Py, C#, Java...)  
+Pandas/polars friendly  
+Data retention policies  
+SQL syntax slightly simplier than other providers (Timescale, Mongodb...) 

-Only string/symbol can be indexed  
-No TZ are preserved in timestamps  
-ADBC driver could improve performance and simplify the code (C#)