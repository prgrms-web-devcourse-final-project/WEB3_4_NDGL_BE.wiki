# Path

`POST: /api/v1/images/presigned-url`

---

# Request

## Header

| **Header** | **Type** | **Description**           |
| --- | --- |---------------------------|
| Content-Type | String | **application/json**<br> requied |

## Body

| Key | Type | Description |
| --- | --- | --- |
| referenceId | Integer | 이미지 참조 객체 ID (예: 게시글 ID). <br> required |
| imageUsage | String(enum) | 이미지 참조 타입. 예: POST  <br> required |
| imageExtensions | Array(String) | 이미지 확장자 <br> required |

Example

```json
{
  "referenceId": 1,
  "imageUsage": "POST",
  "imageExtensions": [
    "png",
    "jpg"
  ]
}
```

# Response

### Body

| Key | Type | Description |
| --- | --- | --- |
| code | Integer | HTTP 상태 코드 |
| message | String | 메시지 |
| data | PresignedUrlsResponseDto | Presigned URL |

---

### HTTP 200

성공

```json
{
  "code": 200,
  "message": "OK",
  "data": {
    "presignedUrls": [
      "https://bucket.s3.ap-northeast-2.amazonaws.com/POST/1/1242144",
      "https://bucket-team01-bucket.s3.ap-northeast-2.amazonaws.com/POST/1/12521515"
    ]
  }
}
```

### HTTP 400

잘못된 요청

```json
{
	"code": 400,
	"message": "포스트 ID 혹은 확장자가 올바르게 입력되지 않았습니다."
}
```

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