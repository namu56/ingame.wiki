| 유저          | 인증          | 퀘스트          | 포인트          | 랭킹                |
| ------------- | ------------- | --------------- | --------------- | ------------------- |
| [User](#User) | [Auth](#Auth) | [Quest](#Quest) | [Point](#Point) | [Ranking](#Ranking) |

## User

| Members                             | Descriptions                                    |
| ----------------------------------- | ----------------------------------------------- |
| **POST** `/users/signup`            | [회원가입](#회원가입)                           |
| **DELETE** `/users/me`              | [회원탈퇴](#회원탈퇴)                           |
| **GET** `/users/me`                 | [나의 정보 조회](#나의-정보-조회)               |
| **PATCH** `/users/me`               | [나의 정보 수정](#나의-정보-수정)               |
| **PATCH** `/users/me/profile-photo` | [프로필 사진 수정](#프로필-사진-수정)           |
| **GET** `/users/:id`                | [특정 사용자 정보 조회](#특정-사용자-정보-조회) |

## Auth

| Members                          | Descriptions                      |
| -------------------------------- | --------------------------------- |
| **POST** `/auth/login`           | [로그인](#로그인)                 |
| **DELETE** `/auth/logout`        | [로그아웃](#로그아웃)             |
| **POST** `/auth/token`           | [토큰 재발급](#토큰-재발급)       |
| **GET** `/oauth/google`          | [구글 로그인](#구글-로그인)       |
| **GET** `/oauth/google/callback` | [구글 인증 콜백](#구글-인증-콜백) |

## Quest

| Members                              | Descriptions                                    |
| ------------------------------------ | ----------------------------------------------- |
| **POST** `/quests`                   | [퀘스트 생성](#퀘스트-생성)                     |
| **PATCH** `/quests/:id`              | [퀘스트 완료](#퀘스트-완료)                     |
| **GET** `/quests/main?date=YYYYMMDD` | [메인 퀘스트 전체 조회](#메인-퀘스트-전체-조회) |
| **GET** `/quests/main/:id`           | [메인 퀘스트 개별 조회](#메인-퀘스트-개별-조회) |
| **PATCH** `/quests/main/:id`         | [메인 퀘스트 개별 수정](#메인-퀘스트-개별-수정) |
| **DELETE** `/quests/main/:id`        | [메인 퀘스트 개별 삭제](#메인-퀘스트-개별-삭제) |
| **PATCH** `/quests/side/:id`         | [하위 퀘스트 상태 수정](#하위-퀘스트-상태-수정) |
| **GET** `/quests/sub?date=YYYYMMDD`  | [서브 퀘스트 전체 조회](#서브-퀘스트-전체-조회) |
| **PATCH** `/quests/sub/:id`          | [서브 퀘스트 개별 수정](#서브-퀘스트-개별-수정) |
| **DELETE** `/quests/sub/:id`         | [서브 퀘스트 개별 삭제](#서브-퀘스트-개별-삭제) |

## Point

| Members             | Descriptions                                |
| ------------------- | ------------------------------------------- |
| **PATCH** `/points` | [포인트 추가 및 차감](#포인트-추가-및-차감) |

## Ranking

| Members                            | Descriptions                      |
| ---------------------------------- | --------------------------------- |
| **GET** `/ranking?page=1&limit=10` | [회원 순위 조회](#회원-순위-조회) |

### 회원가입

- **POST** `/users/signup`
- 이메일, 비밀번호, 닉네임을 보내줍니다.

#### Request Parameters

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| email     | string | 이메일      |
| password  | string | 비밀번호    |
| nickname  | string | 닉네임      |

#### Response

- **201** Created

```json
{
  "message": "success"
}
```

### 회원탈퇴

- **DELETE** `/users/me`
- 회원탈퇴 기능입니다.

#### Header

```
{
    "Authorization": "Bearer [accessToken]"
}
```

#### Response

- **204** No Content

### 나의 정보 조회

- **GET** `users/me`
- 나의 정보 조회 기능입니다.

#### Header

```
{
    "Authorization": "Bearer [accessToken]"
}
```

#### Response

- **204** No Content

### 나의 정보 수정

- **PATCH** `users/me`
- 나의 정보 수정 기능입니다.

#### Request Parameters

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| nickname  | string | 닉네임      |
| intro     | string | 자기소개    |

#### Header

```
{
    "Authorization": "Bearer [accessToken]"
}
```

#### Response

- **204** No Content

### 프로필 사진 수정

- **PATCH** `users/me/profile-photo`
- 프로필 사진 수정 기능입니다.

#### Request Parameters

| Parameter       | Type   | Description |
| --------------- | ------ | ----------- |
| profilePhotoUrl | string | 프로필 사진 |

```
{
    "Authorization": "Bearer [accessToken]"
}
```

#### Response

- **204** No Content

### 특정 사용자 정보 조회

- **PATCH** `users/:id`
- 특정 사용자 정보 조회 기능입니다.

#### Response

```json
{
  "id": 1,
  "nickname": "test",
  "intro": "intro",
  "profilePhoto": "profile photo",
  "point": 0,
  "level": 1
}
```

### 로그인

- **POST** `/auth/login`
- 이메일, 비밀번호를 이용해 로그인합니다. 서버에서 accessToken을 클라이언트에게 전달합니다.

#### Request Parameters

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| email     | string | 이메일      |
| password  | string | 비밀번호    |

#### Response

- **200** OK

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### 로그아웃

- **DELETE** `/auth/logout`
- 로그아웃 기능입니다.

#### Header

```
{
    "Authorization": "Bearer [accessToken]"
}
```

#### Response

- **204** No Content

### 토큰 재발급

- **POST** `/auth/token`
- 쿠키의 `refreshToken`을 이용하여 `accessToken`을 재발급하는 기능입니다.

#### Response

- **200** OK

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### 구글 로그인

- **GET** `/oauth/google`
- 구글 `OAuth` 로그인 기능입니다.

### 구글 인증 콜백

- **GET** `/oauth/google/callback`
- 구글 로그인이 완료되면, 인증 프로세스로 리다이렉트하는 기능입니다.

#### Response

- **200** OK

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### 퀘스트 생성

- **POST** `/quests`
- 메인 퀘스트와 서브 퀘스트를 생성하는 기능입니다.

#### Request Parameters

| Parameter  | Type   | Description                             |
| ---------- | ------ | --------------------------------------- |
| title      | string | 퀘스트 제목                             |
| difficulty | enum   | 퀘스트 난이도(`EASY`, `NORMAL`, `HARD`) |
| mode       | enum   | 퀘스트 모드(`MAIN`, `SUB`)              |
| hidden     | enum   | 퀘스트 숨김(`TRUE`, `FALSE`)            |
| startDate  | string | 퀘스트 시작 날짜                        |
| endDate    | string | 퀘스트 종료 날짜                        |
| content    | string | 하위 퀘스트 내용(메인 퀘스트 전용)      |

#### Header

```
{
    "Authorization": "Bearer [accessToken]"
}
```

#### Response

- **201** Created

```json
{
  "message": "success"
}
```

### 퀘스트 완료

- **PATCH** `/quests/:id`
- 메인 퀘스트와 서브 퀘스트 완료 요청 기능입니다.
- 퀘스트의 상태를 `COMPLETED`와 `ON_PROGRESS`상태로 변경합니다.

#### Request Parameters

| Parameter | Type | Description                                     |
| --------- | ---- | ----------------------------------------------- |
| status    | enum | 퀘스트 상태(`COMPLETED`, `FAIL`, `ON_PROGRESS`) |

#### Header

```
{
    "Authorization": "Bearer [accessToken]"
}
```

#### Response

- **204** No Content

### 메인 퀘스트 전체 조회

- **GET** `/quests/main?date=YYYYMMDD`
- 유저의 특정 날짜에 해당하는 메인 퀘스트 전체를 조회하는 기능입니다.
- 특정 날짜는 쿼리 스트링을 통해 전달합니다.

#### Header

```
{
    "Authorization": "Bearer [accessToken]"
}
```

#### Response

- **200** OK

```json
[
  {
    "id": 1,
    "title": "메인 퀘스트",
    "difficulty": "EASY",
    "mode": "MAIN",
    "hidden": "FALSE",
    "status": "ON_PROGRESS",
    "sideQuests": [
      {
        "id": 1,
        "content": "하위 퀘스트",
        "status": "ON_PROGRESS",
        "createdAt": "2024-09-16T13:43:59.955Z",
        "updatedAt": "2024-09-16T13:43:59.955Z"
      },
      ...
    ],
    "startDate": "20240916",
    "endDate": "20240930",
    "createdAt": "2024-09-16T13:43:59.940Z",
    "updatedAt": "2024-09-16T13:43:59.940Z"
  }
  ...
]
```

### 메인 퀘스트 개별 조회

- **GET** `/quests/main/:id`
- 유저의 특정 메인 퀘스트를 조회하는 기능입니다.

#### Header

```
{
    "Authorization": "Bearer [accessToken]"
}
```

#### Response

- **200** OK

```json
  {
    "id": 1,
    "title": "메인 퀘스트",
    "difficulty": "EASY",
    "mode": "MAIN",
    "hidden": "FALSE",
    "status": "ON_PROGRESS",
    "sideQuests": [
      {
        "id": 1,
        "content": "하위 퀘스트",
        "status": "ON_PROGRESS",
        "createdAt": "2024-09-16T13:43:59.955Z",
        "updatedAt": "2024-09-16T13:43:59.955Z"
      },
      ...
    ],
    "startDate": "20240916",
    "endDate": "20240930",
    "createdAt": "2024-09-16T13:43:59.940Z",
    "updatedAt": "2024-09-16T13:43:59.940Z"
  }
```

### 메인 퀘스트 개별 수정

- **PATCH** `/quests/main/:id`
- 유저의 특정 메인 퀘스트를 수정하는 기능입니다.

#### Request Parameters

| Parameter  | Type   | Description                             |
| ---------- | ------ | --------------------------------------- |
| title      | string | 퀘스트 제목                             |
| difficulty | enum   | 퀘스트 난이도(`EASY`, `NORMAL`, `HARD`) |
| hidden     | enum   | 퀘스트 숨김(`TRUE`, `FALSE`)            |
| startDate  | string | 퀘스트 시작 날짜                        |
| endDate    | string | 퀘스트 종료 날짜                        |
| id         | number | 하위 퀘스트의 고유한 id                 |
| content    | string | 하위 퀘스트 내용                        |

#### Header

```
{
    "Authorization": "Bearer [accessToken]"
}
```

#### Request

```json
{
  "title": "메인 퀘스트 수정",
  "difficulty": "NORMAL",
  "hidden": "FALSE",
  "sideQuests": [
    {
      "id": 1,
      "content": "하위 퀘스트 수정"
    },
    {
      "id": 2,
      "content": "하위 퀘스트2 수정"
    }
  ],
  "startDate": "2024-07-23",
  "endDate": "2024-08-24"
}
```

#### Response

- **204** No Content

### 메인 퀘스트 개별 삭제

- **DELETE** `/quests/main/:id`
- 유저의 특정 메인 퀘스트를 삭제하는 기능입니다.

#### Header

```
{
    "Authorization": "Bearer [accessToken]"
}
```

#### Response

- **204** No Content

### 하위 퀘스트 상태 수정

- **PATCH** `/quests/side/:id`
- 유저의 특정 메인 퀘스트를 삭제하는 기능입니다.

#### Request Parameters

| Parameter | Type | Description                                     |
| --------- | ---- | ----------------------------------------------- |
| status    | enum | 퀘스트 상태(`COMPLETED`, `FAIL`, `ON_PROGRESS`) |

#### Header

```
{
    "Authorization": "Bearer [accessToken]"
}
```

#### Response

- **204** No Content

### 서브 퀘스트 전체 조회

- **GET** `/quests/sub?date=YYYYMMDD`
- 유저의 특정 날짜에 해당하는 모든 서브 퀘스트를 조회하는 기능입니다.
- 특정 날짜는 쿼리 스트링을 통해 전달합니다.

#### Header

```
{
    "Authorization": "Bearer [accessToken]"
}
```

#### Response

- **200** OK

```json
[
    {
        "id": 2,
        "title": "서브 퀘스트",
        "difficulty": "DEFAULT",
        "mode": "SUB",
        "hidden": "FALSE",
        "status": "ON_PROGRESS",
        "startDate": "20240917",
        "endDate": "20240917",
        "createdAt": "2024-09-17T08:31:19.718Z",
        "updatedAt": "2024-09-17T08:31:19.718Z"
    },
    ...
]
```

### 서브 퀘스트 개별 수정

- **PATCH** `/quests/sub/:id`
- 유저의 특정 서브 퀘스트를 수정하는 기능입니다.

#### Request Parameters

| Parameter | Type   | Description                  |
| --------- | ------ | ---------------------------- |
| title     | string | 퀘스트 제목                  |
| hidden    | enum   | 퀘스트 숨김(`TRUE`, `FALSE`) |

#### Header

```
{
    "Authorization": "Bearer [accessToken]"
}
```

#### Response

- **204** No Content

### 서브 퀘스트 개별 삭제

- **DELETE** `/quests/sub/:id`
- 유저의 특정 서브 퀘스트를 삭제하는 기능입니다.

#### Request Parameters

| Parameter | Type   | Description                  |
| --------- | ------ | ---------------------------- |
| title     | string | 퀘스트 제목                  |
| hidden    | enum   | 퀘스트 숨김(`TRUE`, `FALSE`) |

#### Header

```
{
    "Authorization": "Bearer [accessToken]"
}
```

#### Response

- **204** No Content

### 포인트 추가 및 차감

- **PATCH** `/points`
- 유저의 포인트를 추가 및 차감하는 기능입니다.
- 포인트는 0점 밑으로 내려가지 않습니다.

#### Request Parameters

| Parameter | Type   | Description                                     |
| --------- | ------ | ----------------------------------------------- |
| id        | number | 퀘스트의 고유한 id                              |
| status    | enum   | 퀘스트 상태(`COMPLETED`, `FAIL`, `ON_PROGRESS`) |

#### Header

```
{
    "Authorization": "Bearer [accessToken]"
}
```

#### Response

- **204** No Content

### 회원 순위 조회

- **GET** `/ranking?page=1&limit=30`
- 포인트 점수에 따라 회원 순위를 조회하는 기능입니다.

### Response

- **200** OK

```

```
