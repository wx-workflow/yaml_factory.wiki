Better do this in a recursively cloned rrfs-workflow (RDASApp may be needed).

## Update rrfs‐workflow.v2 super YAML files

##### 1. Go to the rrfs-workflow parm directory:    
`cd rrfs-workflow/parm`

##### 2. clone the superyamls repo:
```
git clone git@github.com:rrfsx/superyamls
cd superyamls
source ush/load_pyDAmonitor.sh
git checkout -b update  # create a new branch to keep the main branch intact
```

##### 3. Make sure superyamls has the latest `jedivar.yaml` and `getkf.yaml`    
**NOTE:** if your version is ahead of rrfs-workflow, no need to copy both files from rrfs-workflow
```
cd rrfs-yaml
\cp ../../jedivar.yaml .  # "\" is to bypass any cp alias
\cp ../../getkf.yaml .
#./separate_header_obsSpace.sh  # get headers and obsSpace.yaml, this step is only for reference

export YT_DEDENT=fase
export YT_SPLIT_LEVEL=1
yth jedivar.yaml split
```

Run "git status", if it returns any differences, commit them first:
```
git add .
git commit -m "update to the latest rrfs-workflow YAMLs"
```

##### 4. Add new observers or update existing observers under the `split.jedivar.yaml` directory
```
cd split.jedivar.yaml/
vi obslist.txt
```
- The 'obslist.txt" file lists the order of observers in the super YAML file.   
- We need to add the new observer files (such as `satwnd_uv245_270.yaml`) to this directory and then add corresponding obsSpace names (without `.yaml`) in obslist.txt.    

**Note**: It is preferred to keep satellite radiance observers at the end of super YAML files. So we can add `satwnd_uv245_270` before `amsua_n19`

##### 5. Pack split files into one super YAML file:
```
cd .. # be sure we are under the rrfs-yaml directory
export YT_LIST_INDENT=false
export YT_PLAIN_PACK=true
yth split.jedivar.yaml  pack  jedivar.yaml
obs_jedivar_to_getkf.sh  # copy obsSpace from jedivar.yaml to getkf.yaml, the step is needed at the moment
```
Now `git status` will show `jedivar.yaml` and `getkf.yaml` has been modified.     
You can use `git diff jedivar.yaml`, `git vimdiff jedivar.yaml`, etc to check whether the differences are expected.    
Or you can save the original jedivar.yaml as jedivar.yaml.org and then diff two files.

##### 6. commit the changes and copy `jedivar.yaml/getkf.yaml` to rrfs-workflow
```
git add .
git commit -m "add/update xxxxxx"  # recommend to git push and then create a PR to superyamls

cp jedivar.yaml ../..
cp getkf.yaml ../..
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

6. Once we are good about the changes, merge the split files into one super file again
```
export YT_LIST_INDENT=false
export YT_PLAIN_PACK=true
./yamltools4jedi/tests/yth split.jedivar.yaml  pack  jedivar_new.yaml
```

7. compare `jedivar_new.yaml` with `jedivar.yaml` for a sanity check

Once everything works as expected, we can commit jedivar_new.yaml to rrfs-workflow/parm as jedivar.yaml