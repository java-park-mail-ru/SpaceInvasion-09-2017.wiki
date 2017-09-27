# Methods:

## GET /v1/user

Отдаёт текущего user'а или 401, когда пользователь не залогинен

**OK** curl -s 'localhost:8080/v1/user' -> 401 (Unauthorized) {"result":"Unauthorized","description":"Sign in or sign up"}

## GET /v1/user/{username}

Возвращает user'а по username. В случае отсутствия user'а с запрошенным username отдаёт 404

**OK** curl -s 'localhost:8080/v1/user/n02' -> 404 (Not Found)

**OK** curl -s 'localhost:8080/v1/user/n02' -> 200 (OK) {"email":"N02@ya.ru","username":"n02"}

## POST /v1/user/signup

Регистрация пользователя. При удачной регистрации возвращается зарегистрированный user, при неудачной 400 и JSON  с ключами 'result', 'description'

**OK** curl -s -XPOST -H'Content-Type: application/json' -d'{"email":"N02@ya.ru","username":"n02","password":"soHardPassword"}' 'localhost:8080/v1/user/signup'` -> 200 (OK) {"email":"N02@ya.ru","username":"n02"}

**OK** curl -s -XPOST -H'Content-Type: application/json' -d'{"email":"N02@ya.ru","username":"n02","password":"soHardPassword"}' 'localhost:8080/v1/user/signup' -> 400 (Bad Request) `{"result":"Username already used","description":"Come up with a different username"}`

**OK** `curl -s -XPOST -H'Content-Type: application/json' -d'{"username":"n02","password":"soHardPassword"}' 'localhost:8080/v1/user/signup'` -> 400 (Bad Request) `{"result":"Bad request","description":"Incorrect username, email or password"}`

## POST `/v1/user/signin`

**OK** `curl -s -XPOST -H'Content-Type: application/json' -d'{"username":"n02","password":"soHardPassword"}' 'localhost:8080/v1/user/signin'` -> 400 (Bad Request) `{"result":"Bad request","description":"Incorrect username, email or password"}`

**OK** `curl -s -XPOST -H'Content-Type: application/json' -d'{"email":"N02@ya.ru","username":"n02","password":"soHardPassword"}' 'localhost:8080/v1/user/signin'` -> 200 (OK) `{"email":"N02@ya.ru","username":"n02"}`

**OK** `curl -s -XPOST -H'Content-Type: application/json' -d'{"email":"N02@ya.ru","username":"n02","password":"soHardPassword"}' -H'Cookie: JSESSIONID=<cookie_id>' 'localhost:8080/v1/user/signin'` -> 400 (Bad Request) `{"email":"N02@ya.ru","username":"n02"}`

## POST `/v1/user/logout`


**OK** `curl -s -XPOST -H'Content-Type: application/json' 'localhost:8080/v1/user/logout'` -> 401 (Unauthorized) `{"result":"Is not sign in yet","description":"You can not logout if you are not singed in"}`


## PATCH `/v1/user`

**OK** curl -s -XPATCH -H'Content-Type: application/json' -d'{"email":"N02@ya.ru","username":"n02","password":"soHardPassword"}' 'localhost:8080/v1/user'` -> 401 (Unauthorized) {"result":"Unauthorized","description":"Sign in or sign up"}

**OK** curl -s -XPATCH -H'Content-Type: application/json' -H'Cookie: JSESSIONID=<cookie_id>' -d'{"username":"n02","password":"soHardPassword", "email": "pupkin@ya.ru"}' 'localhost:8080/v1/user'` -> 401 (Unauthorized) {"result":"Unauthorized","description":"Sign in or sign up"}

**OK** curl -s -XPATCH -H'Content-Type: application/json' -d'{"username":"n02","password":"soHardPassword"}' 'localhost:8080/v1/user'` -> 400 (Bad Request) `{"result":"Bad request","description":"Incorrect username, email or password"}


**OK** curl -s -XPATCH -H'Content-Type: application/json' -H'Cookie: JSESSIONID=<cookie_id>' -d'{"username":"n02","password":"soHardPassword", "email":"pupkin@ya.ru"}' 'localhost:8080/v1/user'` -> 200 (OK) {"username":"n02", "email":"pupkin@ya.ru"}

## DELETE `/v1/user`

**OK** `curl -s -XDELETE -H'Content-Type: application/json' -d'{"email":"N02@ya.ru","username":"n02","password":"soHardPassword"}' 'localhost:8080/v1/user'` -> 401 (Unauthorized) `{"result":"Unauthorized","description":"Sign in or sign up"}`

**OK** `curl -s -XDELETE -H'Content-Type: application/json' -d'{"username":"n02","password":"soHardPassword"}' 'localhost:8080/v1/user'` -> 400 (Bad Request) `{"result":"Bad request","description":"Incorrect username, email or password"}`

**OK** `curl -s -XDELETE -H'Content-Type: application/json' -H'Cookie: JSESSIONID=<cookie_id>' -d'{"username":"n02","password":"soHardPassword", "email":"pupkin@mail.ru"}' 'localhost:8080/v1/user'` -> 400 (Bad Request) `{"result":"Bad request","description":"Your confirmed user data is not match with origin data"}`

**OK** `curl -s -XDELETE -H'Content-Type: application/json' -H'Cookie: JSESSIONID=<cookie_id>' -d'{"username":"n02","password":"soHardPassword", "email":"pupkin@ya.ru"}' 'localhost:8080/v1/user'` -> 200 (OK)






















* [x] **OK** `curl -s -H'Cookie: JSESSIONID=<cookie_id>' 'localhost:8080/v1/user'` -> 200 (OK) `{"email":"pupkin@ya.ru","username":"n02"}`

* [x] **OK** `curl -s 'localhost:8080/v1/user'` -> 401 (Unauthorized) `{"result":"Unauthorized","description":"Sign in or sign up"}`

* [x] **OK** `curl -s 'localhost:8080/v1/user/n02'` -> 404 (Not Found)

* [x] **OK** `curl -s -H'Cookie: JSESSIONID=<cookie_id>' 'localhost:8080/v1/user'` -> 401 (Unauthorized) `{"result":"Unauthorized","description":"Sign in or sign up"}`

* [x] **OK** `curl -s -H'Cookie: JSESSIONID=<cookie_id>' 'localhost:8080/v1/user/n02'` -> 404 (Not Found)

## Pull request
https://github.com/java-park-mail-ru/SpaceInvasion-09-2017/pull/2