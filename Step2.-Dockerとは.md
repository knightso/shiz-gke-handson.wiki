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
