Step 3で作成したアプリケーションをGKEにデプロイします。

## クラスタ作成

GCPコンソール右メニューから「コンピューティング」→「kubernetes Engine」を選択。  
「クラスタを作成」をクリック。  
「Kubernetes Engine API を有効にしています。1 分以上かかることがあります。」という表示が出た場合は待機して下さい。

![スクリーンショット 2020-07-03 14 22 10](https://user-images.githubusercontent.com/3641638/86434571-bd4d4f00-bd38-11ea-9ac2-e37dfd018f90.png)

下記変更。あとはデフォルトのままでOKです。

* 名前 - 任意ですが共有サンドボックスを利用されている方は判別しやすい用ユーザー名をつけておいてください。
* ゾーン - asia-northeast1-a ※末尾アルファベットはどこでもOK

「作成」をクリック。  
クラスタが作成されるのを待ちます（少し時間がかかります）。

## デプロイ

GCPコンソールKubernetes Engineメニューから「クラスタ」を選択。画面上部の「デプロイ」をクリック。

![スクリーンショット 2020-07-03 14 40 17](https://user-images.githubusercontent.com/3641638/86435558-3352b580-bd3b-11ea-82d3-aa23a699435e.png)

「コンテナの編集」画面で「既存のコンテナイメージ」を選択し、「イメージパス」にStep 3でContainer Registoryにpushしたhelloworldイメージを選択。  
他はそのままで「完了」、「続行」を続けてクリック。

「構成」設定画面が表示されるのでは名前のみ `helloworld` に変更。ラベルの値も自動でhelloworldに変更されることを確認してください。

後の手順で使うので構成yamlを表示し、コピー＆保存しておいてください。（ファイル名:deployment.yaml）

「デプロイ」をクリック。

## サービスの公開

Podにデプロイされたアプリケーションを外部からアクセス出来る様にする為に、サービスを公開する必要があります。

GCPコンソールKubernetes Engine左部メニューから「ワークロード」を選択。画面上部の「デプロイ」をクリック。  
「サービスの公開」→「公開」をクリック。

![スクリーンショット 2020-07-03 15 00 25](https://user-images.githubusercontent.com/3641638/86436840-0c49b300-bd3e-11ea-9281-d0c032eeafc1.png)

「新しいポートマッピング」の設定はそのまま（ポート:80、プロトコル:TCP）で「完了」をクリック。

後の手順で使うので「YAMLを表示」で設定YAMLを表示し、コピー＆保存しておく。（ファイル名:service.yaml）

「公開」をクリック。

GCPコンソールKubernetes Engine左部メニューから「ServicesとIngress」を選択、作成したサービスを選択して「サービスの詳細」画面を表示。

「外部エンドポイント」のホスト＆ポートをクリックしてhelloworldアプリが動作していることを確認してください。

## Ingressでhttpsアクセス

GCPコンソールKubernetes Engine左部メニューから「ServicesとIngress」を選択、作成したサービスを選択して画面上部「INGRESSを作成」をクリック。

![スクリーンショット 2020-07-03 15 19 32](https://user-images.githubusercontent.com/3641638/86438033-ba565c80-bd40-11ea-9805-ad983d628620.png)

「Ingressタイプ」が「外部HTTP/Sロードバランサ」になっていることを確認し、任意の名前（ここではhelloworld-ingress）を設定。

「Host and path rules」を選択し、Backendsに作成済サービスを選択。

「Frontend configuration」を選択し、プロトコル「HTTPS」を選択。「証明書」で「新しい証明書を作成」を選択し、秘密鍵と証明書を登録。

証明書生成手順  
```
$ openssl genrsa -out helloworld.key 2048
$ openssl req -new -key helloworld.key -out helloworld.csr
$ openssl x509 -in helloworld.csr -out helloworld.crt -req -signkey helloworld.key -days 365
```

「Preview setup and YAML」を選択し、「INGRESS YAML」から設定YAML内容をコピー＆保存しておいてください。

「CREATE」ボタンをクリックする。INGRESS作成には少し時間がかかります。

ブラウザで確認。※Chromeだとオレオレ証明書表示できないのでSafariで開きます

## YAMLによるデプロイ

まず事前準備として下記コマンドを実行します。

```
$ gcloud config set project <プロジェクトID>
$ gcloud container clusters get-credentials <クラスタ名> --zone=<ゾーン名 例:asia-northeast1-a>
```

これにより、kubectlコマンドにクラスタが紐づきます。

アプリ（Pod）をデプロイします。

```
$ kubectl apply -f deployment.yaml
```

サービスをデプロイします。

```
$ kubectl apply -f service.yaml 
```

Ingressをデプロイします。

```
$ kubectl apply -f ingress.yaml
```

# 最後に（重要！！！）

作成したクラスタを削除しておいてください。忘れると継続して課金が発生します。

Compute Engineのインスタンスも確認しておくと安心です。
