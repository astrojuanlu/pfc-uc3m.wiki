## Linux

~1. Install Anaconda Python 3.5 https://www.continuum.io/downloads#linux

~2. Create a new virtual environment:

```bash
$ conda create -n poliastro35 python=3.5
$ source activate poliastro35
(poliastro35) $
```

~3. Install required packages

`(poliastro35) $ conda install numpy scipy matplotlib numba astropy pytest`

~4. Install poliastro

~4.a. _No git_: Install poliastro current development version

`(poliastro35) $ pip install git+https://github.com/poliastro/poliastro.git`

~4.b. _Using git_: Clone latest poliastro development version and install it in develop mode

```bash
(poliastro35) $ git clone https://github.com/poliastro/poliastro.git
(poliastro35) $ cd poliastro
(poliastro35) $ pip install -e .
```

~5. Download the project

~5.a. _No git_: Download latest development version of the project from https://github.com/Juanlu001/pfc-uc3m/archive/master.zip

~5.b. _Using git_: Clone latest development version of the project

`(poliastro35) $ git clone https://github.com/Juanlu001/pfc-uc3m.git`

~6. Run tests

```bash
(poliastro35) $ cd pfc-uc3m
(poliastro35) $ py.test .
```