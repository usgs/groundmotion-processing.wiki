The `compute_station_metrics` (or `sm` for short) subcommand computes station metrics (like epicentral distance) and add them to the ASDF workspace file. 
```console
$ gmrecords compute_station_metrics
INFO 2021-01-07 20:57:11 | gmrecords.__init__: Logging level includes INFO.
--------------------------------------------------------------------------------
Project: __local__
	Conf Path: /Users/mrmanager/gmrecords_test/conf
	Data Path: /Users/mrmanager/gmrecords_test/data
--------------------------------------------------------------------------------
INFO 2021-01-07 20:57:11 | compute_station_metrics.main: Running subcommand 'compute_station_metrics'
INFO 2021-01-07 20:57:11 | compute_station_metrics.main: Computing station metrics for event ci38038071...
INFO 2021-01-07 20:57:12 | compute_station_metrics.main: Calculating station metrics for AM.RD29A.EN...
INFO 2021-01-07 20:57:15 | compute_station_metrics.main: Calculating station metrics for CI.BFS.HN...
INFO 2021-01-07 20:57:19 | compute_station_metrics.main: Calculating station metrics for CI.Q0046.HN...
INFO 2021-01-07 20:57:23 | compute_station_metrics.main: Added station metrics to workspace files with tag '20210108023312'.
No new files created.
```