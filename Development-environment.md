## Linux

~1. Install Anaconda Python 3.6 https://www.continuum.io/downloads#linux

~2. Download latest development version of the project from https://github.com/Juanlu001/pfc-uc3m/archive/master.zip

~3. Create the virtual environment:

```bash
$ cd pfc-uc3m
$ conda env create  # Will read environment.yml
$ source activate pfc36
(pfc36) $
```

~4. Run tests (~10 minutes)

```bash
(pfc36) $ cd pfc-uc3m
(pfc36) $ pytest -vvv
```

To run them in parallel (~4 minutes with multi-core CPU):

```bash
(pfc36) $ conda install pytest-xdist -c conda-forge
(pfc36) $ pytest -n auto -vvv
```