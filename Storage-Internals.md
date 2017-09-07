Faktory uses RocksDB, an embedded key/value store written in C++ and maintained by Facebook for its storage engine.

## Data Design

Faktory uses a single Rocks database to hold all data but separates the data into column families (similar to tables in an RDBMS).  Currently the column families are:

* Working - current set of jobs in-progress, the Busy tab
* Process - current set of worker processes, the Busy tab
* Retries - jobs which have failed and are scheduled to retry in the future, the Retries tab
* Dead - jobs which have failed too often, the Dead tab
* Scheduled - jobs to be executed in the future, the Scheduled tab
* Queues - all enqueued jobs

The first two have significant memory caches in Faktory so the data can be referenced/modified quickly.

## Key Design

Since RocksDB is a key/value store, proper key design is necessary to ensure that frequent operations are fast.  The Retries/Scheduled/Dead key is "[RFC3339-timestamp]|[jid]", e.g. "2017-08-22T18:12:18.656816046Z|bbdeb994025e3ab6".  Since RFC3339 is sortable, the keys are naturally sorted according to when they are next "important".  The timestamp for Retries/Scheduled are when they next run.  The timestamp for the Dead entries are when they "expire" and should be deleted.  Since Faktory's scheduler thread is constantly checking for elements to process, the key layout makes this check very fast: it only needs to look at the timestamp in the key of the first element in the set.

Unfortunately the tradeoff is that arbitrary lookups in those sets are linear scans, e.g. "Find the retry data associated with jid 12937812398", unless we know the timestamp associated with that jid.