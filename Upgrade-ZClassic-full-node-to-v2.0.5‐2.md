## Upgrade ZClassic full node
Follow the below steps from the existing zclassic root directory to upgrade your full node.
Get the latest changes and build the full node.
```{r, engine='bash'}
git pull origin v2.0.5-2
./zcutil/build.sh -j$(nproc)
```
Update the configuration file `~/.zclassic/zclassic.conf`. Remove any instances of `addnode` in the configuration file since the mainnet seed list have been updated.
```
gen=0
equihashsolver=tromp
listenonion=0
```
Run the upgraded full node
```{r, engine='bash'}
./src/zclassicd
```
