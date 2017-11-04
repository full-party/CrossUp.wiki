# ソースコード
masterマージをトリガーとして自動リリースされるので、ソースコードのリリースはmasterマージとする。

# DB系
- herokuで運用作業が発生するのでheroku-cliをインストールする。
- またcollaboratorとして登録する必要があるため、デプロイ権限追加を`naoki0531`までまず連絡する。

## インストール

```
brew install heroku/brew/heroku
heroku git:clone -a kakumemo
```

## DBマイグレーション
```
heroku login
heroku run php artisan migrate --app kakumemo
```

## マスターデータ更新
```
heroku login
heroku run php artisan db:seed --app kakumemo
```