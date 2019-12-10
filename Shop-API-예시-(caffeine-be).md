# Shop API (매장 API)

## shop-create API (매장 생성)

Request
CURL:

$ curl 'http://localhost:8080/v1/shop' -i -X POST \
    -H 'Content-Type: application/json' \
    -d '{
  "name" : "new store"
}'
Request HTTP Example:

POST /v1/shop HTTP/1.1
Content-Type: application/json
Host: localhost:8080
Content-Length: 28

{
  "name" : "new store"
}
Request Body Example:

{
  "name" : "new store"
}
Response
Response HTTP Example:

HTTP/1.1 201 Created
Location: /v1/shop/100
Response Body Example:

## retrieve-shop API (매장 조회 API - 1개)
Request
CURL:

$ curl 'http://localhost:8080/v1/shop/100' -i -X GET
Request HTTP Example:

GET /v1/shop/100 HTTP/1.1
Host: localhost:8080
Request Path Variable Example:

Table 1. /v1/shop/{id}
Parameter	Description
id

가게 아이디

Request Body Example:

Response
Response HTTP Example:

HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 315

{
  "id" : 100,
  "name" : "어디야 커피 잠실점",
  "image" : "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_%EC%84%9D%EC%B4%8C%ED%98%B8%EC%88%98.jpg?raw=true",
  "address" : "서울특별시 송파구 석촌호수로 262 (송파동)",
  "phoneNumber" : "02-758-8693"
}
Response Body Example:

{
  "id" : 100,
  "name" : "어디야 커피 잠실점",
  "image" : "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_%EC%84%9D%EC%B4%8C%ED%98%B8%EC%88%98.jpg?raw=true",
  "address" : "서울특별시 송파구 석촌호수로 262 (송파동)",
  "phoneNumber" : "02-758-8693"
}

## shop-menu-list API (가게의 Menu 조회)
Request
CURL:

$ curl 'http://localhost:8080/v1/shop/100/menus' -i -X GET
Request HTTP Example:

GET /v1/shop/100/menus HTTP/1.1
Host: localhost:8080
Request Path Variable Example:

Table 2. /v1/shop/{id}/menus
Parameter	Description
id

가게 아이디

Request Body Example:

Response
Response HTTP Example:

HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 3

[ ]
Response Body Example:

[ ]
## shop-list API (모든 가게목록 조회)
Request
CURL:

$ curl 'http://localhost:8080/v1/shop' -i -X GET
Request HTTP Example:

GET /v1/shop HTTP/1.1
Host: localhost:8080
Request Path Variable Example:

Table 3. /v1/shop
Parameter	Description
Request Body Example:

Response
Response HTTP Example:

HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 668

{
  "shopResponses" : [ {
    "id" : 100,
    "name" : "어디야 커피 잠실점",
    "image" : "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_%EC%84%9D%EC%B4%8C%ED%98%B8%EC%88%98.jpg?raw=true",
    "address" : "서울특별시 송파구 석촌호수로 262 (송파동)",
    "phoneNumber" : "02-758-8693"
  }, {
    "id" : 101,
    "name" : "석촌 호수",
    "image" : "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_%EC%86%A1%ED%8C%8C%EA%B5%AC%EC%B2%AD.jpeg?raw=true",
    "address" : "서울특별시 송파구 오금로 142 (송파동)",
    "phoneNumber" : "02-421-3622"
  } ]
}
Response Body Example:

{
  "shopResponses" : [ {
    "id" : 100,
    "name" : "어디야 커피 잠실점",
    "image" : "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_%EC%84%9D%EC%B4%8C%ED%98%B8%EC%88%98.jpg?raw=true",
    "address" : "서울특별시 송파구 석촌호수로 262 (송파동)",
    "phoneNumber" : "02-758-8693"
  }, {
    "id" : 101,
    "name" : "석촌 호수",
    "image" : "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_%EC%86%A1%ED%8C%8C%EA%B5%AC%EC%B2%AD.jpeg?raw=true",
    "address" : "서울특별시 송파구 오금로 142 (송파동)",
    "phoneNumber" : "02-421-3622"
  } ]
}