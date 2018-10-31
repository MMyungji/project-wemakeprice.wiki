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
    "count" : 2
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
