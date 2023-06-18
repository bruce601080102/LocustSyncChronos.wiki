```ini
[LoadTest]
number_users = 100  (使用者數量)
rate = 100 (上升數量)
local_host = http://localhost:8089  (本地IP 最後不要有'/',多點port:8090)
target_host = http://192.168.10.111 (壓測IP 最後不要有'/')
time_sec = 5 (壓測時間(秒數))

[OutputFile]
title = test2 (壓測主題)
savepath = output/test.csv (做完一全部的壓測，請將此檔案刪除)
container_name = test(容器名稱-暫不使用可以忽略)

[Driver]
is_open_headless = yes (是否打開無頭模式 yes/no)
time_wait = 10 (更換容器配置後需幾秒後啟動壓測)

[Others]
master_ip = localhost (master的ip)
list_worker_ip = 127.0.0.1,localhost (worker的ip,多個worker請使用,)
```````