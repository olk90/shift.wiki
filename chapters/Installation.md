Currently no dedicated download packages are be provided. To install the app on
a local machine, you have to checkout the repository, setup a virtual
environment and create an executable file by running the proper build script
(depending on your operating system). This page will provide a step-by-step
guide to get the program running on your machine.

## Preparations

First of all you need to make sure, that these software packages are installed
on your local computer:

1. Python 3 (shift has been developed and tested with version 3.10)
   - Installation files for various operating systems can be found at [python.org](https://www.python.org/downloads/)
   - In most Linux distributions Python is also avaliabe in their package managers
2. Git
   - Installation files for various operating systems can be found at [git-scm.com](https://git-scm.com/downloads)
   - In most Linux distributions Git is also avaliabe in their package managers

## Checkout the Repository

Open a terminal session and navigate to your preferred install location and run:

```sh
git clone https://github.com/olk90/shift.git
cd shift
```

## Setup a Virtual Environment

After downloading the sources, set up a virtual
environment within the directory and install the requirements:

### Unix/Linux

```sh
# create environment
python -m venv venv

# activate it
source venv/bin/activate

# install requirements
pip install -r requirements.txt
```

### Windows

On Windows you have to make sure, that `virtualenv` is installed on the machine
as well. How to do that is described on
[mothergeo-py.readthedocs.io](https://mothergeo-py.readthedocs.io/en/latest/development/how-to/venv-win.html#install-virtualenv).

```bat
Rem create environment
virtualenv --python python venv

Rem activate it
.\venv\Scripts\activate

Rem install requirements
pip install -r requirements.txt
```

#### IMPORTANT:

To create the environment with `--python python`, Python must be added properly
to the PATH variable! If this is not the case, use the argument `--python
C:\Absolute\path\to\python.exe` instead. Where to find it is described
[here](https://mothergeo-py.readthedocs.io/en/latest/development/how-to/venv-win.html#where-s-my-python).

##  Run the `build` Script

For both, Linux (`build.sh`) and Windows (`build.bat`) a build script is
provided. Depending on your operating system execute the porper one. **Note that
in both cases the virtual environment must remain activated.** This will result
in the creation of a subdirectory called `dist/shift`. In there the executable
program is stored.

## Launch the App

In the aforementioned subdirectory `dist/shift` the executable file `shift`
(`shift.exe` for Windows) is located. The app will launch by double clicking
this file or by running it directly via the command line.
