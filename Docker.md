# 1.導入
# 2.基本
## "Hello"
```
docker run ${docker image} ${execute command}
ex. docker run ubuntu:latest /bin/echo 'Hello'
```

## Kitematic
docker社が提供するツール。<br>
コンテナをGUI管理できる。

## イメージのダウンロード
```
docker image ${docker image}
ex. docker image centos:7
```
- -a: 全てのタグのイメージ
- URL指定もできる

## 取得したイメージの一覧
```
docker images [option] [repo name]
```
- --digests: Dockerレジストリにアップされたイメージに割り当てられるID（ダイジェスト）が確認できる。

### なりすまし&改ざんの対策
有効化する。
```
export DOCKER_CONTENT_TRUST=1
```

## イメージの詳細確認
```
docker inspect [option] ${docker image}
ex. docker inspect centos
```
- イメージID
- 作成者
- CPUのアーキテクチャ

例. OSを確認する場合
```
docker inspect --format="{{.Os}}" centos
```

## イメージのタグ設定
### 命名規則
<Docker Hubのユーザ名> /イメージ名:[タグ名]
```
docker tag ${image name} ${tag}
ex. docker tag httpd:2.4 joxar/webserver:1.0
```

## イメージの検索
starsが30以上のイメージを検索する場合
```
docker search --stars=30 centos
```

## イメージの削除
```
docker [option] rmi ${image name}
```
- -f: 強制削除
--no-prune: 中間イメージを削除しない

## イメージのアップロード
```
docker push ${image name}[: tag]
```

# Dockerの生成/起動/停止
## イメージの実態
Dockerでサーバ機能を動かすために必要なディレクトリ/ファイル群

## コンテナの生成/起動
```
docker run [option] ${image name}[: tag] [args]
ex. docker run -it --name "test1" centos /bin/cal
ex. docker run -d centos /bin/ping localbost 
ex. docker run -d -p 8080:80 httpd
```
- -d: バックグランド起動
- -rm: 実行後にコンテナ削除
- --restart: コマンド実行結果によって再起動
- -p(publish-all): ホストの任意のポートをコンテナに割り当てる

### コンテナのDNS設定
```
docker run --dns=192.168.1.1 httpd
```

### MACアドレスの指定
```
docker run -it --mac-address="aa:bb:cc:dd:ee:ff:gg" centos
```

### ホスト名とアドレスの定義
```
docker run -it --add-host=test.com:192.168.1.1 centos
```

### コンテナ自身のホスト名
```
docker run -it --hostname=www.test.com centos
```

## リソースを指定してコンテナ生成/実行
### CPUとメモリ
```
docker run --cpu-shares=512 --memory=512m centos
```

### ホストOSとコンテナ内ディレクトリの共有
```
docker run -v ${host os dir} ${dir in cont} ${image name}
```

## 生成/実行環境を指定
### 環境変数の指定
```
docker run -it -e foo=bar centos /bin/bash
```

### ファイルからの読み込み
```
docker run -it --env-file=${environment file} centos /bin/bash
```

## 作業ディレクトリを指定して起動
```
docker run -it -w=/tmp/work centos /bin/bash
```

## 稼働コンテナの一覧表示
```
docker ps [option]
```
### 名前/修了コードによるフィルタリング
```
docker ps -a -f "name=test1"
docker ps -a -f "exited=0"
```

## コンテナの稼働確認
```
docker stats
```

## コンテナの中断/再開
```
docker pause [container name]
```

# 稼働しているコンテナの操作
```
docker pause ${container}
docker unpause ${container}
```

## コンテナへの接続
```
docker attach test
```
- コンテナごと終了: [Ctrl] + [c]
- コンテナ残しで終了: [Ctrl] + [q]







# 3.応用
