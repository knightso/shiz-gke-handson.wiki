## Kubernetes（k8s）とは

FYI:  
[Kubernetesとは何か？](https://kubernetes.io/ja/docs/concepts/overview/what-is-kubernetes/)

### 概要

* 元々はGoogleで開発されたコンテナオーケストレーションツール
* 2014年にオープンソースとして公開され、2016年にCloud Native Computing Foundation（CNCF）に移管
* 宣言的なコンテナ管理
* ポータビリティ
* 柔軟性（着脱可能な機能部品）
* 複数のサーバー（ノード）上でコンテナを分散実行
* CPUやネットワーク、ストレージなどのリソースを動的に割り当て

## Google Kubernetes Engine（GKE）とは

FYI:   
[Google Kubernetes Engine](https://cloud.google.com/kubernetes-engine?hl=ja)  
[すべての機能](https://cloud.google.com/kubernetes-engine?hl=ja#all-features)  
[Pricing](https://cloud.google.com/kubernetes-engine/pricing)

## 主なコンポーネント

FYI:  
[Kubernetesのコンポーネント](https://kubernetes.io/ja/docs/concepts/overview/components/)

### クラスター

ノードの集合。

### ノード

コンテナ化されたアプリケーションを実行するワーカーマシン。
マスターノードとワーカーノードから構成されます。

### マスターノード

クラスター内のワーカーノードとPodを管理するノード。

### ワーカーノード

Podをホストするノード。

### Pod

クラスターで実行されているプロセス。  
アプリケーションのコンテナ（単数または複数）、ストレージ、ネットワークIP、コンテナ実行方法を管理するオプションをカプセル化しています。

### Service

Podの集合で実行されているアプリケーションをネットワークサービスとして公開する抽象的な方法。

### Ingress

クラスター内のServiceに対する外部からのアクセス(主にHTTP)を管理するAPIオブジェクト。  
負荷分散、SSL終端、名前ベースの仮想ホスティングの機能を提供します。

