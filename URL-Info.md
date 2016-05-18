# URL Info

* APIや管理画面のURL情報を記載します。

## API

### POST /api/v1/devices 

* 端末名及びUUIDを登録

- headers
    - Content-Type: application/json
- body

        {
            "uuid": "12345678-AAAA-BBBB-CCCC-123456789012",
            "name": "端末名",
            "isLock": true
        }

    - 項目: _isLock_ は、任意。設定時は、 `true` or `false`

- 成功時
    - StatusCode: **204 No Content**
- エラー時
    - StatusCode: **400 Bad Request**
    - StatusCode: **500 Internal Server Error**

## 管理画面

### ページ

|-|画面名|パス|備考|
|---|---|---|---|
|1|トップ|/admin/|-|
|2|ログイン|/admin/login|-|
|3|ログ一覧|/admin/logs|-|
|4|端末一覧（全て）|/admin/devices|-|
|5|端末一覧（仮登録）|/admin/devices/non_registered|-|

### AJAX

|-|機能|パス|備考|
|---|---|---|---|
|1|端末を本登録へ変更|/admin/devices/[uuid]/registered|bodyなし、成功時は、レスポンスコード:204を返却|
|2|端末を有効に|/admin/devices/[uuid]/enabled|同上|
|3|端末を無効に|/admin/devices/[uuid]/disabled|同上|