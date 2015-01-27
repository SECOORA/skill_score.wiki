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
conda config --add channels rsignell
conda config --add channels ocefpaf
```

## Creating a virtual environments
(Download [req.txt](https://github.com/ioos/secoora/blob/master/req.txt))
```bash
venv=SECOORA
conda create --yes -n $venv --file req.txt python=2.7
source activate $venv
```

or re-adding miniconda to the path

```bash
export PATH=/$HOME/miniconda/bin:$PATH && source activate SECOORA
```

## Exit the virtual environmet
```bash
source deactivate
```