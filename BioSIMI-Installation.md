## Pre-requisites and dependencies:

The BioSIMI-Python uses [bioscrape](https://github.com/ananswam/bioscrape/) to simulate biological circuits and reactions. Hence, all dependencies and prereqs for bioscrape need to be available for BioSIMI-Python. Refer to the [bioscrape wiki](https://github.com/ananswam/bioscrape/wiki) to install it along with all the other dependencies. 

In short, 64-bit version of Python 3, a C++ compiler and bioscrape should be installed.

### SBML and libsbml Python API

The BioSIMI-Python uses SBML models using the Python API. If you followed all the steps in Step 1 (bioscrape installation), then libsbml should already be installed on your machine. If not, visit this link to install python-libsbml according to the operating system. BioSIMI-Python uses Python 3 and SBML Level 3 Version 1 or above (however, older SBML version models can also be simulated). To install, for example, for Windows 64 bit, the following file needs to be downloaded and installed if python-libsbml is not installed on your machine, 
libSBML-5.16.0-win-py3.6-amd64.exe, the name is self-explainatory 

## Setup

Clone the Github repository for [BioSIMI-Python](https://github.com/BuildACell/txtlsim-python/). Make sure that your environment PATH variables for Python and libsbml are setup properly to ensure that there are no errors in running Python or libsbml. 

Note : 

For macOS, if the plot figure does not show but the code runs without error, then it might be the case that Python is not installed as a framework. With Anaconda, you would need to install python.app and then use pythonw to run all scripts.

```
conda install python.app
pythonw filename.py 
```

## Testing and Examples 

Visit the [Usage](https://github.com/BuildACell/txtlsim-python/wiki/BioSIMI-Usage/) page on this wiki to test the code and run some examples. 

To run the testing notebook, from the main package directory, run the command
```
jupyter notebook
```

and you should have a browser window open with a file system. Click on the file tutorial_modeling.ipynb to open the notebook for the tutorial on creating new SBML models. Hit Shift+Enter to execute the cells that have code in them. The file tutorial_interconnection.ipynb similarly has a tutorial on connecting and combining multiple SBML models together. 