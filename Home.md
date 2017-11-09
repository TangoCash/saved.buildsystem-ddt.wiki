# build neutrino flashimage for AX/Mut@nt HD 51

## first build 

1) configure build

```bash
./make.sh 37 1 1 3 3 
```

2) build neutrino and libs from sources (first time it builds boostrap and crosstool)

```bash
make yaud-neutrino-mp-tangos
```
3) zip kernel and image files into flash image
```bash
make flashimage
```

## next build

```bash
make update
make yaud-neutrino-mp-tangos
make flashimage
```

