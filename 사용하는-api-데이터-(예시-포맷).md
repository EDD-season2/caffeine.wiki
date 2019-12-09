## 매장 관련

### 모든 매장 조회

```json
response.body = '[
  {
    "id": 1,
    "name": "석촌호수",
    "img": "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_%EC%84%9D%EC%B4%8C%ED%98%B8%EC%88%98.jpg?raw=true",
    "address": "서울특별시 송파구 석촌호수로 262 (송파동)",
    "phone": "02-758-8693"
  },
  {
    "id": 2,
    "name": "송파나루역DT",
    "img": "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_%EC%86%A1%ED%8C%8C%EA%B5%AC%EC%B2%AD.jpeg?raw=true",
    "address": "서울특별시 송파구 오금로 142 (송파동)",
    "phone": "02-421-3622"
  },
  {
    "id": 3,
    "name": "송파구청",
    "img": "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_%EC%86%A1%ED%8C%8C%EB%82%98%EB%A3%A8%EC%97%ADDT.jpg?raw=true",
    "address": "서울특별시 송파구 오금로 87 (방이동)",
    "phone": "02-2145-0300"
  },
  {
    "id": 4,
    "name": "잠실시그마타워",
    "img": "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_%EC%9E%A0%EC%8B%A4%EC%8B%9C%EA%B7%B8%EB%A7%88%ED%83%80%EC%9B%8C.jpg?raw=true",
    "address": "서울특별시 송파구 올림픽로 289 (신천동)",
    "phone": "02-417-3614"
  },
  {
    "id": 5,
    "name": "잠실푸르지오월드",
    "img": "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_%EC%9E%A0%EC%8B%A4%ED%91%B8%EB%A5%B4%EC%A7%80%EC%98%A4%EC%9B%94%EB%93%9C.jpg?raw=true",
    "address": "서울특별시 송파구 올림픽로35가길 9, 잠실푸르지오월드마크 1층 (신천동)",
    "phone": "02-758-8652"
  }
]'
```


## 메뉴 관련

### 특정 매장의 메뉴 조회
```json
response.body = '{
  "shop_id": "1",
  "menu": [
    {
      "id": "1",
      "name": "프리미엄 바나나",
      "nameInEnglish": "Preminum Banana",
      "description": "좋은 물 먹인 프리미엄 바나나",
      "price": "1500",
      "img": "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_banana.jpeg?raw=true",
      "category": "food"
    },
    {
      "id": "2",
      "name": "아메리카노",
      "nameInEnglish": "Americano",
      "description": "맛있는 아메리카노",
      "price": "4100",
      "img": "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_hot_americano.jpg?raw=true",
      "category": "beverage"
    },
    {
      "id": "3",
      "name": "아이스 아메리카노",
      "nameInEnglish": "Ice Americano",
      "description": "더위를 확 잡아줄 아이스 아메리카노",
      "price": "4100",
      "img": "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_ice_americano.jpg?raw=true",
      "category": "beverage"
    },
    {
      "id": "4",
      "name": "카페 라떼",
      "nameInEnglish": "Caffe Latte",
      "description": "달달한 카페 라떼",
      "price": "4600",
      "img": "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_hot_latte.jpg?raw=true",
      "category": "beverage"
    },
    {
      "id": "5",
      "name": "아이스 카페 라떼",
      "nameInEnglish": "Ice Caffe Latte",
      "description": "달달하고 시원한 아이스 카페 라떼",
      "price": "4600",
      "img": "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_ice_latte.jpg?raw=true",
      "category": "beverage"
    },
    {
      "id": "6",
      "name": "카라멜 마키아또",
      "nameInEnglish": "Caramel Macchiato",
      "description": "카라멜처럼 달달한 카라멜 마키아또",
      "price": "5600",
      "img": "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_hot_caramel_macchiato.jpg?raw=true",
      "category": "beverage"
    },
    {
      "id": "7",
      "name": "아이스 카라멜 마키아또",
      "nameInEnglish": "Ice Caramel Macchiato",
      "description": "카라멜처럼 달달하고 시원한 아이스 카라멜 마키아또",
      "price": "5600",
      "img": "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_ice_caramel_macchiato.jpg?raw=true",
      "category": "beverage"
    },
    {
      "id": "8",
      "name": "자몽 허니 블랙 티",
      "nameInEnglish": "Grapefruit Honey Black Tea",
      "description": "자몽에 꿀을 더한 자몽 허니 블랙 티",
      "price": "5300",
      "img": "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_hot_grapefruit_honey_black_tea.jpg?raw=true",
      "category": "beverage"
    },
    {
      "id": "9",
      "name": "아이스 자몽 허니 블랙 티",
      "nameInEnglish": "Ice Grapefruit Honey Black Tea",
      "description": "시원한 자몽 허니 블랙 티",
      "price": "5300",
      "img": "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_ice_grapefruit_honey_black_tea.jpg?raw=true",
      "category": "beverage"
    },
    {
      "id": "10",
      "name": "그린 티 라떼",
      "nameInEnglish": "Green Tea Latte",
      "description": "녹차맛 궁금해 허니 그린티 라떼",
      "price": "5900",
      "img": "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_hot_green_tea_latte.jpg?raw=true",
      "category": "beverage"
    },
    {
      "id": "11",
      "name": "아이스 그린 티 라떼",
      "nameInEnglish": "Ice Green Tea Latte",
      "description": "시원한 그린 티 라떼",
      "price": "5900",
      "img": "https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_ice_green_tea_latte.jpg?raw=true",
      "category": "beverage"
    }
  ]
}'
```