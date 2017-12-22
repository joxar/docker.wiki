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
startが30以上のイメージを検索する場合
```
docker search --starts=30 centos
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



# 3.応用
