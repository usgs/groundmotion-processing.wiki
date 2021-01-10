After processing records it is often useful to review which streams failed and why. This can be done with the `generate_report` (or `report` for short) subcommand. It's arguments are
```console
$ gmrecords report -h
usage: gmrecords generate_report [-h] [-e EVENTID [EVENTID ...]] [-l LABEL]

optional arguments:
  -h, --help            show this help message and exit
  -e EVENTID [EVENTID ...], --eventid EVENTID [EVENTID ...]
                        Comcat event ID. If None (default) all events in project data directory
                        will be used.
  -l LABEL, --label LABEL
                        Processing label. If None (default) then we will diregard the unprocessed
                        label, and if there is only one remaining label then we will it. If there
                        are multiple remaining labels then we will prmpt you to select one.
```
To generate the report
```console
$ gmrecords report
INFO 2021-01-07 19:34:20 | gmrecords.__init__: Logging level includes INFO.
--------------------------------------------------------------------------------
Project: __local__
	Conf Path: /Users/mrmanager/gmrecords_test/conf
	Data Path: /Users/mrmanager/gmrecords_test/data
--------------------------------------------------------------------------------
INFO 2021-01-07 19:34:20 | generate_report.main: Running subcommand 'generate_report'
INFO 2021-01-07 19:34:21 | generate_report.main: Creating diagnostic plots for event ci38038071...
INFO 2021-01-07 19:34:33 | generate_report.main: Generating summary report for event ci38038071...

The following files have been created:
File type: Station map
	/Users/mrmanager/gmrecords_test/data/ci38038071/stations_map.png
File type: Moveout plot
	/Users/mrmanager/gmrecords_test/data/ci38038071/moveout_plot.png
File type: Summary report
	/Users/mrmanager/gmrecords_test/data/ci38038071/report_ci38038071.pdf
```
The report gives a 1-page per station summary. This includes:
 - the acceleration and velocity plots, 
 - the location where the signal and noise windows were split, 
 - the signal and noise spectra (raw and smoothed), and
 - a table of the processing steps applied to the record.
