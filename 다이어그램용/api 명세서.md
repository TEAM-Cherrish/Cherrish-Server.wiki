## API 응답 규격 가이드

### 공통 응답 구조

모든 API는 다음과 같은 통일된 응답 형식을 사용합니다.

```json
{
  "code": "S200",
  "message": "성공",
  "data": { ... }
}
```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| code | String | 응답 코드 (Success: S###, Error: E###) |
| message | String | 응답 메시지 |
| data | Object/Array/null | 응답 데이터 (실패 시 null 가능) |

### HTTP 상태 코드

| 상태 코드 | 사용 시점 |
| --- | --- |
| 200 OK | 조회/수정 성공 (GET, PATCH, PUT, DELETE) |
| 201 Created | 생성 성공 (POST) |
| 400 Bad Request | 잘못된 요청 (유효성 검증 실패) |
| 401 Unauthorized | 인증 필요 |
| 404 Not Found | 리소스를 찾을 수 없음 |
| 500 Internal Server Error | 서버 내부 오류 |

### Success Code 규칙

| 코드 형식 | 설명 | 예시 |
| --- | --- | --- |
| S### | 공통 성공 코드 | S200: 성공 |

### Error Code 규칙

| 코드 형식 | 설명 | 예시 |
| --- | --- | --- |
| E001 | 입력값 오류 | 입력값이 올바르지 않습니다 |
| E002 | 데이터 형식 오류 | 데이터 형식이 올바르지 않습니다 |
| E401 | 인증 오류 | 인증이 필요합니다 |
| E404 | 리소스 없음 | 요청한 리소스를 찾을 수 없습니다 |
| E999 | 서버 오류 | 서버 내부 오류가 발생했습니다 |

---

## 1. 온보딩 API

---

### 1.2 POST /api/onboarding/profiles

온보딩 프로필 저장

**Request**

```json
{
  "name": "홍길동",
  "age": 25
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| name | String | Y | 사용자 이름 |
| age | Integer | Y | 한국 나이 |

**Response 201 - 성공**

```json
{
  "code": "S200",
  "message": "성공",
  "data": {
    "name": "유저 이름",
    "date": "2025-01-15",
    "weeklyStreak": {
      "title": "피부 컨디션",
      "challengeRate": 40.3,
      "cherryLevel": 2
    },
    "todayStatus": {
      "status": "회복 중",
      "daysSinceLastTreatment": 3,
      "careMessage": "레이저 토닝 후 진정 케어가 필요해요"
    },
    "todayCare": {
      "routines": [
        {
          "id": 1,
          "scheduledAt": "2025-01-02T16:00:00",
          "title": "써마지",
          "dayBefore": 1
        },
        {
          "id": 2,
          "scheduledAt": "2025-01-03T16:00:00",
          "title": "울쎄라",
          "dayBefore": 9
        }
      ]
    }
  }
}
```

**Response 400 - 실패**

```json
{
  "code": "E001",
  "message": "필수 항목을 선택해주세요",
  "data": {
    "missingFields": ["name"]
  }
}
```

---

## 2. 대시보드 API

### 2.1 GET /api/dashboard

대시보드 데이터 조회

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| userId | Long | Y | 사용자 ID |

**Request Example**

```
GET /api/dashboard?userId=1
```

**Response 200**

```json
{
  "code": "S200",
  "message": "성공",
  "data": {
    "name": "유저 이름",
    "date": "2025-01-15",
    "weeklyStreak": {
      "title": "피부 컨디션",
      "challengeRate": 40.3,
      "cherryLevel": 2
    },
    "todayStatus": {
      "status": "회복 중",
      "daysSinceLastTreatment": 3,
      "careMessage": "레이저 토닝 후 진정 케어가 필요해요"
    },
    "todayCare": {
      "routines": [
        {
          "id": 1,
          "scheduledAt": "2025-01-02T16:00:00",
          "title": "써마지",
          "dayBefore": 1
        },
        {
          "id": 2,
          "scheduledAt": "2025-01-03T16:00:00",
          "title": "울쎄라",
          "dayBefore": 9
        }
      ]
    }
  }
}
```

---

## 3. 일정 관리 API

### 3.1 GET /api/calendar

캘린더 조회

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| year | Integer | Y | 조회 연도 (예: 2025) |
| month | Integer | Y | 조회 월 (1-12) |

**Request Example**

```
GET /api/calendar?year=2025&month=1
```

**Response 200 - 성공**

```json
{
  "code": "S200",
  "message": "성공",
  "data": {
    "year": 2025,
    "month": 1,
    "dates": [
      {
        "date": "2025-01-15",
        "eventCount": 3,
        "events": [
          {
            "type": "PROCEDURE",
            "id": 123,
            "procedureId": 5,
            "name": "레이저 토닝",
            "scheduledAt": "2025-01-15T14:00:00",
            "downtimeDays": 7,
            "sensitiveDays": ["2025-01-15", "2025-01-16"],
            "cautionDays": ["2025-01-15", "2025-01-16"],
            "recoveryDays": ["2025-01-15", "2025-01-16"]
          },
          {
            "type": "EVENT",
            "id": 1,
            "title": "웨딩 촬영",
            "scheduledAt": "2025-03-01T00:00:00",
            "remainingDays": 45
          }
        ]
      },
    ]
  }
}
```

---

### ~~3.2 POST /api/calendar/events (우선순위는 낮다)~~

중요 일정 추가

**Request**

```json
{
  "title": "웨딩 촬영",
  "scheduledAt": "2025-01-20T15:00:00"
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| title | String | Y | 일정 제목 |
| scheduledAt | DateTime | Y | 일정 날짜 및 시간 (ISO 8601) |

**Response 201 - 성공**

```json
{
  "code": "S200",
  "message": "일정이 추가되었습니다",
  "data": {
    "id": 10,
    "title": "웨딩 촬영",
    "scheduledAt": "2025-01-20T15:00:00"
  }
}
```

---

### 3.3 GET /api/worries

피부 고민 목록 조회

**Request**

없음

**Response 200 - 성공**

```json
{
  "code": "S200",
  "message": "성공",
  "data": {
    "worries": [
      {
        "id": 1,
        "content": "여드름/트러블"
      },
      {
        "id": 2,
        "content": "색소/잡티"
      }
    ]
  }
}
```

---

### 3.4 GET /api/procedures

시술 목록 검색

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| keyword | String | N | 검색 키워드 (시술명, 카테고리에서 검색) |
| category | String | N | 카테고리 필터 (레이저, 보톡스/필러, 리프팅, 필링, 스킨케어) |

**Request Example**

```
GET /api/procedures?keyword=레이저
GET /api/procedures?category=레이저
```

**Response 200 - 성공**

```json
{
  "code": "S200",
  "message": "성공",
  "data": {
    "procedures": [
      {
        "id": 1,
        "name": "보톡스",
        "category": "보톡스/필러",
        "minDowntimeDays": 1,
        "maxDowntimeDays": 5
      },
      {
        "id": 2,
        "name": "레이저 토닝",
        "category": "레이저",
        "minDowntimeDays": 3,
        "maxDowntimeDays": 7
      }
    ]
  }
}

```

### 3.5 POST /api/procedures

시술 일정 추가

**Request**

```json
{
  "scheduledAt": "2025-01-01T16:00:00"
  "procedures": [
    {
      "procedureId": 1,
      "downtimeDays": 6
    },
    {
      "procedureId": 2,
      "downtimeDays": 6
    }
  ]
}

```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| procedures | Array | Y | 시술 목록 |
| procedures[].procedureId | Long | Y | 시술 ID |
| procedures[].downtimeDays | Integer | Y | 개인 다운타임 (일) |
| procedures[].scheduledAt | DateTime | Y | 예약 날짜 및 시간 (ISO 8601) |

**Response 201 - 성공**

```json
{
  "code": "S200",
  "message": "시술 일정이 추가되었습니다",
  "data": {
    "procedures": [
      {
        "id": 123,
        "procedureId": 1,
        "name": "보톡스",
        "scheduledAt": "2025-01-01T16:00:00",
        "downtimeDays": 6
      },
      {
        "id": 124,
        "procedureId": 2,
        "name": "레이저 토닝",
        "scheduledAt": "2025-01-01T16:00:00",
        "downtimeDays": 6
      }
    ]
  }
}

```

---

## 4. 챌린지 관리 API

### 4.1 GET /api/onboarding/beauty-directions

관리 방향, 루틴 카테고리 목록 조회

**Request**

없음

**Response 200 - 성공**

```json
{
  "code": "S200",
  "message": "성공",
  "data": {
    "beautyDirections": [
      {
        "id": 1,
        "content": "전체적으로 밝아보이게"
      },
      {
        "id": 2,
        "content": "톤 개선"
      }
    ],
    "homecareRoutines": [
      {
        "id": 1,
        "content": "피부 컨디션"
      },
      {
        "id": 2,
        "content": "회복, 다운타임 케어"
      }
    ],
  }
}
```

### 4.2 POST /api/challenges

챌린지 생성

**Request**

```json
{
  "beautyDirection": "전체적으로 밝아보이게",
  "routineNames": [
    "진정 토너 + 세럼",
    "선크림 바르기",
    "충분한 수분 섭취"
  ]
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| routineNames | Array<String> | Y | 챌린지 루틴 이름 목록 |

**Response 201 - 성공**

```json
{
  "code": "S200",
  "message": "챌린지가 생성되었습니다",
  "data": {
    "routines": [
      {
        "name": "진정 토너 + 세럼",
        "type": "AI_RECOMMENDED"
      },
      {
        "name": "선크림 바르기",
        "type": "AI_RECOMMENDED"
      },
      {
        "name": "충분한 수분 섭취",
        "type": "AI_RECOMMENDED"
      }
    ]
  }
}
```

---

### POST /api/challenge

챌린지 생성 (AI 추천 + 커스텀)

**Request**

```json
{
  "routines": [
    {
      "name": "나만의 스킨케어"
    },
    {
      "name": "저녁 마사지"
    }
  ]
}
```

**Response - 성공**

```json
{
  "code": "S200",
  "message": "챌린지가 생성되었습니다",
  "data": {
    "challengeId": 1,
    "title": "피부 컨디션 챌린지",
    "routineCount": 5,
    "routines": [
      {
        "id": 1,
        "name": "진정 토너 + 세럼"
      },
      {
        "id": 2,
        "name": "선크림 바르기"
      },
      {
        "id": 3,
        "name": "충분한 수분 섭취"
      },
      {
        "id": 4,
        "name": "나만의 스킨케어"
      },
      {
        "id": 5,
        "name": "저녁 마사지"
      }
    ]
  }
}

```

### 4.3 GET /api/challenges

챌린지 view 조회

**Request**

없음

**Response 200 - 성공**

```json
{
  "code": "S200",
  "message": "성공",
  "data": {
    "id": 1,
    "cheeringMessage": "4일차 루틴입니다. 오늘도 피부를 위해 힘내봐요!",
    "challengeRate": 30,
    "currentDay": 4,
    "cherryLevel": 2,
    "successRate": 50,
    "routines": [
      {
        "id": 123,
        "name": "진정 토너",
        "isCompleted": false
      },
      {
        "id": 124,
        "name": "진정 팩",
        "isCompleted": true
      },
      {
        "id": 125,
        "name": "선크림 바르기",
        "isCompleted": true
      }
    ]
  }
}
```

---

### 4.4 PATCH /api/challenges/routines/{routineId}

챌린지 루틴 완료 체크

**Path Parameter**

- `routineId`: 루틴 ID (Long)

**Request**

```json
{
  "isCompleted": true
}
```

**Response 200 - 성공**

```json
{
  "code": "S200",
  "message": "루틴 상태가 업데이트되었습니다",
  "data": {
    "id": 123,
    "name": "진정 토너",
    "isCompleted": true
  }
}
```

---

## 공통 Error Response

### 400 Bad Request

```json
{
  "code": "E001",
  "message": "입력값이 올바르지 않습니다",
  "data": {
    "errors": [
      {
        "field": "age",
        "message": "나이는 필수 입력 항목입니다"
      }
    ]
  }
}
```

### 401 Unauthorized

```json
{
  "code": "E401",
  "message": "인증이 필요합니다",
  "data": null
}
```

### 404 Not Found

```json
{
  "code": "E404",
  "message": "요청한 리소스를 찾을 수 없습니다",
  "data": null
}
```

### 500 Internal Server Error

```json
{
  "code": "E999",
  "message": "서버 내부 오류가 발생했습니다",
  "data": null
}
```