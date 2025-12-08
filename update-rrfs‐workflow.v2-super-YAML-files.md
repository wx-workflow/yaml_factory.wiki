Better to do this in a recursively cloned rrfs-workflow (RDASApp will be needed if to transfer YAMLs from jcb-rdas).

## Update rrfs‐workflow.v2 super YAML files

#### 1. Go to the rrfs-workflow parm directory:    
`cd rrfs-workflow/parm`

#### 2. clone the superyamls repo:
```
git clone git@github.com:rrfsx/superyamls
cd superyamls
source ush/load_pyDAmonitor.sh
git checkout -b update  # create a new branch to keep the main branch intact
```

#### 3. Make sure superyamls match those in the latest rrfs-worklow.    
**NOTE:** if your version is ahead of rrfs-workflow, no need to copy from rrfs-workflow
```
cd rrfs-yaml
\cp ../../jedivar.yaml .  # "\" is to bypass any cp alias
\cp ../../getkf.yaml .
#./separate_header_obsSpace.sh  # get headers and obsSpace.yaml, this step is only for reference

export YT_DEDENT=fase
export YT_SPLIT_LEVEL=1
./yth jedivar.yaml split
```

Run "git status", if it returns any differences, commit them first:
```
git add .
git commit -m "updates to match the latest rrfs-workflow YAMLs"
```

#### 4. Add new observers or update existing observers under the `split.jedivar.yaml/` directory
```
cd split.jedivar.yaml/
vi obslist.txt
```
- The 'obslist.txt" file lists the order of observers in the super YAML file.   
- We need to add the new observer files (such as `satwnd_uv245_270.yaml`) to this directory and also add corresponding obsSpace names (without `.yaml`) into obslist.txt.    

**Note**: It is preferred to keep satellite radiance observers at the end of super YAML files. So we can add `satwnd_uv245_270` before `amsua_n19`

#### 5. Pack split files into one super YAML file:
```
cd .. # be sure we are under the rrfs-yaml directory
export YT_LIST_INDENT=false
export YT_PLAIN_PACK=true
./yth split.jedivar.yaml  pack  jedivar.yaml
./obs_jedivar_to_getkf.sh  # copy obsSpace from jedivar.yaml to getkf.yaml, the step is needed at the moment
```
Now `git status` will show `jedivar.yaml` and `getkf.yaml` has been modified.     
You can use `git diff jedivar.yaml`, `git vimdiff jedivar.yaml`, etc to check whether the differences are expected.    
Or you can save the original jedivar.yaml as jedivar.yaml.org and then diff two files.

#### 6. commit the changes to the `superyamls` repo; and copy `jedivar.yaml/getkf.yaml` to rrfs-workflow
```
git add .
git commit -m "add/update xxxxxx"  # recommend to git push and then create a PR to the superyamls repo

cp jedivar.yaml ../..
cp getkf.yaml ../..
cd ../..
# git add, git commit, git push in rrfs-workflow for the new YAML files.
```

## Transfer jcb-rdas for rrfs-workflow
rrfs-workflow shares most YAML parts with jcb-rdas, but there are still some differences.    
Check [this wiki page](https://github.com/RRFSx/superyamls/wiki/obsSpace-YAML-differences-between-rrfs%E2%80%90workflow-(v2)-and-jcb%E2%80%90rdas) for more details. We plan to minimize the differences in the future, but some differences will remain.

#### 1. Transfer `jcb-rdas/` observers to `jcb-obs1/`:
```
cd superyamls # make sure we are at the top level directory of superyamls
vi ush/transfer_jcb-rdas_to_rrfs-workflow.py  # add new observers to the header part of this file if needed
ush/transfer_jcb-rdas_to_rrfs-workflow.py
```
`jcb-obs1/` and `link2rrfs/` will be generated under the current directory (`jcb-obs1/` keeps the original file names while `link2rrfs/` changes the file names based on the rrfs-workflow naming convention).    

You may use the following command to compare all differences, observer by observer (i.e. doing vimdiff ~60 times).    
```
ush/vimdiff1_yaml
```
However, if you only work on a few observers or only add new observers, you don't need to run the above command.    
You may vimdiff a file between jcb-rdas/ and jcb-obs1/ directly.

 
#### 2. Compare with observers in the current rrfs-workflow
Assume you have generated split yaml files in step 3 in the first section. If not, go back to that step.      
transfer_jcb-rdas_to_rrfs-workflow.py links jcb-obs1/ to the rrfs-workflow naming convention under link2rrfs/.   

You can then vimdiff the same files under `split.jedivar.yaml` and `link2rrfs` separately.    
For example:
```
vimdiff rrfs-yaml/split.jedivar.yaml/aircar_t133.yaml link2rrfs/.
```
This will show the differences and you can decide what changes to be incorporated into `split.jedivar.yaml/`.   

You may also use the follow commands to compare all observers (doing vimdiff ~60 times) one by one:
```
./vimdiff1_yaml rrfs-yaml/split.jedivar.yaml link2rrfs
```
Once we are good about changes under `split.jedivar.yaml/`, we can go to `rrfs-yaml` and follow step 5 in the first section to pack split files into one super YAML file.
