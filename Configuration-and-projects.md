The `gmrecords` command line program makes use of "projects". A project simply defines a data directory and a configuration file, and you can configure as many projects as you want, and it is possible for projects to share config directories. There are two ways to manage projects:
  1. By "initializing" a directory (with `gmrecords init`). This will create `conf` and `data` subdirectories. When the `gmrecords` command is called from this project directory, it will use these subdirectories to manage data and the configuration options. We refer to these projects as ***directory projects***. 
  2. By creating projects (with `gmrecords projects -c`) for which the data and config files can be set to any arbitrary directory on your system. These projects can be selected for use with the `gmrecords` command regardless of the directory where the command is invoked. We refer to these projects as ***system-level projects***.

If you run the `gmrecords` command in a directory that is not a *directory project*, and you have not configured any *system-level* projects, then you will be prompted to create project. You will be given the option to create a directory or system-level project. 

This is an example session for creating a *directory project*:
```console
$ gmrecords init
INFO 2021-01-06 16:38:40 | gmrecords.__init__: Logging level includes INFO.
INFO 2021-01-06 16:38:40 | init.main: Running subcommand 'init'

Created project: Project: local
	Conf Path: /Users/mrmanager/test_gmrecords/conf
	Data Path: /Users/mrmanager/test_gmrecords/data
Please enter your name and email. This information will be added
to the config file and reported in the provenance of the data
processed in this project.
	Name: Mr Manager
	Email: mrmanager@gmrpocess.org
```

This is an example session for creating a *system-level project*:
```console
$ gmrecords projects -c
INFO 2021-01-06 16:41:21 | gmrecords.__init__: Logging level includes INFO.
INFO 2021-01-06 16:41:21 | projects.main: Running subcommand 'projects'
Please enter a project title: default
You will be prompted to supply two directories for this project:
 - A *config* path, which will store the gmprocess config files.
 - A *data* path, under which will be created directories for each
   event processed.
Please enter the conf path: [/Users/mrmanager/gmprocess_projects/default/conf]
Please enter the data path: [/Users/mrmanager/gmprocess_projects/default/data]

Created project: Project: default
	Conf Path: /Users/mrmanager/gmprocess_projects/default/conf
	Data Path: /Users/mrmanager/gmprocess_projects/default/data
Please enter your name and email. This informaitn will be added
to the config file and reported in the provenance of the data
processed in this project.
	Name: Mr Manager
	Email: mrmanager@gmprocess.org
```

To see all of the `projects` arguments, you can use the help flag:
```console
$ gmrecords projects -h
usage: gmrecords projects [-h] [-l] [-s PROJECT] [-c] [-d PROJECT]

optional arguments:
  -h, --help            show this help message and exit
  -l, --list            List all configured gmrecords projects.
  -s PROJECT, --switch PROJECT
                        Switch from current project to PROJECT.
  -c, --create          Create a project and switch to it.
  -d PROJECT, --delete PROJECT
                        Delete existing project PROJECT.
```
