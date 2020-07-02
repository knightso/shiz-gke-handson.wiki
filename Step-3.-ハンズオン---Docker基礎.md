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

デタッチします。

```
Ctrl+P, Ctrl+Q
```

または `-d` オプションで起動と同時にデタッチできます。

```
$ docker run -dit -p 8080:80 nginx
```


