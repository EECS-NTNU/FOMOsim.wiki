# Download Sourcecode

Clone the git repository like this:

`$ git clone git@github.com:EECS-NTNU/fomo.git`

This requires that you have set up ssh keys on your github account. 

# Installation

On Linux, run the following commands to install python dependencies:

`$ sudo apt install python3-tk libasound2-dev python3-pil.imagetk`

`$ pip3 install shapely numpy progress matplotlib tensorflow geopy pandas sklearn gurobipy PySimpleGUI beepy jsonpickle`

On Windows (Win 10, or Win 11), the code is running with the following setup:
* Python 3.9.6 64-bit (Other variants may work, but do not use 3.10)
* In the file `gleditsch_hagen.py` under subdirectory `policies` the Java Virtual Machine (JVM) is started by `jpype` and sincethe `jar` files are located differently under linux and windows you must pick up the name of your computer by `gethostname()` and extend the if-test
* Visual Studio Code with standard setup for python. It provides excellent editor and debugging functionalities. The same pip3 install commands are run from the VS code terminal

# Example Simulation

Look at the file `main.py`.  This file sets up an example simulation, runs it and visualizes the result.  On Linux, go to the source code directory and execute the python script like this:

`$ ./main.py`

Using Windows and VS code, open `main.py` and press F5 to start with debugging, or Ctrl+F5 to start without debugging.

# Source Code Organization

The system is divided into the following main parts:

* Global settings (file `settings.py`)
* Initial state generation (subdirectory `init_state`)
* Ideal state calculation (subdirectory `ideal_state`)
* Event simulator (subdirectory `sim`)
* Policy (subdirectory `policy`)
* Visualization (subdirectory `visualization`)
* GUI dashboard (subdirectory `GUI`)

## Implementing a new Policy

Create a class that inherits the Policy class found in `policy/policy.py`.  The `get_best_action()` method must be reimplemented by your subclass and is responsible for returning the next action for the given service vehicle.  The method gets a reference to the simulator object, from which all simulator state can be obtained. 

Some useful functions and objects found through the simulator object:
* `simul.day()`: Return current day
* `simul.hour()`: Return current hour
* `simul.state`: State-object representing the entire city bike state (`sim/State.py`)
* `simul.state.vehicles`: List of all service vehicles (`sim/Vehicle.py`)
* `simul.state.stations`: List of all stations (`sim/Station.py`)
* `simul.state.depots`: List of all depots (`sim/Depot.py`)
* `simul.state.get_all_scooters()`: List of all bikes and electric scooters (`sim/Bike.py` and `sim/Scooter.py`)
* `simul.state.get_distance()`: Get distance between two stations
* `simul.state.get_trip_speed()`: Get average bike speed between two stations

## Investigating Simulation Results

Your simulation object has a member `metrics` (sim/Metric.py) where various data about the simulation is collected. 

# Using the GUI dashboard (optional)

The dashboard was developed as an aid for testing of various simulators and components. It is currently an incomplete prototype, and can be modified and extended after concrete wishes from users. Many of the FOMO simulator operations take several minutes, and for operations that take more than 1-2 seconds a sound signal is given upon completion. The flag `settings.USER_INTERFACE_MODE` must be set to `"GUI"` to start the dashboard.

__IMAGE of GUI will appear here__

* The **Fast-Track**-button can be used during development for testing your own code in the "dashboard-environment"
* The **`main.py`**-button is used to escape from the GUI and continue executing `main.py`. (The flag `settings.USER_INTERFACE_MODE` set to `"CMD"` can be used to skip the GUI entirely) 
* The **Exit**-button terminates the simulator.
* **Main user feedback** is given below these buttons. Light blue text is used to warn lengthy operations, orange to give error messages, and light green to inform about success. Some error messages are currently only given in the terminal (console).
* The **Download Oslo trips section** is used for downloading historical data in JSON format from Oslo City Bike `https://data.urbansharing.com/oslobysykkel.no/trips/v1/` to a local folder `init_state/cityBike/data/Oslo/tripData`.  
  *  The current implementation numbers the 35 months from April 2019 to February 2022 as 1..35. Months to download are specified in input fields _From:_ and _To:_. 
  * The **All Oslo**-button prefills these fields with 1 and 35 
  * **Clear** clears those fields
  * **Download Oslo** starts the downloading. Progress is shown in terminal (console)
* The **Select city section**
  * **Find stations and distances** can be used after selecting a city, and it will produce two textfiles `stations.txt` and `Distances.txt` in the subdirectory `init_state\cityBike\data\cityName`. Currently cityName can be "Oslo" or "Utopia". The task is performed by the function `calcDistances(cityName)` from `parse.py`. The city **Utopia** is artificial, and used to speed up testing by providing small real or synthetic tripdata files instead of the the full trip data sets from Oslo CityBike. **Bergen** is not yet implemented.
* The **Set initial state section**
  * The section offers three ways to set an initial state for the simulations. 
    * **Fosen & Haldorsen** is used for the given week number, entered in the field _Week no:_. For Oslo the week can be in the range 1..53. If the field is empty, 53 will be assumed.  For Utopia, week 48 is the only week number currently available. The button calls `get_initial_state` from `init_state.cityBike.parse.py` with hardwired default values for the last three parameters: `bike_class`("Bike"), `number_of_vans`(1), `random_seed`(1) 
    * For **Haflan, Haga & Spetalen** the _Week no_ field is not relevant. The button calls `get_initial_state` from `init_state.entur.scripts.py` with hardwired parameters with the same values as used in `main.py`.  
    * The **Test state** button is used for setting up small synthetic initial states. Currently ... **to be continued**

## Source code organization

The GUI dashboard subsystem consists of the following main parts:

* GUI main loop (file `dashboard.py`)
* GUI layout (file `GUI_layout.py`)
* GUI command and script handler (file `script.py`)
* GUI helper functions (file `GUIhelpers.py`)
* script storage (subdirectory `scripts`)
* logg-file storage (file `loggFiles`)

## Limitations in current prototype

* 




