# APIドキュメントのサンプル

## Signup API
### Method/Endpoint
```http
POST /signup
```
### Request body
|key|value|discription|
|---|---|---|
|user_name|hogehoge|登録するユーザー名|
|user_password|mypassword|登録するパスワード|

---

## Login API
### Method/Endpoint
```http
POST /login
```
### Request body
|key|value|discription|
|---|---|---|
|user_name|hogehoge|登録したユーザー名|
|user_password|mypassword|登録したパスワード|

### Response Header
```http
Authorization: Bearer/JWT
```

---

## Get user API
### Method/Endpoint
```http
GET /api/v1/user
```
### Request Header
```http
Authorization: Bearer/JWT
```
### Response Header
```http
Content-Type: Application/json
```
### Response Body
```json
{
  "user_name":"login_user_hoge",
  "user_description":"user_description_hoge",
}
```

---

## List users API
### Method/Endpoint
```http
GET /api/v1/users
```
### Request Header
```http
Authorization: Bearer/JWT
```
### Response Header
```http
Content-Type: Application/json
```
### Response Body
```json
{ 
  "users":[
    {
      "id":1,
      "user_name":"user_hoge",
      "user_description":"user_description_hoge",
      "created_at":"2017-10-06 07:25:42",
    },
    { 
      "id":2,
      "user_name":"user_fuga",
      "user_description":"user_description_fuga",
      "created_at":"2017-10-06 07:25:42",
    },
    //...
  ]
}
```

---

## Delete user API
### Method/Endpoint
```http
DELETE /api/v1/user
```
### Request Header
```http
Authorization: Bearer/JWT
```

---

## Update username API
### Method/Endpoint
```http
PUT /api/v1/user/name
```
### Request Header
```http
Authorization: Bearer/JWT
```
### Request body
|key|value|discription|
|---|---|---|
|user_name|fugafuga|新しいユーザー名|

---

## Update password API
### Method/Endpoint
```http
PUT /api/v1/user/password
```
### Request Header
```http
Authorization: Bearer/JWT
```
### Request body
|key|value|discription|
|---|---|---|
|user_password|newpassword|新しいパスワード|

---

## Update discription API
### Method/Endpoint
```http
PUT /api/v1/user/discription
```
### Request Header
```http
Authorization: Bearer/JWT
```
### Request body
|key|value|discription|
|---|---|---|
|user_discription|Hello, world|新しい説明|
