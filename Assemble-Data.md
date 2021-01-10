The `assemble` subcommand collects the data in the `raw` directory and organizes it into an ASDF file. The subcommand arguments are:
```console
$ gmrecords assemble -h
usage: gmrecords assemble [-h] [-e EVENTID [EVENTID ...]] [-o]

optional arguments:
  -h, --help            show this help message and exit
  -e EVENTID [EVENTID ...], --eventid EVENTID [EVENTID ...]
                        Comcat event ID. If None (default) all events in project data directory
                        will be used.
  -o, --overwrite       Overwrite results if they exist.
```
We can simply run `assemble` without any arguments:
```console
$ gmrecords assemble
INFO 2021-01-06 20:55:51 | gmrecords.__init__: Logging level includes INFO.
--------------------------------------------------------------------------------
Project: __local__
	Conf Path: /Users/mrmanager/gmrecords_test/conf
	Data Path: /Users/mrmanager/gmrecords_test/data
--------------------------------------------------------------------------------
INFO 2021-01-06 20:55:51 | assemble.main: Running subcommand 'assemble'
[ci38038071 2018-08-29T02:33:28.330000Z 34.136 -117.775 5.5km M4.4 mw]
INFO 2021-01-06 20:55:51 | assemble.main: Number of events to assemble: 1
INFO 2021-01-06 20:55:51 | assemble.main: Starting event: ci38038071
3 StationStreams(s) in StreamCollection:
  3 StationTrace(s) in StationStream (passed):
    AM.RD29A.00.ENZ | 2018-08-29T02:32:58.232000Z - 2018-08-29T02:40:29.162000Z | 100.0 Hz, 45094 samples (passed)
    AM.RD29A.00.ENN | 2018-08-29T02:32:58.232000Z - 2018-08-29T02:40:29.162000Z | 100.0 Hz, 45094 samples (passed)
    AM.RD29A.00.ENE | 2018-08-29T02:32:58.232000Z - 2018-08-29T02:40:29.162000Z | 100.0 Hz, 45094 samples (passed)
  3 StationTrace(s) in StationStream (passed):
    CI.BFS..HNE | 2018-08-29T02:32:58.338393Z - 2018-08-29T02:40:28.328393Z | 100.0 Hz, 45000 samples (passed)
    CI.BFS..HNN | 2018-08-29T02:32:58.338393Z - 2018-08-29T02:40:28.328393Z | 100.0 Hz, 45000 samples (passed)
    CI.BFS..HNZ | 2018-08-29T02:32:58.338393Z - 2018-08-29T02:40:28.328393Z | 100.0 Hz, 45000 samples (passed)
  3 StationTrace(s) in StationStream (passed):
    CI.Q0046.01.HNE | 2018-08-29T02:32:58.330000Z - 2018-08-29T02:37:21.065000Z | 200.0 Hz, 52548 samples (passed)
    CI.Q0046.01.HNN | 2018-08-29T02:32:58.330000Z - 2018-08-29T02:37:21.065000Z | 200.0 Hz, 52548 samples (passed)
    CI.Q0046.01.HNZ | 2018-08-29T02:32:58.330000Z - 2018-08-29T02:37:21.065000Z | 200.0 Hz, 52548 samples (passed)

INFO 2021-01-06 20:55:52 | stream_workspace.addStreams: Adding waveforms for station RD29A
INFO 2021-01-06 20:55:52 | stream_workspace.addStreams: Adding waveforms for station BFS
INFO 2021-01-06 20:55:52 | stream_workspace.addStreams: Adding waveforms for station Q0046

The following files have been created:
File type: Workspace
	/Users/mrmanager/gmrecords_test/data/ci38038071/workspace.h5
```
The terminal message indicates the path to the ASDF workspace file that was created, and it can all be seen in the directory tree:
```console
$ tree .
.
├── conf
│   └── config.yml
└── data
    └── ci38038071
        ├── event.json
        ├── raw
        │   ├── AM.RD29A.00.ENE__20180829T023258Z__20180829T024028Z.mseed
        │   ├── AM.RD29A.00.ENN__20180829T023258Z__20180829T024028Z.mseed
        │   ├── AM.RD29A.00.ENZ__20180829T023258Z__20180829T024028Z.mseed
        │   ├── AM.RD29A.EN.png
        │   ├── AM.RD29A.xml
        │   ├── CI.BFS..HNE__20180829T023258Z__20180829T024028Z.mseed
        │   ├── CI.BFS..HNN__20180829T023258Z__20180829T024028Z.mseed
        │   ├── CI.BFS..HNZ__20180829T023258Z__20180829T024028Z.mseed
        │   ├── CI.BFS..LNE__20180829T023258Z__20180829T024028Z.mseed
        │   ├── CI.BFS..LNN__20180829T023258Z__20180829T024028Z.mseed
        │   ├── CI.BFS..LNZ__20180829T023258Z__20180829T024028Z.mseed
        │   ├── CI.BFS.HN.png
        │   ├── CI.BFS.xml
        │   ├── CI.Q0046.01.HNE__20180829T023258Z__20180829T024028Z.mseed
        │   ├── CI.Q0046.01.HNN__20180829T023258Z__20180829T024028Z.mseed
        │   ├── CI.Q0046.01.HNZ__20180829T023258Z__20180829T024028Z.mseed
        │   ├── CI.Q0046.HN.png
        │   └── CI.Q0046.xml
        └── workspace.h5
```