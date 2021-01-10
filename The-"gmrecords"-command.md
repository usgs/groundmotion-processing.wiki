The `gmrecords` command is the main way to use this code from the command line. There are numerous subcommands, which are described by the help for the `gmrecords` command:
```console
$ gmrecords -h
usage: gmrecords [-h] [-d | -q] [-v] <command> <aliases> ...

gmp is a program for retrieving and processing ground motion records, as well as exporting
commonly used station and waveform parameters for earthquake hazard analysis.

optional arguments:
  -h, --help            show this help message and exit
  -d, --debug           Print all informational messages.
  -q, --quiet           Print only errors.
  -v, --version         Print program version.

Subcommands:
  <command> (<aliases>)
    assemble            Assemble raw data and organize it into an ASDF file.
    compute_station_metrics (sm)
                        Compute station metrics.
    compute_waveform_metrics (wm)
                        Compute waveform metrics.
    download            Download data and organize it in the project data directory.
    export_failure_tables (ftables)
                        Export failure tables.
    export_metric_tables (mtables)
                        Export metric tables.
    export_provenance_tables (ptables)
                        Export provenance tables.
    export_shakemap (shakemap)
                        Export files for ShakeMap input.
    generate_regression_plot (regression)
                        Generate multi-event "regression" plot.
    generate_report (report)
                        Generate summary report (latex required).
    init                Initialize the current directory as a gmprocess project directory.
    process_waveforms (process)
                        Process waveform data.
    projects (proj)     Manage gmrecords projects.
```
Note that many of the subcommands include aliases for more concise command line calls. 

Each subcommand also has it's own arguments, which are described by their help entry. For example:
```console
$ gmrecords assemble -h
usage: gmrecords assemble [-h] [-e EVENTID [EVENTID ...]] [-t TEXTFILE]
                          [--info ID TIME LAT LON DEPTH MAG MAG_TYPE] [-d DATA_SOURCE] [-o]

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
  -d DATA_SOURCE, --data-source DATA_SOURCE
                        Where to look for data. If None (default), assemble raw data already
                        present in the project directory; If "download", use online data fetches;
                        Or provide a path to a directory containing data
  -o, --overwrite       Overwrite results if they exist.
```

More details on each subcommand are given in the respective subsections. 