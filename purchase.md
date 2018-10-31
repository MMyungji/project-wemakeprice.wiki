# 최근 구매 목록

## 최근 구매 목록 리스트 조회

| 메소드 | 경로      | 짧은 설명                      |
| ------ | --------- | ------------------------------ |
| GET    | /purchase | 최근 구매 목록 5개 리스트 조회 |

### 요청 헤더

```
없음
```

#### 조회 성공

```json
{
    "message": "success",
    "result": [
        {
            "product_idx": "5bd57cc77a6d0c13be82549a",
            "img_url": [
                "https://project-wemakeprice.s3.ap-northeast-2.amazonaws.com/1540717761129.png"
            ]
        },
        {
            "product_idx": "5bd57b737a6d0c13be825495",
            "img_url": [
                "https://project-wemakeprice.s3.ap-northeast-2.amazonaws.com/1540717427093.png"
            ]
        }
    ]
}
```

#### 조회 실패

```json
{
    "message": "database failure"
}
```

