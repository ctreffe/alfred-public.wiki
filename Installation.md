# Installing Alfred on Windows

1. Download the latest version of Python 2.7 from [here](https://www.python.org/downloads/windows/).
2. Install Python 2.7 on your machine. During the installation process, make sure to choose **"Add python.exe to Path"**. The picture belows shows what the corresponding screen looks like. Apart from that, you can use the default settings for the installation. 

![Python Installation](http://www.the-experimenter.com/content/alfred/img/installation/python_installation.png)

3. Open the terminal with administrator privileges (search for `CMD` using the windows search and select "execute as administrator"). You should now see the following window:

![Terminal](http://www.the-experimenter.com/content/alfred/img/installation/windows_terminal.png)

4. Make sure that you have the latest version of the package manager pip installed by typing the code below into the terminal and pressing enter.
```bash
python -m pip install --upgrade pip
```
5. Install the required packages by typing the code below into the terminal and pressing enter.
```
pip install couchdb jinja2 pyside xmltodict flask
``` 
6. Install pymongo 2.6 by typing the code below into the terminal and pressing enter.
```bash
pip install pymongo==2.6
```
7. Download the latest version of Alfred from [here](http://www.e-scientifics.de/content/alfred/alfred-0.2b5.win32.msi) and install it using the default settings.

**Congratulations!** You have now succesfully installed Alfred on your machine.

# Installing Alfred on MacOs

1. Install Xcode from the AppStore. (**Note:** This is a big download (~6.5 GB) that can take a while even with a fast internet connection.)
2. Open the "terminal" app. You can find it by typing "terminal" into your spotlight search.
3. Install the homebrew package manager by executing the following command in terminal:
```bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
4. Install the latest version of Python 2.7 by executing the following command in terminal:
```bash
brew install python@2
```
5. Install the first batch of dependencies for Alfred by executing the following command in terminal:
```bash
brew install cmake gcc libpng libtiff freetype
```
6. Install the package qt 4 by executing the following commands in terminal. 
```bash
brew tap cartr/qt4
brew tap-pin cartr/qt4
brew install qt@4
```
(**Note**: This is an older version of the current qt package and comes with a security warning, because this version is not under active development anymore. Currently, there is no other way to install Alfred on your Mac but to use qt4. Were are working on a solution. )

```bash
brew install qt-webkit@2.3
```

7. Update the `pip` package and install `pyside` 1.2.2 by executing the following command in terminal:
```bash
pip install -U pip
pip install pyside==1.2.2
```
8. Update the `setuptools` package by executing the following command in terminal:
```bash
pip install -U setuptools
```
9. Install the `virtualenv` package and create a virtual python environment named **Alfred** by executing the following command in terminal:
```bash
pip install virtualenv
virtualenv --system-site-packages $HOME/.virtualenvs/alfred
```
10. Activate virtual environment
```bash
source $HOME/.virtualenvs/alfred/bin/activate
```

11. Install additional packages
```bash
pip install xmltodict jinja2 couchdb pymongo==2.6 flask
```

12. Complete installation of pyside.
```bash
pyside_postinstall.py -install
```

13. Download Alfred.tar and install
```bash
cd PATH-TO-FOLDER
python setup.py install
```

14. Download Test Experiment and test.
```bash
cd PATH-TO-FOLDER
python run.py
```



# Testing your Alfred Installation

Once you have installed Alfred, you should run a test experiment to make sure that nothing went wrong.

1. Download the test experiment from [here](http://www.e-scientifics.de/content/alfred/test_experiment.zip).
2. Execute the file **run.py**.

The experiment should start in a new window and look like this:


![Test Experiment](http://www.the-experimenter.com/content/alfred/img/installation/test_experiment.jpg)

