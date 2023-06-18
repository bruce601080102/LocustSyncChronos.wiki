## 專案初始化
```sh
git clone https://github.com/bruce601080102/LocustSyncChronos.git
cd LocustSyncChronos
mkdir output
```

## 專案啟動
* `單點master與worker`
    ```sh
    vim buidMaster.sh
    python main.py -m shell
    ```
* `多點master與worker`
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