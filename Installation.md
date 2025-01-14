# Download Sourcecode

Clone the git repository like this:

`$ git clone git@github.com:EECS-NTNU/fomo.git`

This requires that you have set up ssh keys on your github account. 

# Installation

On Linux, run the following commands to install python dependencies:

`$ sudo apt install python3-tk libasound2-dev python3-pil.imagetk`

You should probable create (and activate) a python venv, and then install the following packages:

`$ pip3 install shapely numpy progress matplotlib tensorflow geopy pandas gurobipy PySimpleGUI beepy jsonpickle bigquery attr contextily geopandas`

On Windows (Win 10, or Win 11), the code is running with the following setup:
* Python 3.9.6 64-bit (Other variants may work, but do not use 3.10)
* Visual Studio Code with standard setup for python. It provides excellent editor and debugging functionalities. The same pip3 install commands are run from the VS code terminal

