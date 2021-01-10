There are two supported methods for installation: building from the source code, and installation via the conda package manager. Both of these methods make use of [conda](https://docs.conda.io/projects/conda/en/latest/index.html) virtual environments. 

### Installation with conda

This is the simpler method. To create a "gmprocess" virtual environment:
```console
$ conda create -n gmprocess gmprocess
```


### Installation from source

This requires that you have a c compiler installed.

```console
$ git clone https://github.com/usgs/groundmotion-processing.git
$ cd groundmotion-processing
$ bash install.sh
```
Optionally, you can also run tests using pytest:
```console
$ pytest .
```