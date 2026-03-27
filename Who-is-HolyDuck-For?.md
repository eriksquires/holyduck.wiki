As I wrote in the introduction, HolyDuck is built  around pain that I suffer from.  My work often looks like this:

1. Run big ETL jobs at night to incrementally load data to large tables, 
2. Run dbt models to run aggregations.  These often land in a schema for BI users.
3. During the day I focus on exploratory data analysis (EDA), model building and forecasting. 

As a result I have two classes of tables: 

- Big tables which are not updated during the day
- Small temp tables, local data stores, and aggregates which are actively modified 

So I'm in a situation where I functionally don't need multi-user write access to big fact tables, but do need multi-user read/write access to the final aggregates. 

HolyDuck solves all of my problems.  Further, the mixed join syntax means I can keep small dimension tables outside of DuckDB and attempt new aggregates, forecasts, time series etc. at mostly DuckDB speeds.  For instance, maybe I have a fact table of orders but want to change what city a region is in.  I can keep regions in InnoDB and run my query.  Essentially, if my team agrees to what is "read only" we can get all the multi-user concurrency and update features from InnnoDB while doing analytics at near DuckDB speed. 