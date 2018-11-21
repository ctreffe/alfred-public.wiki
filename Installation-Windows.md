# Installing Alfred on Windows

1. Download the latest version of Python 2.7 from [here](https://www.python.org/downloads/windows/).
2. Install Python 2.7 on your machine. During the installation process, make sure to choose **"Add python.exe to Path"**. The picture belows shows what the corresponding screen looks like. Apart from that, you can use the default settings for the installation. 

![Python Installation](http://www.the-experimenter.com/content/alfred/img/installation/python_installation.png)

3. Open the terminal with administrator privileges (search for `CMD` using the windows search and select "execute as administrator"). You should now see the following window:

![Terminal](http://www.the-experimenter.com/content/alfred/img/installation/windows_terminal.png)

4. Make sure that you have the latest version of the package manager pip installed by typing the code below into the terminal and pressing enter.
```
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


# Testing your Alfred Installation

Once you have installed Alfred, you should run a test experiment to make sure that nothing went wrong.

1. Download the test experiment from [here](http://www.e-scientifics.de/content/alfred/test_experiment.zip).
2. Execute the file **run.py**.

The experiment should start in a new window and look like this:


![Test Experiment](http://www.the-experimenter.com/content/alfred/img/installation/test_experiment.jpg)


**Congratulations!** You have now succesfully installed Alfred on your machine.

# Installing Alfred on MacOs

1. Install **Xcode** from the AppStore. (**Note:** This is a big download (~6.5 GB) that can take a while even with a fast internet connection.)
2. Open the **terminal** app. You can find it by typing "terminal" into your spotlight search.
3. Install the **homebrew** package manager by executing the following command in terminal:
```bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
4. Install the latest version of **Python 2.7** and some **required packages** by executing the following commands in terminal:
```bash
brew install python@2
brew install cmake gcc libpng libtiff freetype
```
5. Install the package **qt 4** by executing the following commands in terminal. 
```bash
brew tap cartr/qt4
brew tap-pin cartr/qt4
brew install qt@4
```
At the end of the installation process, you get a little note, saying that **qt-webkit 2.3** was not installed due to security issues. Still, we need this component. To install it, execute the following command:
```bash
brew install qt-webkit@2.3
```
(**Note**: Currently, there is no other way to install Alfred on your Mac but to use qt4 and qt-webkit 2.3 in spite of potential security issues. Were are working on a solution.)

6. Update the **pip** package, install **pyside 1.2.2**, update the **setuptools** and install the package *virtualenv** by executing the following commands in terminal:
```bash
pip install -U pip
pip install pyside==1.2.2
pip install -U setuptools
pip install virtualenv
```
7. Create a virtual python environment named **Alfred** by executing the following command in terminal:
```bash
virtualenv --system-site-packages $HOME/.virtualenvs/alfred
```
8. Activate virtual environment by executing the following command in terminal:
```bash
source $HOME/.virtualenvs/alfred/bin/activate
```

9. Now we need to install **additional packages** and finish the installation of **pyside** *inside this virtual environment* with these commands:
```bash
pip install xmltodict jinja2 couchdb pymongo==2.6 flask
pyside_postinstall.py -install
```

10. We are now ready to **install Alfred**. First, download Alfred ([link: alfred-0.2b5.tar.gz](http://www.e-scientifics.de/content/alfred/alfred-0.2b5.tar.gz)) and extract the archive by double-clicking on it. Then **switch to the path** of your extracted folder in terminal and execute **setup.py** via python by pasting the following commands into terminal: (*Hint*: You can easily copy the path to the folder by right-clicking on it and then pressing the `option` key. Now you can see that `Copy "filename"` turns into `Copy "filenmae" as Pathname`.)
```bash
cd PATH-TO-FOLDER
python setup.py install
```

## Testing your Alfred installation
Now you should test your Alfred installation. Download the test experiment ([link: test_experiment.zip](http://www.e-scientifics.de/content/alfred/test_experiment.zip)) and extract the archive. Now, *inside your still activated Alfred virtual environment*, switch to the path of the extracted folder and execute **run.py** via python by pasting the following commans into terminal:
```bash
cd PATH-TO-FOLDER
python run.py
```

**Congratulations!** You have now succesfully installed Alfred on your machine.

The experiment should start in a new window and look like this:
![Test Experiment](http://www.the-experimenter.com/content/alfred/img/installation/test_experiment.jpg)

## Using Alfred in an IDE
If you use an IDE and need to configure your python interpreter you can find the correct python executable located under the following path:
```bash
~/.virtualenvs/alfred
```

## Activating the Alfred virtual environment in terminal
Otherwise, you can always enter the Alfred virtual environment by executing:
```bash
source $HOME/.virtualenvs/alfred/bin/activate
```
