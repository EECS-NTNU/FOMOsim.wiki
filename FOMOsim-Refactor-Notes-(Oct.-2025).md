# FOMOsim Refactor Notes (Oct. 2025)
Recently, FOMOSim has gone through a major refactoring process involving the merging of the "prep_testing" branch into "main", better data handling between the simulator and policies, and various runtime performance enhancements.

As a result, policies written for FOMOSim before this process will likely be broken, as they no longer implement the correct data-handling techniques. Additionally, there may be some new bugs or quirks that haven't yet been discovered.

### Quick Notes of Major Changes:
- Added support to main branch for e-scooters.
- Policy data-handing updated to only consider State objects, versus Simulator objects.
- Metric tracking objects moved to State from the Simulator to support the above change.
- General removal location_id() in favor of the Python id() function.
- Faster execution through the use of dictionary-based data structures.
- Parameters `USE_BIKES` and `USE_ESCOOTERS` (default True) added to `settings.py` for toggling consideration of bikes or e-scooters, independent from which is read in from the initial state file and supported in the decision policy. These variables can also be overridden in the `main.py` file.

##### List of policies updated/confirmed to work with refactored FOMOSim:
`GreedyPolicy`
`BS_PILOT`
`BS_PILOT_FF`
`FF_Collab2`
`SB_Collab2`
`Collab3`
`Collab4`

### General Notes:
As, major changes have now occurred in the data is handled between the simulation and policies, see the source of any of the above polices for how to interact with the new system. To help understand some of these differences, various commented versions of old-style data interaction have been purposefully left in the `greedy_policy.py` file.

Designing a policy requires now explicit support for both bikes and e-scooters if the user wishes both to be considered. This is independent of what's contained in the JSON file read in for the initial simulation state. For instance, the GreedyPolicy currently only supports bikes, regardless of the input file.