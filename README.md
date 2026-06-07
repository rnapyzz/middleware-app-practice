# middleware-app-practice

## 概要
Laravel Tutorial ミドルウェア

## 使用技術
- PHP 8.x
- Laravel 10.x
- カスタムミドルウェア
- Laravel Fortify (認証)

## 学んだこと
- make:middleware でミドルウェアを作成する
- 

## 動作確認
コンテナを起動
```
./vendor/bin/sail up -d
```
- http://localhost へアクセス
- 管理者ユーザーで管理者ページが表示されることを確認
- 一般ユーザーで管理者ページが表示できないことを確認
