# MySQL Database Schema 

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