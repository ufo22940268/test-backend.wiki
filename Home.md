## Create User

`POST /user/create`

### Parameter

- name `String`
- description `String`
- address `String`

## Update User

`POST /user/update`

### Parameter

- name `String`
- description `String`
- address `String`

## Delete User

`DELETE /user/:user_id`

## Follow  User

Follow to another user. 
 
`POST /user/follow/:another_user`

## Nearby Friends 

Find friends within 10 km.

`GET /user/nearby/friends`


### Response

- userId 
