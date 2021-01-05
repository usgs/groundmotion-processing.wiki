The `eqprocess` command line program makes use of "projects". A project simply defines a data directory and a configuration file, and you can configure as many projects as you want. The first time you run the `eqprocess` command you will be prompted to create project, but you can also create a new one any time using the `projects` subcommand with the `-c` flag for "create" and you will be prompted to enter some basic information:
```
$ eqprocess projects -c
INFO 2021-01-04 13:40:15 | eqprocess.__init__: Logging level includes INFO.
INFO 2021-01-04 13:40:15 | projects.main: Running subcommand 'projects'
Please enter a project title: default
You will be prompted to supply two directories for this project:
 - A *config* path, which will store the gmprocess config files.
 - A *data* path, under which will be created directories for each
   event processed.
Please enter the conf path: [/Users/mrmanager/gmprocess_projects/default/conf]
Please enter the data path: [/Users/mrmanager/gmprocess_projects/default/data]

Created project: Project: default
	Conf Path: /Users/emthompson/gmprocess_projects/default/conf
	Data Path: /Users/emthompson/gmprocess_projects/default/data
Please enter your name and email. This informaitn will be added to the config file and reported in the provenance of the data processed in this project.
	Name: Mr Manager
	Email: mrmanager@gmprocess.org
```

To see all of the `assemble` arguments, you can use the help flag:
```
$ eqprocess projects -h
usage: eqprocess projects [-h] [-l] [-s PROJECT] [-c] [-d PROJECT]

optional arguments:
  -h, --help            show this help message and exit
  -l, --list            List all configured eqprocess projects.
  -s PROJECT, --switch PROJECT
                        Switch from current project to PROJECT.
  -c, --create          Create a project and switch to it.
  -d PROJECT, --delete PROJECT
                        Delete existing project PROJECT.
```
