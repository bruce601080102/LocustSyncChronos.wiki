## 專案初始化
```sh
git clone https://github.com/bruce601080102/LocustSyncChronos.git
cd LocustSyncChronos
mkdir output
```
## 網頁互動專案啟動
如果需要透過介面上控制壓測系統,可以使用以下方式來啟動:
```sh
bash bin/run_gui.sh
```
前往瀏覽器，在地址欄中輸入 http://localhost:8502 進入網頁互動介面

## locust專案啟動
如果只需要使用指令的方式進行壓測，可以使用以下方式
* `單點master與worker`
    ```sh
    vim buidMaster.sh
    python main.py -m shell
    ```
   
   
* `多點Master與Worker，首先切換至 locust_scheduler 資料夾：`
    ```sh
    cd locust_scheduler
    ```
    - 先啟動worker
        ```bash
        python main.py -m worker -i [master ip] -p [master post]
        python main.py -m worker -i 127.0.0.1 -p 5558
        ```
    - 再啟動master
        ```bash
        python main.py -m master -f [locust腳本.py]
        python main.py -m master -f flask_test.py
        ```
    > 注意:一定要先啟動worker

    > locust web網址: http://localhost:8090/

    > 壓測數值參考: http://localhost:8090/stats/report

    > 程式執行完，在output資料夾中將產生*.csv檔案
