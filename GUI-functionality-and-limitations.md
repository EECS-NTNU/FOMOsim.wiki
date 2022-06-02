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
  * **Find stations and distances** can be used after selecting a city, and it will produce three textfiles `stations.txt`,  `stationsAll.txt` and `Distances.txt` in the sub directory `init_state\cityBike\data\cityName`. Currently cityName can be "Oslo" or "Utopia". The task is performed by the function `calcDistances(cityName)` from `parse.py`. `stationsAll.txt` contains all stations found in the tripdata, but the list is "washed" by removing stations that were _not_ used at 26. April 2022. The remaining _active_ stations are reported on `stations.txt` and are used in the simulations. The city **Utopia** is artificial, and used to speed up testing by providing small real or synthetic tripdata files instead of the the full trip data sets from Oslo CityBike. **Bergen** is not yet implemented.
* The **Set initial state section**
  * The section offers three ways to set an initial state for the simulations. 
    * **Fosen & Haldorsen** is used for the given week number, entered in the field _Week no:_. For Oslo the week can be in the range 1..53. If the field is empty, 53 will be assumed.  For Utopia, week 48 is the only week number currently available. The button calls `get_initial_state` from `init_state.cityBike.parse.py` with hardwired default values for the last three parameters: `bike_class`("Bike"), `number_of_vans`(1), `random_seed`(1) 
    * For **Haflan, Haga & Spetalen** the _Week no_ field is not relevant. The button calls `get_initial_state` from `init_state.entur.scripts.py` with hardwired parameters with the same values as used in `main.py`.  
    * The **Test state** button is used for setting up small synthetic initial states. Currently it implements an all-to-all topology with 4 stations, equal distances, speeds and probabilities. This and similar synthetic initial states can be useful for testing since their simplicity and regularity makes it easier to check if the traffic generated from simulation is correct. 
* The **Calculate target state section**
  * ... **to be continued**


## Limitations in current prototype

* 
