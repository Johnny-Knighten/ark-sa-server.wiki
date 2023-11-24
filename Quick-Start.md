# Linux Host


The ark server data in this example will be stored in the current users home directory under `/home/USER/ark-data`. 

```bash
# written for bash, but should work in other shells
# may require Sudo depending on your docker setup
$ docker run -d \
  --name ark-sa-server \
  -p 7777:7777/udp \
  -p 7778:7778/udp \
  -p 27015:27015/udp \
  -p 27020:27020/tcp \
  -e ARK_SERVER_NAME="\"Simple ARK SA Server\"" \
  -e ARK_SERVER_ADMIN_PASSWORD=secretpassword \
  -v $HOME/ark-data:/ark-server \
  johnnyknighten/ark-sa-server:latest
```

To view the container logs:

```bash
$ docker logs ark-sa-server -f
```

Press `CTRL+C` to exit the logs output.

To stop the container:
  
```bash
$ docker stop ark-sa-server
```

Note - When setting `ARK_SERVER_NAME` in the docker run command, you must escape the quotes with a backslash. This is because the value is passed to the server as a command line argument and the quotes are needed to keep the name together. When using docker compose, the escaped quotes are not needed and standard quotes are good enough.

# Windows Host

This code is written for PowerShell, but assumes you are running Docker via WSL. If you installed Docker via Docker Desktop recently then you should be good to go. The volume mount path is written in context of a Linux shell in WSL, so you will need to adjust it to match your system.

For instance if you want to use `C:\Users\johnny\ark-data` then the WSL path should be `/mnt/c/Users/johnny/ark-data`. In general `/mnt/c` is the root of your C drive in WSL, and `/mnt/d` is the root of your D drive in WSL and so on.

```powershell
# written for powershell, but should work in other shells
docker run -d `
  --name ark-sa-server `
  -p 7777:7777/udp `
  -p 7778:7778/udp `
  -p 27015:27015/udp `
  -p 27020:27020/tcp `
  -e ARK_SERVER_NAME="Simple ARK SA Server" `
  -e ARK_SERVER_ADMIN_PASSWORD=secretpassword `
  -v /mnt/c/Users/USER/ark-data:/ark-server `
  johnnyknighten/ark-sa-server:latest
```

To view the container logs:

```bash
docker logs ark-sa-server -f
```

Press `CTRL+C` to exit the logs output.

To stop the container:
  
```bash
docker stop ark-sa-server
```
