Dockerのインストールは割愛します。  
本ハンズオンではすでにDockerがインストールされているCloud Shellを利用します。

## Hello World

下記コマンドを実行してください。

```
$ docker run hello-world
```

`docker run` はイメージを元にコンテナを作成し実行するコマンドです。  
`Hello from Docker!` と出力されれば成功です。

これはDocker公式のhello-worldコマンドです。出力に何が行われたかの説明が書かれているので読んでみてください。

続けていくつかコマンドを実行します。

```
$ docker image ls
```

Docker Hubからダウンロードされたhello-worldイメージが表示されます。

```
$ docker ps
```

`docker ps` はコンテナ一覧を表示するコマンドですが、ここでは何も出力されません。これはhello-worldのコンテナがすでに実行を終了している為です。  
`--all` オプションを付与すると終了したコンテナも表示されます。

```
$ docker rm <コンテナID>
```

`docker rm` はコンテナを削除するコマンドです。

```
$ docker rmi <イメージID>
```

`docker rmi` はイメージを削除するコマンドです。

```
$ docker run --rm hello-world
```

`docker run` コマンドに `--rm` オプションを付与すると、コンテナプロセス終了時にコンテナを削除します。

## WEBサーバー

コンテナでnginxを立てます。

```
$ docker run -it -p 8080:80 nginx
```

`-p` オプションでコンテナ内のポートとホストのポートをマッピングしています。

ブラウザで `http://localhost:8080/` を確認してください。  
Cloud Shell上で起動した場合は、Cloud Shell右上の「ウェブでプレビュー」アイコンをクリックすると確認出来ます。

![スクリーンショット 2020-07-02 17 20 41](https://user-images.githubusercontent.com/3641638/86334662-7bfd6680-bc88-11ea-92a8-8ccc5a30ed6a.png)

デタッチします。  
`docker ps` でコンテナの状態を確認してみてください。

```
Ctrl+P, Ctrl+Q
```

または `-d` オプションで起動と同時にデタッチできます。

```
$ docker run -dit -p 8080:80 nginx
```

コンテナに入ってシェルを起動します。

```
$ docker exec -it <コンテナID> /bin/sh
```

nginxのデフォルトドキュメントルート（`/usr/share/nginx/html`）に適当なhtmlファイルを配置します。  
ブラウザで反映されたか確認してください。  
作業が終了したらexitでシェルを抜けます。

コンテナを終了します。

```
$ docker stop <コンテナID>
```

再度実行して、追加したファイルが見られるかどうか確認してください。

コンテナ内部について下記コマンドで確認してみてください。

* docker inspect
* docker diff

コンテナからイメージを作成します。

```
$ docker commit <コンテナ名> <イメージ名>:<タグ>
```

Container Registryに登録します。

```
$ docker tag <イメージ名>:<タグ> gcr.io/<GCPプロジェクトID>/<イメージ名>:<タグ>
$ docker push gcr.io/<GCPプロジェクトID>/<イメージ名>:<タグ>
```

FYI: Cloud Shellを使っていない方は下記を参照ください。  
https://cloud.google.com/container-registry/docs/pushing-and-pulling?hl=ja

GCPコンソール左メニューから「ツール」→「Container Registry」を参照し、イメージが登録されていることを確認します。

## Dockerビルド

Dockerfileという設定ファイルを用いて、Dockerイメージをビルドすることができます。

ここでは独自WEBアプリケーションイメージをビルドします。

まず、作業ディレクトリを作成し、そこに移動します。

```
$ mkdir webapp
$ cd webapp
```

デプロイするWEBアプリケーションを作成します。  
ここではGo言語で書きます。  
（本ステップで作成したイメージはそのまま後続ステップでも使用します）

[helloworld.go](https://github.com/knightso/shiz-gke-handson/commit/92082a166f16d46a55b8b1f2e98f754c2d9f98b1#diff-e2748ae9efc46e149a72e86a95c56c46)

実行してブラウザで動作を確認してください。  

```
$ go run helloworld.go
```

次にDockerfileを記述します。

[Dockerfile](https://github.com/knightso/shiz-gke-handson/commit/92082a166f16d46a55b8b1f2e98f754c2d9f98b1#diff-91b0341ec8d1eed7ca8faf41a15fe8dc)

FYI: [Docker Hub golangイメージ](https://hub.docker.com/_/golang)

ビルドします。

```
$ docker build -t helloworld .
```

作成したイメージからコンテナを起動して動作確認してみてください。

また、Container Registryにpushしてみてください。

```
$ docker run -p 8080:80 helloworld
```

```
$ docker tag helloworld gcr.io/shiz-gke-handson/helloworld
$ docker push gcr.io/shiz-gke-handson/helloworld
```


