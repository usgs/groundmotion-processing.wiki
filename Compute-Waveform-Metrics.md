The `compute_waveform_metrics` (or `wm` for short) subcommand computes waveform metrics (such as spectral accelerations) and are added to the ASDF workspace file. The waveform metrics that are computed are defined in the `metrics` section of the conf file. The metrics are defined by intensity metric types (e.g., spectral acceleration vs duration) and intensity measure component (how the instrument components are combined). 
```console
$ gmrecords wm
INFO 2021-01-08 20:23:26 | gmrecords.__init__: Logging level includes INFO.
--------------------------------------------------------------------------------
Project: __local__
	Conf Path: /Users/mrmanager/gmrecords_test/conf
	Data Path: /Users/mrmanager/gmrecords_test/data
--------------------------------------------------------------------------------
INFO 2021-01-08 20:23:26 | compute_waveform_metrics.main: Running subcommand 'compute_waveform_metrics'
INFO 2021-01-08 20:23:26 | compute_waveform_metrics.main: Computing waveform metrics for event ci38038071...
INFO 2021-01-08 20:23:27 | compute_waveform_metrics.main: Calculating waveform metrics for AM.RD29A.EN...
INFO 2021-01-08 20:23:32 | compute_waveform_metrics.main: Calculating waveform metrics for CI.BFS.HN...
INFO 2021-01-08 20:23:37 | compute_waveform_metrics.main: Added waveform metrics to workspace files with tag '20210108023312'.
No new files created.
```
