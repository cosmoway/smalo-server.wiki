# WebSocket まわりの仕様

## Client(Phone) -> Server

### C-01. 接続時
```
{ "uuid" : "12345678-1234-1234-1234-123456789012" }
```

### C-02. 施錠リクエスト
```
{ "command" : "lock" }
```

### C-03. 解錠リクエスト
```
{ "command" : "unlock" }
```

----

## Server -> Client(Phone)

### S-01. 鍵の状態の通知
```
{ "state" : <state> }
```
`<state>` : **"unlocked"**, **"locked"**, **"unknown"**

----

## Edison -> Server

### E-01. 接続時
```
{ "uuid" : "12345678-1234-1234-1234-123456789012" }
```

### E-02. 鍵の状態変更の通知
```
{ "state" : <state> }
```
`<state>` : **"unlocked"**, **"locked"**, **"unknown"**

----

## Server -> Edison

### S-02. 施錠リクエスト
```
{ "command" : "lock" }
```

### S-03. 解錠リクエスト
```
{ "command" : "unlock" }
```
