My IT career started in Performance Engineering so you'd think I'd have benchmarks for you already.  I don't.  I'm honestly having a bit of a problem trying to decide how to structure them in any meaningful way. HolyDuck's performance for analytics is a sliding scale.  At best it's as fast as a warmed up DuckDB instance.  At worst it's InnoDB.  How slow it gets has to do with how much InnoDB data you are joining, but wait, it's more complicated than that. 

In addition to allowing for multi-engine table joins HolyDuck also aggressively caches InnoDB data per session, from entire tables to partial result sets. 

As a result of this, HolyDuck performance may seem rather dynamic.  Your first queries in the morning will be slow, but if you keep your connection open it WILL speed up. 

If I put off benchmarking for a while it's not that I'm afraid of the results, I'm just a little stuck planning results that will be meaningful to you. 