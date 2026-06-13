## I. Update workflow super YAML files
We utilize pyDAmonitor to facilitate updating workflow super YAML files (jedivar.yaml, getkf.yaml, hofx.yaml).
#### 1. Clone pyDAmonitor and run `ush/yaml_factory.sh`
```
git clone https://github.com/pyDAmonitor/pyDAmonitor.git
cd pyDAmonitor
source ush/yaml_factory.sh
```
`ush/yaml_factory.sh` clones the `yaml_factory` repo, light-weighted `rrfs-workflow` and its associated `RDASApp` automatcially.    
It also syncs the latest workflow super YAML files to the `yaml_factory/factory` directory.    
This gets things ready for the subsequent work.

#### 2. Update observers or add new ones under the `split.jedivar.yaml/` directory
```
cd split1.jedivar.yaml/
vi obslist.txt
```
- The 'obslist.txt" file lists available observers in the super YAML files. 
- We can modify individual observers accordingly.     
- We can add the new observer files (such as `satwnd_uv245_270.yaml`) to the `split.jedivar.yaml/` directory.
- For new observers, we need to add corresponding obsSpace names (without the `.yaml` suffix) into `obslist.txt`.     

**Note**: It is preferred to keep satellite radiance observers at the end of `obslist.txt`.   
For example, we may add `satwnd_uv245_270` before `amsua_n19`

#### 3. Pack split files into one super YAML file:
```
cd factory # be sure we are under the factory/ directory
yj split1.jedivar.yaml  pack  jedivar.yaml
```
Now `git status` will show `jedivar.yaml` has been modified.     
You can use `git diff jedivar.yaml` to check whether the differences are expected.    
Or you can save the original jedivar.yaml as jedivar.yaml.org and then diff two files.

#### 4. commit the changes to the `yaml_factory` repo; and then copy `jedivar.yaml` to rrfs-workflow
```
git add jedivar.yaml split1.jedivar.yaml
git commit -m "add/update xxxxxx"  # recommend to git push and then create a PR to the yaml_factory repo
```
Copy new `jedivar.yaml` to rrfs-workflow and create a PR to commit the changes.

#### 5. [advanced topic] split super YAML files to observers and filters to facilitate working on individual filters
```
cd factory
yj jedivar.yaml split2
```
This will split jedivar.yaml into a directory split2.jedivar.yaml/ where each observer corresponds to a directory and under each observer directory, each filter is a separate YAML files.    
This enables one to focus on working on individual filters.     
If we want to add/remove a filter, we need to modify the `filterlist.txt` file. `yj` will assemble the super YAML file based on this file.   
After all changes, we can run `yj split2.jedivar.yaml/ pack jedivar.yaml` to generate a new super YAML file.   
Then it is always good to run `yj jedivar.yaml split1` to update split1.jedivar.yaml/ directory again and commit changes to the yaml_factory repo.

## II. Transfer jcb-rdas to the workflow WYSIWYG style
The workflow WYSIWYG style shares most YAML parts with jcb-rdas, but there are still some differences.    
Check [this wiki page](https://github.com/wx-workflow/yaml_factory/wiki/obsSpace-YAML-differences-between-workflow-and-jcb%E2%80%90rdas) for more details. We plan to minimize the differences in the future, but some differences will remain.

#### 1. Transfer `jcb-rdas/` observers to `transition1/` and `transition2/`:
```
cd yaml_factory # make sure we are at the top level directory of yaml_factory
# vi ush/convert_jcb-rdas_to_yaml_factory.py  # add new observers to the header part of this file if needed
ush/convert_jcb-rdas_to_yaml_factory.py
```
`transition1/` and `trasition2/` will be generated under the current directory 
- `transition1/` keeps the original file names but the file contents have been modified to match the workflow WYSIWYG style
- `transition2/` links everything under transition1/ to the workflow WYSIWYG style file names.    

You may use the following command to compare all differences, observer by observer (i.e. doing vimdiff ~60 times).    
```
ush/vimdiff1_yaml
```
However, if you only work on a few observers or only add new observers, you don't need to run the above command.    
You may vimdiff a file between jcb-rdas/ and transition1/ directly.

 
#### 2. Compare with observers in the current rrfs-workflow (WYSIWYG style)
Assume you have generated split yaml files in step 2 in the first section.      
You can then vimdiff the same files under `split.jedivar.yaml` and `transition2` separately.    
For example:
```
vimdiff factory/split.jedivar.yaml/aircar_t133.yaml transition2/.
```
This will show the differences and help decide what changes to be incorporated into `split.jedivar.yaml/`.   

You may also use the follow commands to compare all observers (doing vimdiff ~60 times) one by one:
```
./vimdiff1_yaml factory/split.jedivar.yaml transition2
```
Once we are good about changes under `split.jedivar.yaml/`, we can go to the `factory/` directory and follow step 3 in the first section to pack split files into one super YAML file.
