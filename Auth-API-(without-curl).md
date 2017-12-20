### POST /v1/user/signin
#### User login successfuly complete
* 200 {
    "username" : "name"
    "email" : "email@email.em"
    "score" : 20 
    "id" : 9
} 
#### Incorrect login/password
* 200 {status: "forbidden"}

#### Already authorized
* 200 {status: "bad request"}

### POST /v1/user/signup

#### User signing up successfuly complete
* 200 {
    "username" : "name"
    "email" : "email@email.em"
    "score" : 20 
    "id" : 9
} 
#### Login/password has already used
* 200 {status: "conflict"}

#### Already authorized or not valid login/password
* 200 {status: "bad request"}
    

### POST /v1/user/logout
 
#### Logout successfully complete
* 200 {status: "ok"}

#### Not authorized
* 200 {status: "bad request"}

### GET /v1/user/

#### Return current user successfully complete
* 200 {
    "username" : "name"
    "email" : "email@email.em"
    "score" : 20 
    "id" : 9
}

#### Not authorized
* 200 {status: "bad request"}

### GET /v1/user/{username_id}

#### Return user successfully complete
* 200 {
    "username" : "name"
    "email" : "email@email.em"
    "score" : 20 
    "id" : 9
}

#### No such user
* 200 {status: "not found"}
