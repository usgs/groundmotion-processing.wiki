For the purpose of this wiki, we will be working with a directory project. After you have run `gmrecords init` in a directory, it will have the following structure:
```console
$ tree .
.
├── conf
│   └── config.yml
└── data
```
To speed up and simplify this example, please edit `config.yml` to reduce the default search radius to 0.2 deg:
```yml
  FDSNFetcher:
    radius: 0.2
```
The arguments for the `download` subcommand are described with the `help` option
```console
$ gmrecords download -h
usage: gmrecords download [-h] [-e EVENTID [EVENTID ...]] [-t TEXTFILE]
                          [--info ID TIME LAT LON DEPTH MAG MAG_TYPE]

optional arguments:
  -h, --help            show this help message and exit
  -e EVENTID [EVENTID ...], --eventid EVENTID [EVENTID ...]
                        Comcat event ID. If None (default) all events in project data directory
                        will be used.
  -t TEXTFILE, --textfile TEXTFILE
                        Text file containing lines of ComCat Event IDs or event information (ID
                        TIME LAT LON DEPTH MAG).
  --info ID TIME LAT LON DEPTH MAG MAG_TYPE
                        Single event information as ID TIME(YYYY-MM-DDTHH:MM:SS) LAT LON DEP MAG.
```
For this exercise, we will simply select a single event using the `-e` flag. We have clipped out much of the session log here that simply gives verbose information about FDSN connections
```console
$ gmrecords download -e ci38038071
INFO 2021-01-06 20:13:59 | gmrecords.__init__: Logging level includes INFO.
--------------------------------------------------------------------------------
Project: __local__
	Conf Path: /Users/mrmanager/gmrecords_test/conf
	Data Path: /Users/mrmanager/gmrecords_test/data
--------------------------------------------------------------------------------
INFO 2021-01-06 20:13:59 | download.main: Running subcommand 'download'
INFO 2021-01-06 20:14:00 | download.main: Number of events to download: 1
INFO 2021-01-06 20:14:00 | download.main: Starting event: ci38038071
...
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
```
The `download` subcommand organizes data into a `raw` directory, within an event directory (named as the event id), within the project's data directory. The downloaded data can be see in the directory tree
```console
$ tree .
.
├── conf
│   └── config.yml
└── data
    └── ci38038071
        ├── event.json
        └── raw
            ├── AM.RD29A.00.ENE__20180829T023258Z__20180829T024028Z.mseed
            ├── AM.RD29A.00.ENN__20180829T023258Z__20180829T024028Z.mseed
            ├── AM.RD29A.00.ENZ__20180829T023258Z__20180829T024028Z.mseed
            ├── AM.RD29A.EN.png
            ├── AM.RD29A.xml
            ├── CI.BFS..HNE__20180829T023258Z__20180829T024028Z.mseed
            ├── CI.BFS..HNN__20180829T023258Z__20180829T024028Z.mseed
            ├── CI.BFS..HNZ__20180829T023258Z__20180829T024028Z.mseed
            ├── CI.BFS..LNE__20180829T023258Z__20180829T024028Z.mseed
            ├── CI.BFS..LNN__20180829T023258Z__20180829T024028Z.mseed
            ├── CI.BFS..LNZ__20180829T023258Z__20180829T024028Z.mseed
            ├── CI.BFS.HN.png
            ├── CI.BFS.xml
            ├── CI.Q0046.01.HNE__20180829T023258Z__20180829T024028Z.mseed
            ├── CI.Q0046.01.HNN__20180829T023258Z__20180829T024028Z.mseed
            ├── CI.Q0046.01.HNZ__20180829T023258Z__20180829T024028Z.mseed
            ├── CI.Q0046.HN.png
            └── CI.Q0046.xml
```
Note that the raw directory contains miniseed files and StationXML files that were downloaded from FDSN services. Additionally, the PNG files are plots of the raw data. 