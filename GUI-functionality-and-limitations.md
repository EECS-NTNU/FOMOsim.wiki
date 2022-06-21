## GUI functionality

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
  * **Find stations and distances** can be used after selecting a city, and it will produce three textfiles `stations.txt`,  `stationsAll.txt` and `Distances.txt` in the sub directory `init_state\cityBike\data\<cityName>`. Currently `<cityName>` can be "Oslo" or "Utopia". The task is performed by the function `calcDistances(<cityName>)` from `parse.py`. `stationsAll.txt` contains all stations found in the tripdata, but the list is "washed" by removing stations that were _not_ used at 26. April 2022. The remaining _active_ stations are reported on `stations.txt` and are used in the simulations. The city **Utopia** is artificial, and used to speed up testing by providing small real or synthetic tripdata files instead of the the full trip data sets from Oslo CityBike. **Bergen** is not yet implemented.
* The **Set initial state section**
  * The section offers four ways to set an initial state for the simulations. 
    * **CityBike** is used for the given week number, entered in the field _Week no:_. For Oslo the week can be in the range 1..53. If the field is empty, 53 will be assumed.  For Utopia, week 48 is the only week number currently available. The button calls `get_initial_state` from `init_state.cityBike.parse.py` with hardwired default values for the last three parameters: `bike_class`("Bike"), `number_of_vans`(3), `random_seed`(1) 
    * Using **Entur** the _Week no_ field is not relevant. The button calls `get_initial_state` from `init_state.entur.scripts.py` with hardwired parameters with the same values as currently used in `main.py`.
    * The **US-init** button calls `get_initial_state` from `init_state.fosen_haldorsen.preprocess.py` with hardwired parameters with the same values as currently used in `main.py`, except that `init_hour` is set to 7. 
    * The **Test state** button is used for setting up small synthetic initial states. Currently it implements an all-to-all topology with 4 stations, equal travel times and scooter distribution. (See the code for further details). This and similar synthetic initial states can be useful during testing since their simplicity and regularity makes it easier to check if the traffic generated from simulation is correct. 
* The **Calculate target state section** is used to set the target state that is a part of any initial state used in a simulation. There are three alternatives
  * **Evenly** means that the target state is the same for all stations.
  * **Outflow** uses two values for the target state; _big_ or _small_. _Big_ is used for those stations with more departures than arrivals, while _small_ is used for the other stations. 
  * **US** ...**equal prob --- work in progress** ... ensures that the target state for a station is set such that the probability for
starvation is the same as the probability for congestion.

* The **save and load state** section
  * **Save state** will save the current initial state in JSON-format at a file `<name>.json` in the current directory where `<name>`is the text-string given in the input field. If `<name>` is not given, the filename `SavedState.json` will be used.
  * **Load state** will load the state saved at the filename given in the name field. If that file does not exist, you will get an `FileNotFoundError`.    

* **Simulation**
  * The four simulation parameters `Start-day`,  `Start-hour`,  `#days` and `#hours` have default values 1, 12, 0 and 2, but can all be changed by the user. Day 0 is Monday, start hour must be in the range 0..23
  * **Select policy:** is a menu where you must select one policy before simulation is allowed. The policies are:
    * _DoNothing_: No service vans
    * _Random_: The service vans do random operations
    * _FH greedy_: Greedy algorithm from Fosen and Haldorsen
    * _HHS greedy_: Greedy algorithm from Haflan, Haga and Spetalen
    * _FH_: Gurobi-based optimization algorithm from Fosen and Haldorsen
  * **Logg traffic** is a tick-box for selecting detailed logging of a simulation. The loggfile is a .txt file placed in folder `GUI/loggFiles` with a time stamp in the filename.

* **Replay script section**
  * While using the GUI the actions are logged to a scriptfile named `sessionScript.txt` in folder `GUI/scripts`. This file is in a format that allows replaying it using the **replay script** button. When pressed, a window pops up and you must press the **Load script names** button to see the available scripts from folder `GUI/scripts`. Pressing **confirm** starts the replay of the actions in the script.

## Limitations in current prototype

* yes, there are
* more


 

