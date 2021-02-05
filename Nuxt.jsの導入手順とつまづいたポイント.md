1. `frontend`ディレクトリを追加

`$ touch frontend`

2. `frontend`ディレクトリ内に`Dockerfile`を作成

```
FROM node:14.3

WORKDIR /app

ENV LANG C.UTF-8
ENV TZ Asia/Tokyo

RUN apt-get update -y && \
    apt-get upgrade -y && \
    npm install npm@6.14.4 && \
    npm install ejs@3.0.1 && \
    npm install nuxt@2.0.0 && \
    npm install -g create-nuxt-app@2.15.0 && \
    npm install defu@3.1.0

ADD . /app
```

3. `docker-compose.yml` に `frontend` の記述を追加

```
version: "3"

services:
  db:
    ...
  backend:
    ...

  frontend:
    container_name: front
    build: ./frontend/
    image: frontend
    volumes:
      - ./frontend:/app
    ports:
      - 3000:3000
    command: "npm run dev"
    networks:
      app_net:
        ipv4_address: '172.20.0.4'

networks:
  ...
```

- image を build

`$ docker-compose build`

`$ docker-compose run frontend npx create-nuxt-app`

- サーバーを登録

```
export default {
  mode: 'universal',
  server: {
    port: 3000,
    host: '0.0.0.0',
  },
・・・
```