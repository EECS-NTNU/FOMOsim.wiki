<!-- https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax -->

# Setup

You should login to _solstorm-login.iot.ntnu.no_. The following needs (in principal) only be executed once: 

1. Put the following in your _.bashrc_ on solstorm:

`module load Python/3.10.4-GCCcore-11.3.0` (or other python3 version)

2. Install the necessary python packages on solstorm:

`pip3 install shapely numpy progress matplotlib tensorflow geopy pandas sklearn gurobipy jsonpickle bigquery`

3. Clone the gitrepository on solstorm, and place the fomo-directory on /storage/users/$USER/

# Scripts

The cluster support is built with four scripts:

* **create_runs.py**: Creates the jobs to be distributed to the cluster.  Modify and run this script to generate the cluster jobs for your experiment. 
* **run_all.sh**: Distributes all jobs created with _create_jobs.py_ and runs them on the individual nodes.
* **run.py**: This script runs on all the individual compute nodes.  It is executed automatically by _run_all.sh_.  The script stores data from the run in a file called _output.csv_.  Modify this script to choose which data to store. 
* **visualise_runs.py**: Example of how to visualize the results from the cluster run.

# Usage

1. Modify _create_runs.py_ with the requirements of your experiment
2. On solstorm.iot.ntnu.no:
   1. Prework:
      - `$cd /storage/users/USER/fomo`
      - Make sure you initialize git. E.g.: `$ git init` and `$ git pull`
      - Potentially do a screen command:  `$ screen`
   2. Create the jobs like this:
      `$ python3 create_runs.py`
   3. Distribute and run all jobs like this:
      `$ ./run_all.sh -r <row> -n <comma separated list of node numbers for given row>`
   4. The results are stored in _output.csv_
3. Optionally visualize the results like this (on your PC):
   `$ python3 visualise_runs.py`