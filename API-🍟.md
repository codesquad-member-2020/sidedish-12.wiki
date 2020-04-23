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

**best도 하위 카테고리가 있는 카테고리입니다**

### 응답 예시 

`{서버주소}/banchans?category=main`

#### 하위 카테고리가 없는 카테고리(main/side/soup)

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
          "이벤트특가"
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

#### 하위 카테고리가 있는 카테고리(best)

`{서버주소}/banchans?category=best`

```
// 20200423002957
// http://localhost:8080/banchans?category=best

{
  "data": [
    {
      "category_id": 2,
      "name": "할인특가세트상품",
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
          "n_price": "39,000원",
          "s_price": "31,200원",
          "badge": [
            "이벤트특가"
          ]
        },
        {
          "id": 2,
          "image": "https://cdn.bmf.kr/_data/product/H9881/f2a7b4df359c850b1a9eb57e17ddf6fc.jpg",
          "alt": "베스트 반찬 2",
          "delivery_type": [
            "전국택배"
          ],
          "title": "[소중한식사] 전라도 한상차림",
          "description": "전라도 명물 요리 세 가지를 한 상에!",
          "n_price": "39,000원",
          "s_price": "31,200원",
          "badge": [
            "이벤트특가"
          ]
        },
        {
          "id": 3,
          "image": "https://cdn.bmf.kr/_data/product/H9881/f2a7b4df359c850b1a9eb57e17ddf6fc.jpg",
          "alt": "베스트 반찬 3",
          "delivery_type": [
            "전국택배"
          ],
          "title": "[소중한식사] 3종세트",
          "description": "인기반찬 3종세트",
          "n_price": "39,000원",
          "s_price": "31,200원",
          "badge": [
            "이벤트특가"
          ]
        }
      ]
    },
    {
      "category_id": 3,
      "name": "풍성한고기반찬",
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
          "n_price": "39,000원",
          "s_price": "31,200원",
          "badge": [
            "이벤트특가"
          ]
        },
        {
          "id": 2,
          "image": "https://cdn.bmf.kr/_data/product/H9881/f2a7b4df359c850b1a9eb57e17ddf6fc.jpg",
          "alt": "베스트 반찬 2",
          "delivery_type": [
            "전국택배"
          ],
          "title": "[소중한식사] 전라도 한상차림",
          "description": "전라도 명물 요리 세 가지를 한 상에!",
          "n_price": "39,000원",
          "s_price": "31,200원",
          "badge": [
            "이벤트특가"
          ]
        },
        {
          "id": 3,
          "image": "https://cdn.bmf.kr/_data/product/H9881/f2a7b4df359c850b1a9eb57e17ddf6fc.jpg",
          "alt": "베스트 반찬 3",
          "delivery_type": [
            "전국택배"
          ],
          "title": "[소중한식사] 3종세트",
          "description": "인기반찬 3종세트",
          "n_price": "39,000원",
          "s_price": "31,200원",
          "badge": [
            "이벤트특가"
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
## 반찬 상세 데이터 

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
// 20200423003927
// http://localhost:8080/banchans/30

{
  "data": {
    "top_image": "https://cdn.bmf.kr/_data/product/H9881/910a01a81c49cb75414edb759237501f.jpg",
    "thumb_images": [
      "https://cdn.bmf.kr/_data/product/H9881/910a01a81c49cb75414edb759237501f.jpg",
      "https://cdn.bmf.kr/_data/product/H9881/fbf29077698ca16f8050e43476b47f38.jpg",
      "https://cdn.bmf.kr/_data/product/H9881/c96c6949efc3391148e9b280a2c5ed0b.jpg",
      "https://cdn.bmf.kr/_data/product/H9881/71411e15d2d961df496f87f08648b345.jpg",
      "https://cdn.bmf.kr/_data/product/H9881/437196dacf46b52b11d0bccbc4231558.jpg"
    ],
    "description": "인기반찬 3종세트",
    "point": "312원",
    "delivery_info": "서울 경기 새벽배송 / 전국택배 (제주 및 도서산간 불가) [화 · 수 · 목 · 금 · 토] 수령 가능한 상품입니다.",
    "delivery_fee": "2,500원 (40,000원 이상 구매 시 무료)",
    "n_price": "39,000원",
    "s_price": "31,200원",
    "detail_section": [
      "https://cdn.bmf.kr/_data/product/H9881/7fb1ddf1adeadc5410cecd79441f7b65.jpg",
      "https://cdn.bmf.kr/_data/product/H9881/b776c59544b516a184d1363c2c802789.jpg",
      "https://cdn.bmf.kr/_data/product/H9881/cc2b4a61db410096db0e3c497096d63f.jpg",
      "https://cdn.bmf.kr/_data/product/H9881/77970960c8efe0992f9746c37062e1e4.jpg",
      "https://cdn.bmf.kr/_data/product/H9881/aa56cec7d2fe4dde0b124c17a06ffda6.jpg",
      "https://cdn.bmf.kr/_data/product/H9881/c9fbe313767400ce21ea83bb2b9d8e96.jpg",
      "https://cdn.bmf.kr/_data/product/H9881/320939f0d0fbe8e4846e20111f1aa4ce.jpg",
      "https://cdn.bmf.kr/_data/product/H9881/5778ae933121c5d131889ecbf5e2874c.jpg",
      "https://cdn.bmf.kr/_data/product/H9881/785291ed7fe3f2a8c7e06f443dea7553.jpg",
      "https://cdn.bmf.kr/_data/product/H9881/92ef47f6efdd0286f6af7f712c3c838d.jpg",
      "https://cdn.bmf.kr/_data/product/H9881/c0319354245ee2963ccb97d60943e8ff.jpg",
      "https://cdn.bmf.kr/_data/product/H9881/07b1864a06f3b0b26af9a7148ac70cfb.jpg",
      "https://cdn.bmf.kr/_data/product/H9881/ba2aba220a55924a00c668dd13c4cee1.jpg"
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