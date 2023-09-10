# Building ASVS under Debian Linux

## Install dependencies

``` bash
chmod +x ./4.0/*.sh
chmod +x ./4.0/tools/*.sh
chmod +x ./5.0/*.sh
chmod +x ./5.0/tools/*.sh
./4.0/tools/install_deps.sh
./5.0/tools/install_deps.sh
```

## Generate the outputs formats for all languages:

```
cd 4.0
generate-all.sh

cd ../5.0
generate-all.sh
```

Can optionally pass a language code such as:

```
cd 4.0
generate-all.sh en

cd ../5.0
generate-all.sh en
```
