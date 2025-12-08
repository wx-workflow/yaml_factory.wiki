# modifications needed:
**NOTE**: all the following modifications can be done automatically by the `ush/transfer_jcb-rdas_to_rrfs-workflow.py` tool. The differences are listed here just for awareness.    

1. `{{distribution}}` <-> `RoundRobin`  
FYI, rrfs-workflow can change RoundRobin to Halo for getkf_solver automatically, so don't need to have a template placeholder here. 

2. `{{empty_obs_space_action}}` <-> `@emptyObsSpaceAction@`

3. `{{atmosphere_background_time_iso}}` <-> `@analysisDate@`

4. For obsSpace and jdiag names, change as in this example:    
`airTemperature_120.nc` -> `t120.nc`,    
`specificHumidity_120.nc` -> `q120.nc`,    
`winds_220` -> `uv220`,    
`stationPressure_120` -> `ps120`    
**NOTE**: rrfs-workflow uses convinfo (which uses the terms `t120`, `q120`, etc) to control observations to be assimilated, so this change is required.   

5. `.nc4` -> `.nc`   

6. Remove the first `Accept, reject, or passivate (monitor)` filter which is not needed by rrfs-workflow.v2 at all. 
(rrfs-workflow uses convinfo to control observations to be assimilated, rejected or monitored and hence don't need this filter)    

7. Comment out the `duplicate check` filter which is not needed by most observers. (187 needs it, but uses a slightly different `duplicate check` based on stationID).    

8. For satellite radiance, need to add anchors and adjust the following lines:
```
&abi_g16_channels "{{abi_simulated_channels}}"
&abi_g16_error {{abi_obs_error}}
&abi_g16_use_flag {{abi_active_channels}}
&abi_g16_use_flag_clddet {{abi_use_flag_clddet}}
{{abi_obserr_bound_max}}
```

Note: 
1. rrfs-workflow will transition to use `{{..}}` in the near future so as to be consistent with JCB, but at this time, we still use `@..@`.