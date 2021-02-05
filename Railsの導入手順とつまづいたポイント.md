## 導入手順

1. Railsのプロジェクトをいれるための`backend`ディレクトリを作成

`$ mkdir backend`

2. `backend`内で`Gemfile`を作成（`backend/Gemfile`）

`$ bundle init`

```
# Gemfile
gem 'rails', '6.0.3.4'
```

このときに空の`Gemfile.lock`も追加

`touch Gemfile.lock`

3. `backend`内で`Dockerfile`を作成（`backend/Dockerfile`）

```
FROM ruby:2.6.6

ENV LANG C.UTF-8
ENV TZ Asia/Tokyo

RUN mkdir /app
WORKDIR /app

ADD Gemfile /app/Gemfile

RUN apt-get update -qq && \
  apt-get install -y build-essential \
  libpq-dev \
  sudo \
  gem install bundler:2.0.1

RUN bundle install

ADD . /app
```

4. ルートディレクトリ内で`docker-compose.yml`を作成（`docker-compose.yml`）

```
version: "3"

services:
  db:
    container_name: db
    image: mysql:5.7.30
    environment:
      TZ: Asia/Tokyo
      MYSQL_ALLOW_EMPTY_PASSWORD: "yes"
    volumes:
      - mysql_data:/var/lib/mysql
    ports:
      - 3307:3306
    networks:
      app_net:
        ipv4_address: '172.20.0.2'

  backend:
    container_name: backend
    build: ./backend/
    image: backend
    command: bundle exec rails server -b 0.0.0.0
    tty: true
    stdin_open: true
    volumes:
      - ./backend:/app:cached
      - bundle_data:/usr/local/bundle:cached
      - /app/vendor
      - /app/tmp
      - /app/log
      - /app/.git
    environment:
      TZ: Asia/Tokyo
    depends_on:
      - db
    ports:
      - 5000:3000 # ポートフォワード
    networks:
      app_net:
        ipv4_address: '172.20.0.3'

networks:
  app_net:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 172.20.0.0/24

volumes:
  mysql_data:
  bundle_data:
```

`volumes`で管理していることに注目しておく。

5. APIモードで`Rails new`

`$ docker-compose run backend rails new . --api --force --database=mysql`

6. database.ymlを編集（`backend/config/database.yml`）

```
default: &default
  adapter: mysql2
  encoding: utf8mb4
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>
  username: root
  password:

development:
  <<: *default
  host: db
  database: app_development
test:
  <<: *default
  host: <%= ENV['DB_HOST'] || 'db' %>
  database: app_test
```

7. `backend`内で`bundle install`

`$ docker-compose run backend bundle install`

8. コンテナ作成

`$ docker-compose build`

9. データベース作成

`$ docker-compose run backend rails db:create`

ここまでして`$ docker-compose up`でrailsプロジェクトが立ち上がる。

## つまづいたポイント

- `volumes`で管理している場合は`docker-compose build`の`bundle install`が反映されない。

gemをvolumeで管理しない → docker-compose buildでgemを管理する。

gemをvolumeで管理する → docker-compose run 'コンテナ' bundle installでgemを管理する。

参考記事：https://qiita.com/hokita222/items/49f4ca54835e08fdd6b2

- execとrunの使い分け

docker-compose run 〜：コンテナ起動してコマンド実行

docker-compose exec 〜：起動中のコンテナでコマンド実行

コンテナが起動していない状態で`exec`の方をするとエラーになる.

`ERROR: No container found for web_1`

参考記事：https://qiita.com/Nishi53454367/items/9ca85eede43e492c7cd4