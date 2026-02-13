#   Understanding Database Connection Pooling in pdr_run (SQLAlchemy QueuePool)


  This entry explains how pdr_run manages database connections, particularly in parallel execution scenarios, and
  how `pool_size` and `max_overflow` settings are crucial for stability and scalability.


##   1. Introduction to `pool_size` and `max_overflow`


  When pdr_run connects to a relational database (like MySQL), it uses SQLAlchemy's connection pooling mechanism,
  specifically QueuePool. A connection pool manages a set of active and idle database connections, reusing them
  rather than opening and closing a new connection for every database operation. This significantly improves
  performance.


   * `pool_size`: This parameter defines the fixed number of connections that the pool will maintain. These
     connections are kept open and ready for use, even if they are currently idle.
   * `max_overflow`: This parameter defines the number of additional connections that the pool can temporarily
     create beyond pool_size if all existing connections in the pool are currently in use. Once the demand
     subsides, these overflow connections are eventually closed.
   * `pool_timeout`: The maximum number of seconds to wait for a connection to become available from the pool if
     none are currently free and the pool has reached `pool_size + max_overflow`.

##  2. The Impact of Multiprocessing (`joblib.Parallel`)


  pdr_run utilizes joblib.Parallel for parallel execution of model jobs. On Linux systems, joblib typically uses
  the fork method to create new worker processes. This has a significant implication for connection pooling:


   * "Singleton Per Process": While pdr_run employs a singleton pattern for the DatabaseManager, when processes are
     forked, each child worker process receives its own independent copy of the DatabaseManager and its associated
     SQLAlchemy engine and connection pool.
   * Multiple Connection Pools: This means if you run N workers, you effectively have N separate QueuePool
     instances, each managing its own set of connections to the database.

##   3. Why Conservative Defaults are Essential


  Given the "singleton per process" behavior:


   * Initial Problem: The previous default settings (e.g., `pool_size=20, max_overflow=30`) were designed more for a
     single application instance. With N workers, this could quickly lead to N * (20 + 30) = N * 50 potential
     connections. Even a small number of workers (e.g., 5 workers) could attempt to open 250 connections, often
     exceeding a database server's `max_connections` limit.
   * The Fix: To prevent database overload (`sqlalchemy.exc.TimeoutError` or "too many connections" errors), the
     default `pool_size` and `max_overflow` were made much more conservative (e.g., `pool_size=5, max_overflow=5`). These
     values define the connection capacity per worker process.


##   4. Total Connections and Scalability

  The total number of connections that pdr_run will open to the database scales linearly with the number of worker
  processes:

  Total Max Connections = Number_of_workers × (`pool_size` + `max_overflow`)


  Example (with new defaults):
   * 4 workers × (5 `pool_size` + 5 `max_overflow`) = 4 × 10 = 40 total connections.
   * 10 workers × (5 `pool_size` + 5 `max_overflow`) = 10 × 10 = 100 total connections.
   * 100 workers × (5 `pool_size` + 5 `max_overflow`) = 100 × 10 = 1000 total connections.


##   5. When to Adjust pool_size and max_overflow for Many Workers


  The current default of (5, 5) is a safe starting point. However, if you plan to use a large number of workers
  (e.g., tens or hundreds) or deploy to a computing cluster with a strict `max_connections` limit on the database
  server, you must adjust these parameters.

##   Best Practices for Scaling:


   1. Know Your Database's `max_connections` Limit: Before running pdr_run with many workers, find out the
      max_connections setting of your target database server. (e.g., SHOW VARIABLES LIKE 'max_connections'; in
      MySQL). This is your absolute upper bound.
   2. Calculate Required Capacity: Determine the maximum number of connections pdr_run will open with your chosen
      number of workers: N_workers × (pool_size + max_overflow).
   3. Stay Below the Limit: Ensure your calculated Total Max Connections is well below the database server's
      max_connections limit (leave a buffer for other applications or administrative tasks).
   4. Tune for Performance:
       * If your workers perform many frequent, short database operations, a slightly higher pool_size per worker
         might be beneficial.
       * If database operations are infrequent or sparse, you can set `pool_size=1` or 2 with a small max_overflow (1
         or 2) to minimize idle connections.
       * A very common pattern for workers is `pool_size=1`, `max_overflow=2` for a total of 3 connections per worker.

###   How to Change the Parameters:


  You can override the default `pool_size` and `max_overflow` settings (defined in `pdr_run/config/default_config.py`)
  using your my_config.yaml:

``` yaml  
   1 # my_config.yaml
   2 database:
   3   pool_size: 2      # Adjusted for a specific deployment
   4   max_overflow: 1   # Adjusted for a specific deployment
```


  (Future improvement: These parameters could also be made configurable via environment variables for easier
  command-line overrides without modifying YAML files directly.)


  Monitoring:
  Always monitor your database connections (e.g., mysql -u <user> -p -e "SHOW STATUS LIKE 'Threads_connected';")
  during test and production runs to ensure that connection usage aligns with your expectations and limits.


