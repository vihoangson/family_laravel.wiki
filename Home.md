
## Cấu hình

Điền 2 thông số này vào file .env [.env](https://github.com/vihoangson/family_laravel/blob/master/.env.example)

> `key_simsimi=`

> `key_chatwork=`

[AIController](https://github.com/vihoangson/family_laravel/blob/master/app/Http/Controllers/api/AIController.php) gọi trait [AI_trait](https://github.com/vihoangson/family_laravel/blob/master/app/Traits/AI_trait.php)

Method điều khiển sisimi

AIController::hookchatwork

[filter_text](filter_text)