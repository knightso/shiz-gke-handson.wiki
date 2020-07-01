本ハンズオンでは、各参加者の環境を合わせる為、Google Cloud Platform(GCP)のCloud Shellを利用します。  
Cloud ShellにはFirebaseコマンドラインツールがすでにインストールされています。

すでに自分のローカルに環境を準備されている方はそちらを使っていただいて構いませんが、ローカル環境（特にWindows）の不具合やエラーに関してサポートしきれない可能性がありますのでご了承ください。

※FirebaseとGCPは密接に関連していますが、Firebaseの基本的な機能のみ利用するのであれば本来GCP管理コンソールの利用は不要です。本ハンズオンではあくまで開発環境として利用します。

## GCPコンソール

GCPコンソールを表示。
https://console.cloud.google.com/

初めての利用の際は国の選択や利用規約の同意が求められます。

![スクリーンショット 2020-06-09 11 07 16](https://user-images.githubusercontent.com/3641638/84098142-6e660f80-aa41-11ea-8630-4da6a2ce5cbe.png)

「日本」を選択し「同意して続行」。

![スクリーンショット 2020-06-09 11 29 05](https://user-images.githubusercontent.com/3641638/84099409-812e1380-aa44-11ea-93ec-1db53b6c2493.png)

画面上部「プロジェクトの選択」から、Step1で作成したプロジェクトを選択。

## Cloud Shell起動

![スクリーンショット 2020-06-09 11 38 50](https://user-images.githubusercontent.com/3641638/84100015-efbfa100-aa45-11ea-86e4-47a0e4ea3ec7.png)

画面右上の「クラウドシェルをアクティブにする」アイコンをクリック。

画面下部に確認が表示されるので「続行」をクリック。

Cloud Shellターミナルが表示される。

![スクリーンショット 2020-06-09 11 43 22](https://user-images.githubusercontent.com/3641638/84100286-80967c80-aa46-11ea-91da-27167406abd9.png)

Tips: Cloud Shell右上の「新しいウィンドウで開く」アイコンをクリックすると別ウィンドウ（タブ）に分離することが出来ます。

![スクリーンショット 2020-06-09 11 44 31](https://user-images.githubusercontent.com/3641638/84100439-d66b2480-aa46-11ea-9842-447acff83681.png)

Tips: Cloud Shell右上の「エディタを開く」アイコンをクリックするとエディタが開いてファイルの作成や編集を行えます。（もちろんターミナル上でvimも使えます）

![スクリーンショット 2020-06-09 11 49 12](https://user-images.githubusercontent.com/3641638/84100673-53969980-aa47-11ea-80c6-704c88ae6f93.png)
