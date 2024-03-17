## 制作物
* routes/api.phpにルーティングを設定
* Controllerを作成
php artisan make:controller [ファイル名]
* Requestを作成
php artisan make:request [ファイル名]
* Resourceを作成
php artisan make:resource [ファイル名]
* Usecaseを作成

## ルール
* GET → show
* POST → create
* PUT → update
* DELETE → destroy

## gitコマンド
他の人のプルリクエストのブランチに入る
* git fetch origin pull/{プルリクのNo}/head:{ブランチ名}
