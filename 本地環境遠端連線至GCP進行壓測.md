## 透過專案來啟動
[直接在本地執行ssh指令](#ssh指令)
- 本地執行ssh指令

## 透過docker來啟動

```bash
docker exec -it locust-dmt bash
```
[執行ssh指令](#ssh指令)

### ssh指令
```
wget [gce-vm-ssh-cert]
```
```bash
ssh -N -p 22 root@x.x.x.x -L 127.0.0.1:[port]:[x.x.x.x:port] -L 127.0.0.1:[port]:[x.x.x.x:port] -o ServerAliveInterval=60 -o ServerAliveCountMax=3 -i [gce-vm-ssh-cert]
```