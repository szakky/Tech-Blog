---
title: "Kubernetes入門してみた 導入とDocker編"
date: 2026-12-15
draft: false
---

# 目次

- [学習の流れ](#学習の流れ)
- [学習の目的](#学習の目的)
- [学習内容](#学習内容)
    - [DockerとKubernetesの関係](#dockerとkubernetesの関係)
    - [Docker](#docker)
        - [docker runコマンド](#docker-runコマンド)
        - [Docker イメージ](#docker-イメージ)
        - [マルチステージビルドについて](#マルチステージビルドについて)
- [学習で使ったもの](#学習で使ったもの)
    - [技術書](#技術書)
    - [参考サイト](#参考サイト)
    - [参考GitHubリポジトリ](#参考githubリポジトリ)

# 学習の流れ
とりあえず、無料で見れる企業の技術ブログや新人研修資料などから大まかな知識をキャッチアップしました。
その次に、「つくって、壊して、直して学ぶKubernetes入門」を軸に、１テーマごとに「読む->作る->壊す->直す」を繰り返して実践しながら学習しました。
より詳しく知りたいことなどは、Kubernetes完全ガイドや公式ドキュメントを見ながら進めました。

# 学習の目的
目的は、既存のKubernetesクラスタを触れるようになり、その中にあるアプリケーションのアップデートやトラブルシューティングができるようになることです。

# 学習内容  
## DockerとKubernetesの関係 
大まかに言うと、Dockerはコンテナを作るためのツールで、Kubernetesはそのコンテナを管理するためのツールです。
Kubernetesは、コンテナがないと動かないので、Dockerの知識があるとKubernetesの理解が早くなります。
なので、まずはDockerの学習から始めました。

## Docker
このサイト(https://qiita.com/Sicut_study/items/4f301d000ecee98e78c9)からDockerをゲーム機に例えると、ゲーム機はDockerで、１つ１つのゲームソフトはコンテナに例えられるとわかりやすいです。他のゲーム機(Docker環境)でも同じゲームソフト(コンテナ)を動かすことができるのがDockerの強みです。
Dockerの学習では、まずはDockerのインストールから始めました。
Dockerのインストールは、公式ドキュメントに沿って進めました。
私はコマンドでインストールしましたが、GUIでインストールすることもできます。
以降は、コマンドでDockerを操作することを前提に学習しました。（GUIで操作することもできますが、コマンドで操作する方がKubernetesの学習に役立つと思います。）

### docker runコマンド
docker runコマンドは、Dockerコンテナを起動するためのコマンドです。
docker runコマンドの基本的な書き方は以下の通りです。
```
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```
例えば、以下のコマンドを実行すると、nginxのコンテナが起動します。
```
docker run --rm --detach --publish 8080:80 --name web nginx:latest
```

実行結果
```
$ docker run --rm --detach --pubulish 8080:80 --name web nginx:latest
Unable to find image 'nginx:latest' locally
latest: Pulling from library/nginx
d9f8b3e1b7c6: Pull complete
Digest: sha256:1a2b3c4d5e6f7g
Status: Downloaded newer image for nginx:latest
```
ブラウザでhttp://localhost:8080にアクセスすると、nginxのウェルカムページが表示されます。
これをゲーム機で例えると、docker runコマンドはゲーム機にNginxのゲームソフトを入れて起動することに例えられます。

library/nginxのlatestタグのイメージがローカルにない場合、Dockerは自動的にDocker Hubからイメージをダウンロードします。
コマンドの引数を詳しく説明すると、
--rm：コンテナを停止したときに自動的に削除するオプション
--detach：コンテナをバックグラウンドで実行するオプション  #-dと省略できる
--publish：ホストのポートとコンテナのポートを紐付けるオプション  #-pと省略できる
--name：コンテナの名前を指定するオプションです。

### Docker イメージ
Docker イメージは、アプリケーションを動かすために必要なファイルや設定をまとめたものです。
Docker imageは、Dockerfileというファイルを使って作成することができます。
Dockerfileは、コンテナを作るための設計図のようなものです。Dockerfileには、コンテナを作るための手順が書かれています。
Dockerfileの基本的な書き方は以下の通りです。
```
FROM <ベースイメージ>
RUN <コマンド>
COPY <コピー元> <コピー先>
CMD <コマンド>
```
例えば、以下のDockerfileを作成すると、nginxのコンテナを作ることができます。
```
FROM nginx:latest
COPY index.html /usr/share/nginx/html/index.html
```
このDockerfileでは、nginxのlatestタグのイメージをベースにして、index.htmlというファイルをコンテナの/usr/share/nginx/html/index.htmlにコピーしています。
Dockerfileを使ってDockerイメージを作成するには、以下のコマンドを実行します。
```
docker build -t my-nginx:v1 .
```
このコマンドを実行すると、my-nginxという名前で、v1タグの付いたDockerイメージが作成されます。

作成したイメージからコンテナを起動します。先ほど起動したwebコンテナが8080番ポートを使っているので、先に停止します。
```
docker stop web
docker run --rm -d -p 8080:80 --name my-web my-nginx:v1
```

docker imagesコマンドを実行すると、作成したDockerイメージが確認できます。
```
$ docker images
REPOSITORY          TAG       IMAGE ID       CREATED          SIZE
my-nginx            latest    1a2b3c4d5e6f   10 minutes ago   133MB
nginx               latest    1a2b3c4d5e6f   2 weeks ago     133MB
```

docker psコマンドを実行すると、起動しているコンテナが確認できます。
```
$ docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS          PORTS                  NAMES
1a2b3c4d5e6f   my-nginx:latest   "nginx -g 'daemon of…"   10 minutes ago   Up 10 minutes
````

docker stopコマンドを実行すると、起動しているコンテナを停止することができます。
```
docker stop <コンテナ名>
```

### マルチステージビルドについて
コンテナはなるべく軽く起動と更新が早い方が良いとされています。また、なるべく脆弱性を減らすためにコンテナに同封するライブラリやアプリケーションは必要最低限にすることが推奨されています。
そのため、Dockerfileを作成する際には、マルチステージビルドを使うことが推奨されています。
マルチステージビルドとは、複数のステージを使ってDockerイメージを作成する方法です。
マルチステージビルドを使うと、ビルドに必要なファイルやライブラリを含むステージと、実行に必要なファイルやライブラリを含むステージを分けることができます。
これにより、最終的なDockerイメージを軽量化することができます。
```
# ビルド用のステージ
FROM golang:1.16 AS builder
WORKDIR /app
COPY go.mod main.go ./
ENV CGO_ENABLED=0
RUN go build -o main .

# 実行用のステージ
FROM alpine:latest
WORKDIR /app
COPY --from=builder /app/main .
CMD ["./main"]
```
例えば、上記のDockerfileでは、golang:1.16をベースにしたビルド用のステージと、alpine:latestをベースにした実行用のステージを作成しています。
こうすることで、最終的なDockerイメージはalpine:latestをベースにした軽量なイメージになります。

# 学習で使ったもの

## 技術書
- つくって、壊して、直して学ぶKubernetes入門
- Kubernetes完全ガイド

## 参考サイト
- [Kubernetes公式ドキュメント](https://kubernetes.io/ja/docs/)
- [Docker公式ドキュメント](https://docs.docker.com/)
- [Dockerがわからない人へ。これ1本で0から学べる丁寧なDocker入門](https://qiita.com/Sicut_study/items/4f301d000ecee98e78c9)
- [IIJ Bootcamp](https://iij.github.io/bootcamp/development/kubernetes/)
- [サイボウズ新人研修資料](https://speakerdeck.com/cybozuinsideout/introduction-to-kubernetes)

## 参考GitHubリポジトリ
- [aoi1/bbf-kubernetes](https://github.com/aoi1/bbf-kubernetes) #つくって、壊して、直して学ぶKubernetes入門のサンプルコード
- [MasayaAoyama/kubernetes-perfect-guide](https://github.com/MasayaAoyama/kubernetes-perfect-guide/) #Kubernetes完全ガイドのサンプルコード

