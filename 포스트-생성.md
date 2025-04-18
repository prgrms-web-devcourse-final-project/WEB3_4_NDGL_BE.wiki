# Path
`GET: /api/v1/posts`

# Request

## Header

| Header       | Type   | Description                                  |
|--------------|--------|----------------------------------------------|
| Cookie       | String | **accessToken={accessToken};** <br> required |
| Content-Type | String | **application/json** <br> required           |

## Body

| Key       | Type            | Description               |
|-----------|-----------------|---------------------------|
| title     | String          | 제목 <br> required          |
| content   | String          | 내용 <br> required          |
| hashtags  | Array(Hashtag)  | 해시태그 <br> required        |
| locations | Array(Location) | 장소 목록 <br> required       |
| thumbnail | String          | 썸네일 이미지 URL <br> required |

### Hashtag

| Key  | Type   | Description      |
|------|--------|------------------|
| name | String | 이름 <br> required |

### Location

| Key       | Type    | Description |
|-----------|---------|-------------|
| name      | String  | 이름 <br> required         |
| address   | String  | 주소 <br> required         |
| latitude  | Double  | 위도 <br> required         |
| longitude | Double  | 경도 <br> required         |
| sequence  | Integer | 순서 <br> required         |

## Example

```json
{
  "title": "맛있는 녀석들에 나온 맛집들",
  "content": "TV 예능 맛있는 녀석들에 나온 맛집들을 모아봤습니다.",
  "thumbnail": "localhost:8080/img/image1.jpg",
  "hashtags": [
    {
      "name": "맛있는 녀석들"
    },
    {
      "name": "맛집"
    }
  ],
  "locations": [
    {
      "name": "파주 맷돌우리콩감자탕",
      "address": "경기 파주시 숲속노을로 330",
      "latitude": 37.728698,
      "longitude": 126.707492
    },
    {
      "name": "인천 부암갈비",
      "address": "인천 남동구 용천로 149",
      "latitude": 37.463016,
      "longitude": 126.714326
    }
  ]
}
```

---

# Response

### Body

| Key     | Type    | Description |
|---------|---------|-------------|
| code    | Integer | HTTP 상태 코드  |
| message | String  | 메시지         |

---

### HTTP 200

성공

```json
{
  "code": 200,
  "message": "OK"
}
```

### HTTP 400

잘못된 요청

```json
{
  "code": 400,
  "message": "썸네일 이미지는 필수입니다.\n내용은 1자 이상입니다.\n제목은 1자 이상입니다."
}
```

잘못된 입력값에 대한 정보가 개행문자로 구분되어 표시됨

### HTTP 401

로그인하지 않았을 때

```json
{
  "code": 401,
  "message": "로그인이 필요합니다."
}
```

### HTTP 500

Internal Server Error

```json
{
  "code": 500,
  "message": "Internal Server Error"
}
```
