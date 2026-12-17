---
title: Kubernetesに入門してみた 基本的な概念編
date: 2026-12-16
draft: false
---

# 目次

- [Kubernetesとは](#kubernetesとは)
    - [Kubernetesの特徴](#kubernetesの特徴)
    - [Kubernetesのコンポーネント図](#kubernetesのコンポーネント図)
- [どのようにして自動で管理されるのか](#どのようにして自動で管理されるのか)
- [Pod](#pod)
    - [Namespaceとは](#namespaceとは)
- [Deployment](#deployment)
    - [ReplicaSetとDeployment](#replicasetとdeployment)
    - [Deploymentのマニフェスト例](#deploymentのマニフェスト例)
- [Serviceとは](#serviceとは)
    - [クラスタ内のPod間通信](#クラスタ内のpod間通信)
    - [外部からのアクセス](#外部からのアクセス)
- [アーキテクチャ](#アーキテクチャ)
- [まとめと次回予告](#まとめと次回予告)
- [参考資料](#参考資料)

# Kubernetesとは
Kubernetesは、「コンテナ化されたアプリケーションのデプロイ、スケーリング、管理を自動化するためのオープンソースのプラットフォーム」です。前回学習したDockerだけでもコンテナの作成や実行は可能ですが、以下のような課題がありました。

- 障害発生時に、各コンテナの設定・復旧を１つずつするのが大変
- コンテナの仕様を変更した場合、全てのコンテナを再構築する必要がある
- コンテナの数が増えると、どのコンテナがどのサーバーで動いているか把握するのが大変

これらの問題を解決するために、Kubernetesが使われます。

## Kubernetesの特徴
Kubernetesは、コンテナの管理を自動化するための機能を提供しています。主な特徴として以下のものがあります。

- **自動スケーリング**: コンテナの負荷に応じて、自動的にコンテナの数を増減させることができます。
- **IaC(Infrastructure as Code)**: コンテナの設定をYAMLファイルとして管理することができ、再現性のある環境構築が可能です。
- **自己修復**: 障害が発生した場合、Kubernetesは自動的にコンテナを再起動したり、別のノードに作り直したりすることで、サービスの継続性を確保します。

## Kubernetesのコンポーネント図
![Kubernetesのコンポーネント図](/blog/images/kubernetes-architecture.svg)

※矢印は、接続や指示を出す側から受ける側に向いています。


# どのようにして自動で管理されるのか
「あるべき状態」と「現在の状態」を比較して、差分があれば埋める処理を、ずっと繰り返します。これを「Reconciliation Loop(調整ループ)」と呼びます。この「あるべき状態」は、ユーザーがYAMLファイルで定義した内容です。Kubernetesは、この「あるべき状態」を常に監視し、現在の状態と比較して差分があれば、自動的に修正します。
次で説明するPodやDeployment、Serviceなどのリソースも、この「あるべき状態」と「現在の状態」を比較して、自動的に管理されます。

# Pod
Podは、Kubernetesの最小単位のリソースです。Podは、1つ以上のコンテナをまとめて管理するための単位であり、同じPod内のコンテナは、同じネットワーク空間を共有します。つまり、同じPod内のコンテナは、localhostで通信することができます。
以下は、Nginxのコンテナを1つだけ持つPodのマニフェスト例（`nginx-pod.yaml`）です。
```yaml
apiVersion: v1
kind: Pod
metadata:
    name: nginx
spec:
    containers:
    - name: nginx
      image: nginx:latest
      ports:
      - containerPort: 80
```

## Namespaceとは
namespaceは、Kubernetesのリソースを論理的に分割するための単位です。namespaceを使うことで、同じ名前のPodやServiceなどのリソースを複数作成することができます。namespaceを指定しない場合、デフォルトで"default"というnamespaceが使用されます。他にも、"kube-system"や"kube-public","kube-node-lease"などのクラスタ管理者用のnamespaceが存在します。

```bash
kubectl create namespace dev    # 先にnamespaceを作成する
kubectl apply -f nginx-pod.yaml --namespace=dev
```
これで先程のマニフェストをdevというnamespaceに作成することができます。

# Deployment
## ReplicaSetとDeployment
まずDeploymentを理解するには、ReplicaSetを理解する必要があります。ReplicaSetは、指定した数のPodを常に維持するためのリソースです。例えば、3つのPodを維持するようにReplicaSetを設定すると、1つのPodが削除された場合、自動的に新しいPodが作成され、常に3つのPodが稼働している状態を保ちます。

Deploymentは、ReplicaSetを管理するためのリソースです。Deploymentを使うことで、Podの更新やロールバックなどの操作を簡単に行うことができます。Deploymentは、ReplicaSetを作成し、そのReplicaSetが指定した数のPodを維持するように管理します。

## Deploymentのマニフェスト例
以下は、Nginxのコンテナを3つ持つDeploymentのマニフェスト例（`nginx-deployment.yaml`）です。
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
    name: nginx-deployment
    labels:
        component: nginx
spec:
    replicas: 3         # ReplicaSetのPod数
    selector:
        matchLabels:
            component: nginx        # Deployment配下のPodを識別するためのラベル
    template:       # 作成するPodの内容
        metadata:
            labels:
                component: nginx
        spec:
            containers:
            - name: nginx
              image: nginx:latest
              ports:
              - containerPort: 80
```
このように、Deploymentでは、Podのレプリカ数やラベル、コンテナの設定などを定義することができます。Deploymentを作成すると、Kubernetesは自動的にReplicaSetを作成し、指定した数のPodを維持します。

# Serviceとは
Serviceは、Podの集合に対して、安定したネットワークアクセスを提供するためのリソースです。Podは一時的な存在であり、作り直されるとIPアドレスが変わることがあります。そのため、Podに直接アクセスすることは困難です。Serviceを使うことで、Podの集合に対して、固定されたIPアドレスやDNS名を提供し、Podへのアクセスを容易にします。

以下の４つのタイプのServiceがあります。
- ClusterIP: デフォルトのタイプで、クラスタ内からのみアクセス可能なIPアドレスを提供します。
- NodePort: クラスタ外部からアクセス可能なポートを提供します。
- LoadBalancer: クラウドプロバイダのロードバランサを利用して、外部からアクセス可能なIPアドレスを提供します。
- ExternalName: DNS名を指定して、外部のサービスにアクセスするためのServiceです。
NodePortやLoadBalancerを使うことで、クラスタ外部からPodにアクセスすることができます。

## クラスタ内のPod間通信
1. １つ１つのPodが持っているIPアドレスを使う
2. ServiceのClusterIPを使う

```yaml
apiVersion: v1
kind: Service
metadata:
    name: nginx-service
spec:
    type: ClusterIP         # ClusterIP, NodePort, LoadBalancer, ExternalNameのいずれかを指定
    selector:
        component: nginx    # 通信先のPodを指定する
    ports:
        - protocol: TCP     # 待ち受けるPortやプロトコルを指定する
          port: 80
          targetPort: 80
```

## 外部からのアクセス
外部からのアクセスは、NodePortやLoadBalancerのServiceを使うことで可能になります。NodePortは、クラスタ内の各ノードに対して、指定したポート番号でアクセスできるようにします。LoadBalancerは、クラウドプロバイダのロードバランサを利用して、外部からアクセス可能なIPアドレスを提供します。

以下が、NodePortのServiceのマニフェスト例です。
```yaml
apiVersion: v1
kind: Service
metadata:
    name: nginx-service
spec:
    type: NodePort
    selector:
        component: nginx
    ports:
        - protocol: TCP
          port: 80
          targetPort: 80
          nodePort: 30080      # クラスタ外部からアクセスするためのポート番号を指定する
```

# アーキテクチャ
ここまでに説明したリソースの関係を、1つの図にまとめると以下のようになります。

![PodやDeployment、Serviceの関係図](/blog/images/kubernetes-resources.svg)

図には2つの流れがあります。

- **管理の流れ（青）**: DeploymentがReplicaSetを作成し、ReplicaSetが3つのPodを維持します。
- **通信の流れ（オレンジ）**: 利用者からの通信をServiceが受け取り、いずれかのPodに振り分けます。

Serviceは、Podの名前やIPアドレスではなく、`component: nginx`というラベルを目印に通信先を探します。そのため、Podが作り直されて名前やIPアドレスが変わっても、同じラベルが付いていれば通信を届けることができます。

# まとめと次回予告
今回は、Kubernetesの基本的な概念についてまとめました。

- **Kubernetes**: 「あるべき状態」と「現在の状態」の差分を埋め続けることで、コンテナを自動で管理する
- **Pod**: コンテナを動かす最小単位
- **ReplicaSet**: 指定した数のPodを維持する
- **Deployment**: ReplicaSetを管理し、更新やロールバックを行う
- **Service**: 入れ替わるPodに対して、変わらない窓口を提供する

次回は実践編として、kindを使って自分のPCにKubernetesクラスタを作り、今回のマニフェストを実際に動かします。Podをわざと削除したり、存在しないイメージを指定したりして、自己修復の様子やトラブルシューティングの方法を確認する予定です。

# 参考資料
- [サイボウズ新人研修資料](https://speakerdeck.com/cybozuinsideout/introduction-to-kubernetes)
- [IIJ Bootcamp](https://iij.github.io/bootcamp/development/kubernetes/)
