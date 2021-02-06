- `Gemfile`に追加

devとtest環境に`gem 'rspec-rails'`を追加

- インストール

`$ docker-compose run backend rails g rspec:install`

- 初期化

`$ docker-compose run backend bundle exec rspec`