# 장바구니

## 장바구니 생성

| 메소드 | 경로  | 짧은 설명            |
| ------ | ----- | -------------------- |
| POST   | /cart | 장바구니에 상품 넣기 |

### 요청 헤더

```
없음
```

### 요청 바디

```json
{
    "product_idx" : "프로젝트 인덱스 값(String)",
    "count" : "상품개수(Number)"
}
```

###  > 요청 바디 예시

```json
{
    "product_idx" : "5bd57cb17a6d0c13be825499",
    "count" : "2"
}
```

### 응답 바디

#### 생성 성공

```json
{
    "message": "success"
}
```

#### 해당 상품를 DB에서 가져오기 실패

```json
{
    "message": "get product fail"
}
```

#### 장바구니 생성 실패

```json
{
    "message": "fail"
}
```

## 장바구니 리스트 조회

| 메소드 | 경로  | 짧은 설명                |
| ------ | ----- | ------------------------ |
| GET    | /cart | 장바구니 리스트 가져오기 |

#### 조회 예시

```json
api/cart
```

#### 조회 성공

```json
{
    "message": "success",
    "result": [
        {
            "product_name": "[서울] 레이첼 야마가타 내한공연",
            "product_img": "https://project-wemakeprice.s3.ap-northeast-2.amazonaws.com/1540717741454.png",
            "product_price": 99000,
            "product_count": 2
        },
        {
            "product_name": "에드문 CR 34 커플링 실버커플링",
            "product_img": "https://project-wemakeprice.s3.ap-northeast-2.amazonaws.com/1540717427093.png",
            "product_price": 115000,
            "product_count": 3
        },
        {
            "product_name": "짱구에디션 겨울 남녀수면파자마커플잠옷SET",
            "product_img": "https://project-wemakeprice.s3.ap-northeast-2.amazonaws.com/1540717456538.png",
            "product_price": 23800,
            "product_count": 3
        }
    ]
}{
    "message": "success",
    "result": [
        {
            "name": "[커플&주문제작] 세상에 단 하나뿐인 레터링 커플티",
            "price": 25900,
            "img_url": [
                "https://project-wemakeprice.s3.ap-northeast-2.amazonaws.com/1540716890007.png"
            ],
            "detail_url": [
                "https://project-wemakeprice.s3.ap-northeast-2.amazonaws.com/1540716890393.png"
            ]
        }
    ]
}
```

#### 조회 실패

```json
{
    "message": "get cart fail"
}
```

------

## 장바구니에서 상품 삭제

| 메소드 | 경로             | 짧은 설명                  |
| ------ | ---------------- | -------------------------- |
| DELETE | /cart/{cart_idx} | 장바구니에서 해당 상품삭제 |

### 요청 헤더

```
없음
```

### 요청 바디

```json
없음
```

### 응답 바디

#### 삭제 성공

```json
{
    "message" : "delete success"
}
```

#### 삭제 실패(장바구니_idx값이 존재하지 않을 때)

```json
{
    "error" : "Bad Request"
}
```

