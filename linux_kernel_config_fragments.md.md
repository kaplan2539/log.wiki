# Linux Kernel Config Fragments

## Modify your current kernel configuration
```
LINUX_SRC=/usr/src/linux
pushd ${LINUX_SRC}
zcat /proc/config.gz >.config
make nconfig
popd
```

## Create Fragments
```
LINUX_SRC=/usr/src/linux
pushd ${LINUX_SRC}
zcat /proc/config.gz >original_config
scripts/diffconfig -m .config original_config >config_fragment
popd
```

## Merge Fragments
```
LINUX_SRC=/usr/src/linux
pushd ${LINUX_SRC}
rm .config
scripts/kconfig/merge_config.sh original_config config_fragment
popd
```