## Homebrew

`brew install python`

## Anaconda

`sudo mkdir /usr/local/ext/miniconda3` <br></br>
`sudo chmod -R 777 /usr/local/ext/miniconda3` <br></br>
`sudo chown -R <USER> /usr/local/ext/miniconda3` <br></br>

Follow these instructions:
____
`brew install wget` <br></br>
`wget https://repo.continuum.io/miniconda/Miniconda3-latest-MacOSX-x86_64.sh`  <br></br>
`bash Miniconda3-latest-MacOSX-x86_64.sh`  <br></br>
`rm ~/Miniconda3-latest-MacOSX-x86_64.sh`  <br></br>
`source ~/.profile`  <br></br>
`conda install anaconda`  <br></br>
`conda update --all`  <br></br>
____
[https://www.davidculley.com/installing-python-on-a-mac/](https://www.davidculley.com/installing-python-on-a-mac/)

The downloaded modules are stored in:

`/usr/local/ext/miniconda3/pkgs` <br></br>

## Setting virtual environment with Conda

`conda create --name myenv`

#### List environments

`conda info --envs`

#### Activation / Deactivation

`source activate myenv` <br></br>
`source deactivate`

## Using conda and pip together

[https://github.com/ContinuumIO/anaconda-issues/issues/1429#issuecomment-320117143](https://github.com/ContinuumIO/anaconda-issues/issues/1429#issuecomment-320117143)