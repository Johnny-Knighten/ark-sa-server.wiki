# Example Build Command

If you need to build the image while developing locally, here is a straight forward build command:
```bash
# Run with the working directory being the root of this repo
$ docker  build -t johnnyknighten/ark-sa-server:<TAG-NAME> .
```

If you want to test with a different version of GE's proton build, do this:
```bash
$ docker  build --build-arg PROTON_GE_VER=<VERSION> -t johnnyknighten/ark-sa-server:<TAG-NAME> .
```

You can go to GE's proton [release page](https://github.com/GloriousEggroll/wine-ge-custom/releases) to see what versions are available. 

The expected version value looks like this: `GE-Proton#-#`.