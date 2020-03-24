# Raspbianへの導入方法

## 前提条件
- OSは `Raspbian GNU/Linux 10 (buster)`
- タイムゾーンは Tokyo
- kintone (https://xxx.cybozu.com) へアクセスできる
- 通知先（SlackやLine）のAPIのエンドポイントへアクセスできる
- Python 3.x がインストールされている
    - 以降では `python3` コマンドで実行できる前提とする

## 配置例
```shell
$ cd /usr/local/
$ sudo git clone https://XXXXXXXXXXXXXX/kitenai.git kitenai
$ cd kitenai
$ sudo cp config.json.sample config.json
```

## 設定
```shell
$ sudo vim config.json
```

## 実行
```shell
$ sudo /usr/bin/python3 /usr/local/kitenai/kitenai.py
```

### 自動実行
```shell
$ sudo vim /etc/cron.d/kitenai
```
- 毎朝10時に通知の場合  

    ```
    0 10 * * * root /usr/bin/python3 /usr/local/kitenai/kitenai.py
    ```