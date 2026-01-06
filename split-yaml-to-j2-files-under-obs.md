```
#!/bin/bash

for myyaml in *.yaml; do
  mv ${myyaml} ${myyaml}.j2
  sed -i -e "s/@emptyObsSpaceAction@/{{emptyObsSpaceAction}}/g" -e "s/@analysisDate@/{{analysisDate}}/g" ${myyaml}.j2
done
```