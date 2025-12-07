# modifications needed:
1. `{{distribution}}` <-> `RoundRobin`  # FYI, rrfs-workflow will change RoundRobin to Halo for getkf_solver automatically, so don't worry about the fixed value here.
2. `{{empty_obs_space_action}}` <-> `@emptyObsSpaceAction@`
3. `{{atmosphere_background_time_iso}}` <-> `@analysisDate@`
4. For obsSpace and jdiag names, change as in this example:    
`airTemperature_120.nc` -> `t120.nc`,    
`specificHumidity_120.nc` -> `q120.nc`,    
`winds_220` -> `uv220`,    
`stationPressure_120` -> `ps120`    
**NOTE**: rrfs-workflow uses convinfo (which uses the terms `t120`, `q120`, etc) to control observations to be assimilated, so this change is required.

4. Remove the first `Accept, reject, or passivate (monitor)` filter which is not needed by rrfs-workflow.v2 at all. 
(rrfs-workflow uses convinfo to control observations to be assimilated, rejected or monitored and hence don't need this filter)

# steps to assemble super YAML files for rrfs-workflow.v2
1. 