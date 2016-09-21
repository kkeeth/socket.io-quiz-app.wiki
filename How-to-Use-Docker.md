# How to Use Docker

## WindowsとMacで環境構築する。
1. [Docker for Mac] (https://docs.docker.com/docker-for-mac/) をインストールする。
※インストール時にDocker-EngineとDocker-Composeが含まれていること

## Docker-Composeで複数のコンテナを同時に機動させる
1. イメージをビルドする(docker-compose.ymlがあるディレクトリ内で)

`docker-compose build`

2. イメージからコンテナを起動させる

`docker-compose up`

