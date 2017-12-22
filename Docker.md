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

## 稼働コンテナ内でプロセス実行
```
docker exec [option] ${container} ${command} [args]
ex. docker exec -it test-container /bin/ping localhost
```

## 稼働コンテナのポート確認
```
docker port ${container}
```

## コンテナの名前変更
```
docker rename ${old name} ${new name}
```

## ホスト-コンテナ間のファイルコピー
```
docker cp ${container}:${dir} ${host dir}
ex. docker cp test:/etc/passwd /tmp/etc
docker cp ${host dir} ${container}:${dir}
```

### コンテナがイメージから生成された時からの差分確認
```
docker diff ${container}
```

## コンテナからイメージ作成
```
docker commit -a "joxar" ${container name} ${tag}
```
- -a: author

## コンテナをtarファイル出力
```
docker export ${container name} > file.tar
```
## tarファイルからインポート
```
docker import ${container name}
```
- save, loadもある


## Dockerfileの作成
### FROM命令
DockerコンテナをどのDockerイメージから生成するか
```
ex. FROM centos:centos7
```
### MAINTAINER命令
Dockerファイルの作者
```
ex. MAINTAINER [Dockerfile作者]
```

## Dockerfileからのイメージ生成
```
docker build -t [image name][: tag] [Dockerfile dir]

ex.
touch Dockerfile
echo 'FROM centos:centos7' > Dockerfile
docker build -t sample:1.0 ./
```
### ファイル名を指定したbuild
```
docker build -t sample:1.0 -f Dockerfile.base ./
```
- この場合は、Docker Hubでのイメージの自動生成機能が使えないので注意

### 標準入力からのbuild
```
docker build - < Dockerfile
docker build - < Dockerfile.tar.gz
```
- --no-cache: ビルド時にキャッシュを使いたくない場合に付ける

## コマンド/デーモンの実行
### RUN
/bin/shでの実行
```
RUN ${commmand}
```
/bin/sh以外での実行
```
RUN [${command}]
ex. RUN ["/bin/bash", "-c", "yum -y install httpd"]
```

## 履歴の確認
```
docker history ${image name}
```

## 実行時の命令
### ENTRYPOINT命令/CMD命令
docker run時の動作が違う<br>
- CMD命令: docker runコマンドの実行時引数に何か指定すると、そっちを優先する。
  ->インフラ設計者の意図しないコマンドが実行される可能性がある

## 実行後の命令
ONBUILD命令

## 環境/ネットワークの設定
```
ENV [キー名] [値]\
ENV [キー名]=[値]
```


# 3.応用
## Dockerコンテナ間のリンク
