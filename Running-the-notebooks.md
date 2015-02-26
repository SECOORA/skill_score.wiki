# Installing miniconda

## Download the latest version

```bash
url=http://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh
wget $url -O miniconda.sh
chmod +x miniconda.sh
```

## Install, add to path and update

```bash
./miniconda.sh -b
export PATH=/$HOME/miniconda/bin:$PATH
conda update --yes conda
```

If miniconda will be your main python you should consider adding the line

`export PATH=/$HOME/miniconda/bin:$PATH`

 to your `.bashrc` or similar.

## Adding channels
```bash
conda config --set show_channel_urls True
conda config --add channels ioos -f
```

## Creating a virtual environments
```bash
wget https://raw.githubusercontent.com/ioos/secoora/master/req.txt
venv_name=SECOORA
conda create --yes -n $venv_name --file req.txt python=2.7
source activate $venv_name
```

In case miniconda is not your main python, create an alias to add miniconda to the path and load the virtual environment with the command below.

```bash
export PATH=/$HOME/miniconda/bin:$PATH && source activate SECOORA
```

## Exiting the virtual environment
```bash
source deactivate
```

## Deleting the virtual environment
```bash
conda remove --all -n SECOORA
```