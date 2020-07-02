# Dockerとは

FYI:  
* [Docker overview](https://docs.docker.com/get-started/overview/)

Dockerとは、インフラから隔離された環境（所謂コンテナ）でアプリケーションを開発、デプロイ、実行する為のプラットフォームです。

Dockerを用いることで下記メリットを得ることができます。  
* コンテナという単位でパッケージ化してユーザー間や環境間でコピー、共有できる
* 開発環境、テスト環境、本番環境など異なる環境で同じ様に動作することを期待できる
* 軽量
* 高速（ビルド、デプロイ、実行）

## コンテナとVMの違い

<img src="https://docs.docker.com/images/Container%402x.png" width="500"/>
<img src="https://docs.docker.com/images/VM%402x.png" width="500"/>

（画像引用: https://docs.docker.com/get-started/）

## アーキテクチャと用語

<img src="https://docs.docker.com/engine/images/architecture.svg" width="800"/>

(画像引用: https://docs.docker.com/get-started/overview/#docker-architecture)

## Dockerエンジン

Dockerはクライアントサーバー型アーキテクチャとなっています。  
リクエストを受け取り処理を行うサーバー（Dockerデーモン）と、それに対してリクエストを送信するクライアント（Dockerクライアント）をひっくるめてDockerエンジンと呼びます。

## Dockerデーモン

Dockerデーモン（dockerd）はDocker APIリクエストを受け取ってDockerオブジェクト（イメージ、コンテナ、ネットワーク、ファイルシステムetc）の管理を行います。

## Dockerクライアント

Dockerクライアント（docker）はDockerデーモンのAPIにリクエストを送信する為のコマンドです。

## Dockerレジストリ

DockerレジストリはDockerイメージを保存する空間です。レジストリに登録することで他のユーザーとイメージを共有することができます。  
Docker社が提供している `Docker Hub` がメジャーですが、本ハンズオンではGCPのサービスである[Container Registry](https://cloud.google.com/container-registry/docs/overview?hl=ja)を利用します。

## イメージ

イメージは、Dockerコンテナを作成する為の手順を含む読み込み専用のテンプレートです。  
Kubernetes(GKE)を利用する場合はまずイメージを用意して、そこからコンテナをデプロイする手順となります。
イメージは他の既存イメージをベースにして作成することもできます。

## コンテナ

コンテナは、イメージを元に作成された実行可能なインスタンスです。  
コンテナはデフォルトで他のコンテナやホストマシンのネットワークやファイルシステムから隔離されていますが、設定により細かく制御することが可能です。

