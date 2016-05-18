# MySQL Database Schema

## テーブル構成

|-|論理名|物理名|備考|
|---|---|---|---|
|1|端末情報|devices|-|
|2|操作情報記録|operation_logs|物理（手動）での鍵操作も記録する。|
|3|管理者アカウント|admin_accounts|ひとまず１つだけ。|

### 1. 端末情報

|-|論理名|物理名|データ型|備考|
|---|---|---|---|---|
|1|端末固有識別子|uuid|varchar(36)|形式: 12345678-ABCD-ABCD-ABCD-123456789012 Unique制約|
|2|端末名|name|varchar(50)|※インデックス|
|3|鍵錠コード|key_lock_code|varchar(4)|key/lock|
|4|本登録フラグ|is_registered|boolean|-|
|5|有効フラグ|is_enabled|boolean|-|
|6|登録日時|created|datetime|-|
|7|更新日時|updated|datetime|-|

### 2. 操作情報記録（ログ）

|-|論理名|物理名|データ型|備考|
|---|---|---|---|---|
|1|ID|id|unsigned int|Primary Key Auto Increment|
|2|操作日時|operation_datetime|datetime|-|
|3|錠の状態|lock_status|varchar(9)|unlocked:開いた/locked:締まった/unlocking:開けようとした/locking:閉めようとした/unknown:わからない, ※インデックス|
|4|端末固有識別子|device_uuid|varchar(36)|形式: 12345678-ABCD-ABCD-ABCD-123456789012、※インデックス|
|5|端末名|device_name|varchar(50)|-|

### 3. 管理者アカウント

|-|論理名|物理名|データ型|備考|
|---|---|---|---|---|
|1|ID|id|unsigned int|Primary Key Auto Increment|
|2|アカウントID|account_id|varchar(64)|※インデックス|
|3|パスワード（ハッシュ済み）|hashed_password|varchar(64)|sha256 ※インデックス|
|4|有効フラグ|is_enabled|boolean|-|
|5|登録日時|created|datetime|-|
|6|更新日時|updated|datetime|-|


## MySQLでの準備・作業内容を記述

```
-- データベースを作成
CREATE DATABASE smalo_db;

-- 接続ユーザーを作成
CREATE USER small@localhost IDENTIFIED BY 'RoMV35ZMQKKLQa8i';
GRANT ALL ON smalo_db.* TO smalo@localhost;


-- 各テーブルを作成
USE smalo_db;

-- TABLE: devices
CREATE TABLE devices (
  uuid VARCHAR(36) NOT NULL,
  name VARCHAR(50),
  key_lock_code VARCHAR(4) NOT NULL,
  is_registered BOOLEAN NOT NULL DEFAULT 0,
  is_enabled BOOLEAN NOT NULL DEFAULT 0,
  created DATETIME,
  updated DATETIME,
  UNIQUE uuid_uniq1 (uuid),
  INDEX name_idx1 (name)
) ENGINE = InnoDB
;

-- TABLE: operation_logs
CREATE TABLE operation_logs (
  id INT UNSIGNED NOT NULL AUTO_INCREMENT,
  operation_datetime DATETIME,
  lock_status VARCHAR(9) NOT NULL,
  device_uuid VARCHAR(36) NOT NULL,
  device_name VARCHAR(50) NOT NULL,
  PRIMARY KEY (id),
  INDEX device_uuid_idx1 (device_uuid)
) ENGINE = InnoDB
;

-- TABLE: admin_accounts
CREATE TABLE admin_accounts (
  id INT UNSIGNED NOT NULL AUTO_INCREMENT,
  account_id VARCHAR(64) NOT NULL,
  hashed_password VARCHAR(64) NOT NULL,
  is_enabled BOOLEAN NOT NULL DEFAULT 0,
  created DATETIME,
  updated DATETIME,
  PRIMARY KEY (id),
  INDEX account_id_password_idx1 (account_id, hashed_password)
) ENGINE = InnoDB
;
```