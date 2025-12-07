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
5. `.nc4` -> `.nc`
6. Remove the first `Accept, reject, or passivate (monitor)` filter which is not needed by rrfs-workflow.v2 at all. 
(rrfs-workflow uses convinfo to control observations to be assimilated, rejected or monitored and hence don't need this filter)
7. Comment out the `duplicate check` filter (187 uses `duplicate check` based on stationID).
8. For satellite radiance, need to add anchors and adjust the following lines:
```
&abi_g16_channels "{{abi_simulated_channels}}"
&abi_g16_error {{abi_obs_error}}
&abi_g16_use_flag {{abi_active_channels}}
&abi_g16_use_flag_clddet {{abi_use_flag_clddet}}
{{abi_obserr_bound_max}}
```

# steps to assemble super YAML files for rrfs-workflow.v2
1. In rrfs-workflow, go to the following RDASApp directory:    
`cd rrfs-workflow/sorc/RDASApp/parm`

2. clone the superyaml and other related repos:
```
git clone git@github.com:guoqing-noaa/superyamls
cd superyamls
git clone git@github.com:pyDAmonitor/pyDAmonitor
git clone git@github.com:hifiyaml/yamltools4jedi
pwd
```
3. Transfer jcb-rdas observers to jcb-obs1 after modifications
```
ln -snf ../jcb-rdas/observations/atmosphere jcb-rdas
vi transfer_jcb-rdas_to_rrfs-workflow.py  # add new observers missed in the list of this file
transfer_jcb-rdas_to_rrfs-workflow.py
./vimdiff1_yaml # to compare the difference observer by observer, so this will do vimdiff a few tens times.
```
4. Split `jedivar.yaml` to individual observers
```
cp ../../../../parm/jedivar.yaml .
source pyDAmonitor/ush/load_pyDAmonitor.sh
export YT_DEDENT=fase
export YT_SPLIT_LEVEL=1
./yamltools4jedi/tests/yth jedivar.yaml split
```
5. add or update yaml files in `split.jedivar.yaml/` by comparing them to those in `link2rrfs`
```
./vimdiff_yaml split.jedivar.yaml link2rrfs
```

6. Once it is satisfied, merge the split files into one super file again
```
export YT_LIST_INDENT=false
export YT_PLAIN_PACK=true
./yamltools4jedi/tests/yth split.jedivar.yaml  pack  jedivar_new.yaml
```

7. compare `jedivar_new.yaml` with `jedivar.yaml` for a sanity check

Once everything works as expected, we can commit jedivar_new.yaml to rrfs-workflow/parm as jedivar.yaml