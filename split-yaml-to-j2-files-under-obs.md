```
#!/bin/bash

for myyaml in *.yaml; do
  mv ${myyaml} ${myyaml}.j2
  sed -i -e "s/@emptyObsSpaceAction@/{{emptyObsSpaceAction}}/g" -e "s/@analysisDate@/{{analysisDate}}/g" ${myyaml}.j2
done
```

abi_g16/g18
```
window_length -> THINNING_TIME_MESH
window_begin -> THINNING_TIME_MIN
window_end -> THINNING_TIME_MAX
```
```
rm main.yaml.j2  obslist.txt  tmp.sh
```