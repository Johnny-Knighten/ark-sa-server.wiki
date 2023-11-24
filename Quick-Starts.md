# Windows Host

This code is written for PowerShell, but assumes you are running Docker via WSL. If you installed Docker via Docker Desktop recently then you should be good to go. The volume mount path is written in context of a Linux shell in WSL, so you will need to adjust it to match your system.

For instance if you want to use `C:\Users\johnny\ark-data` then the WSL path should be `/mnt/c/Users/johnny/ark-data`. In general `/mnt/c` is the root of your C drive in WSL, and `/mnt/d` is the root of your D drive in WSL and so on.

```powershell
# written for powershell, but should work in other shells
docker run -d `
  --name ark-sa-server `
  -p 8888:8888/udp `
  -p 8889:8889/udp `
  -p 27016:27016/udp `
  -p 27021:27021/tcp `
  -e ARK_SERVER_NAME="Simple ARK SA Server" `
  -e ARK_SERVER_ADMIN_PASSWORD=secretpassword `
  -e ARK_GAME_PORT=8888 `
  -e ARK_QUERY_PORT=27016 `
  -e ARK_RCON_PORT=27021 `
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
