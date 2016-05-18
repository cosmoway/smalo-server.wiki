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