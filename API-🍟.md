## 반찬 12팀 API 

서버 주소: http://54.180.50.220:8080

후에 80포트로 변경될 예정입니다. 

## 카테고리로 반찬 리스트 가져오기

카테고리 이름으로 반찬의 리스트를 가져옵니다.

### path 

`/banchans`

### Method 
- `GET`

### parameter 

**query string 파라미터** 

| parameter|description    | 
|----------|:-------------:|
| category |  카테고리 name  |


### 카테고리 리스트 

- best
- main 
- side
- soup

### 응답 예시 

`{서버주소}/banchans?category=main`

#### main|side|soup 카테고리 

```
// 20200423003148
// http://localhost:8080/banchans?category=main

{
  "data": {
    "category_id": 7,
    "name": "main",
    "banchans": [
      {
        "id": 4,
        "image": "https://cdn.bmf.kr/_data/product/HDF4C/954b78f9111bbef54ede9fdcdf1298d8.jpg",
        "alt": "[딩고] 시그니처 3종 SET",
        "delivery_type": [
          "새벽배송",
          "전국택배"
        ],
        "title": "[딩고] 시그니처 3종 SET",
        "description": "오늘 저녁은 이상하게 안주빨을 세워보고 싶다!",
        "n_price": "24,000원",
        "s_price": null,
         "badge": [
          {
            "badge_name": "이벤트특가",
            "badge_color": "#A176BA"
          }
        ]
      },
      {
        "id": 5,
        "image": "https://cdn.bmf.kr/_data/product/HF56E/2d3f99a9a35601f4e98837bc4d39b2c8.jpg",
        "alt": "[윤식당] 불고기 with Rice (재료)",
        "delivery_type": [
          "새벽배송",
          "전국택배"
        ],
        "title": "[윤식당] 불고기 with Rice (재료)",
        "description": "윤식당 불고기메뉴의 가장 기본인 불고기라이스! (마더소스 포함)\",)",
        "n_price": "6,500원",
        "s_price": "5,200원",
        "badge": null
      },
      {
        "id": 6,
        "image": "https://cdn.bmf.kr/_data/product/HF56E/2d3f99a9a35601f4e98837bc4d39b2c8.jpg",
        "alt": "든든 반찬 2",
        "delivery_type": [
          "새벽배송",
          "전국택배"
        ],
        "title": "든든한 반찬 2",
        "description": "든든해",
        "n_price": "6,500원",
        "s_price": "5,200원",
        "badge": null
      }
    ]
  }
}
```

#### best 카테고리 

`{서버주소}/banchans?category=best`

```
{
  "data": [
    {
      "category_id": 2,
      "name": "할인특가 세트상품",
      "banchans": [
        {
          "id": 1,
          "image": "https://cdn.bmf.kr/_data/product/H9881/f2a7b4df359c850b1a9eb57e17ddf6fc.jpg",
          "alt": "[소중한식사] 경상도 한상차림",
          "delivery_type": [
            "새벽배송",
            "전국택배"
          ],
          "title": "[소중한식사] 경상도 한상차림",
          "description": "경상도 명물 요리 세 가지를 한 상에!",
          "n_price": "39,000",
          "s_price": "31,200원",
          "badge": [
            {
              "badge_name": "이벤트특가",
              "badge_color": "#A176BA"
            }
          ]
        },
        {
          "id": 2,
          "image": "https://cdn.bmf.kr/_data/product/HDF4C/954b78f9111bbef54ede9fdcdf1298d8.jpg",
          "alt": "[딩고] 시그니처 3종 SET",
          "delivery_type": [
            "새벽배송",
            "전국택배"
          ],
          "title": "[딩고] 시그니처 3종 SET",
          "description": "오늘 저녁은 이상하게 안주빨을 세워보고 싶다!",
          "n_price": "32,800",
          "s_price": "24,000원",
          "badge": [
            {
              "badge_name": "이벤트특가",
              "badge_color": "#A176BA"
            }
          ]
        },
        {
          "id": 3,
          "image": "https://cdn.bmf.kr/_data/product/H7F20/dc164f934d614469d097ccd0cd57cb5e.jpg",
          "alt": "[집밥의완성]초여름보양세트",
          "delivery_type": [
            "새벽배송",
            "전국택배"
          ],
          "title": "[집밥의완성]초여름보양세트",
          "description": "무더위에 대비하는 6월 한상차림 초여름 보양세트",
          "n_price": "26,000",
          "s_price": "18,200원",
          "badge": [
            {
              "badge_name": "이벤트특가",
              "badge_color": "#A176BA"
            }
          ]
        }
      ]
    }
  ]
}
```

### 필드

카테고리로 접근 시 반환하는 반찬 데이터


| 필드명|  		타입       | 필수 값    |
|----------|:-------------:|:--------:|
| id  		|   Long   |		true	|
| image 	| String   |		true	|
| alt  		| String    |	true		|
| delivery_type |  String[]  |		true	|
| title 	|  String |		true 	|
| description |  String  |		true	|
| n_price 	|  String  |	false 		|
| s_price 	|  String  |	true 		|
| badge 	|  String[]   |		false	|


-----------------
## 반찬 상세 

### path 

`{서버주소}/banchans/{banchanId}`

### Method 
- `GET`

### parameter 

**path 파라미터**

| parameter|description    | 
|----------|:-------------:|
| id |  반찬 id  |

### 응답 예시 

`/banchans/30`

```
// 20200427191634
// http://54.180.50.220:8080/banchans/30

{
  "data": {
    "title": "[국물닷컴] 치즈부대찌개 600g",
    "top_image": "http://public.codesquad.kr/jk/storeapp/data/detail/HAA47/4e96f386d5a5c4459bc0ac6ffd0c1fce.jpg",
    "thumb_images": [
      "http://public.codesquad.kr/jk/storeapp/data/detail/HAA47/4e96f386d5a5c4459bc0ac6ffd0c1fce.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HAA47/00327d0df92e29bad02e7387349bed53.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HAA47/781fea32c56eb102429902a2f62cbaf3.jpg"
    ],
    "description": "안주용 부대찌개와는 달라 밥말아먹기 딱 좋은",
    "point": "43원",
    "delivery_info": "서울 경기 새벽배송 / 전국택배 (제주 및 도서산간 불가) [월 · 화 · 수 · 목 · 금 · 토] 수령 가능한 상품입니다.",
    "delivery_fee": "2,500원 (40,000원 이상 구매 시 무료)",
    "n_price": "5,500",
    "s_price": "4,300원",
    "detail_section": [
      "http://public.codesquad.kr/jk/storeapp/data/detail/HAA47/829c8a3fb87d98ef42ae449215d4c8b7.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HAA47/25900d6f62866f25c024105e10907f43.png",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HAA47/e52f3fbd48fbe9ff2ac99759cacd0042.png",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HAA47/edd7a54096d6df1b8bc8b318cea0191c.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HAA47/fb8e6e21faa8284021c1b1c7a1ae1281.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HAA47/36a0566d2fb69a4bcea946727181836d.jpg"
    ]
  }
}
```

### 필드 

| 필드명|  		타입       | 필수 값    |
|----------|:-------------:|:--------:|
| top_image 	| String   | true 			|
| thumb_images  		| String[]    |	true		|
| point |  String  |		true	|
| delivery_info 	|  String |		true 	|
| description |  String  |		true	|
| n_price 	|  String  |	false 		|
| s_price 	|  String  |	true 		|
| delivery_fee 	|  String   |		false	|
| detail_section 	|  String[]   |		true	|