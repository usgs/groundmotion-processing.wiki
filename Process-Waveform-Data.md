The `process_waveforms` (or just `process` for short) subcommand reads in the raw data from the ASDF workspace files that were created by the `assemble` subcommand, and then applies the waveform processing steps that are specified the the config file (in the `processing` section). The processed waveforms are then added to the ASDF workspace file.

The process subcommand arguments are
```console
$ gmrecords process -h
usage: gmrecords process_waveforms [-h] [-e EVENTID [EVENTID ...]] [-l LABEL] [-n n]

optional arguments:
  -h, --help            show this help message and exit
  -e EVENTID [EVENTID ...], --eventid EVENTID [EVENTID ...]
                        Comcat event ID. If None (default) all events in project data directory
                        will be used.
  -l LABEL, --label LABEL
                        Processing label (single word, no spaces) to attach to processed files.
                        Defaults to the current time in YYYYMMDDHHMMSS format.
  -n n, --num-processes n
                        Number of parallel processes to run over events.
```
Note that specifying a label is useful if you plan to include multiple processing versions within a given project. We apply the default processing options in the following session
```console
$ gmrecords process
INFO 2021-01-07 19:33:12 | gmrecords.__init__: Logging level includes INFO.
--------------------------------------------------------------------------------
Project: __local__
	Conf Path: /Users/mrmanager/gmrecords_test/conf
	Data Path: /Users/mrmanager/gmrecords_test/data
--------------------------------------------------------------------------------
INFO 2021-01-07 19:33:12 | process_waveforms.main: Running subcommand 'process_waveforms'
INFO 2021-01-07 19:33:12 | process_waveforms.main: Processing tag: 20210108023312
INFO 2021-01-07 19:33:12 | process_waveforms.main: Processing 'unprocessed' streams for event ci38038071...
INFO 2021-01-07 19:33:12 | processing.process_streams: Stream: AM.RD29A.EN
INFO 2021-01-07 19:33:13 | processing.process_streams: Stream: CI.BFS.HN
INFO 2021-01-07 19:33:13 | processing.process_streams: Stream: CI.Q0046.HN
INFO 2021-01-07 19:33:14 | stationtrace.fail: snr_check
INFO 2021-01-07 19:33:14 | stationtrace.fail: Failed SNR check; SNR less than threshold.
INFO 2021-01-07 19:33:14 | stationtrace.fail: snr_check
INFO 2021-01-07 19:33:14 | stationtrace.fail: Failed SNR check; SNR less than threshold.
INFO 2021-01-07 19:33:14 | stationtrace.fail: snr_check
INFO 2021-01-07 19:33:14 | stationtrace.fail: Failed SNR check; SNR less than threshold.
INFO 2021-01-07 19:33:14 | processing.process_streams: Finished processing streams.
INFO 2021-01-07 19:33:14 | stream_workspace.addStreams: Adding waveforms for station RD29A
INFO 2021-01-07 19:33:14 | stream_workspace.addStreams: Adding waveforms for station BFS
INFO 2021-01-07 19:33:15 | stream_workspace.addStreams: Adding waveforms for station Q0046
No new files created.
```
Note that the log indicates that one of the traces failed the signal-to-noise ratio test. 