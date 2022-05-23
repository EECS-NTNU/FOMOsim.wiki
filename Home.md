# Download Sourcecode

Clone the git repository like this:

`$ git clone git@github.com:EECS-NTNU/fomo.git`

This requires that you have set up ssh keys on your github account. 

# Installation

Run the following command to install python dependencies:

`$ pip3 install shapely numpy sklearn progress pandas matplotlib networkx tensorflow openpyxl black==20.8b1 folium`

# Example Simulation

Look at the file `main.py`.  This file sets up an example simulation, runs it and visualizes the result.  On linux, go to the source code directory and execute the python script like this:

`$ ./main.py`

# Source Code Organization

The system is divided into the following main parts:

* Initial state generation (subdirectory `init_state`)
* Ideal state calculation (subdirectory `ideal_state`)
* Event simulator (subdirectory `sim`)
* Policy (subdirectory `policy`)
