Welcome to the JZP wiki!

### 📌 API 명세서

### 1. 영화 그룹별 추천 영화 조회

#### `POST /api/movie/showmovie/{group}`

- Path Variable:
  - `group: String ("youth", "old")`
- Request Body:
  - `movieCalendar: Date (영화 상영일)`
- Response:
  - `success: Boolean`
  - `message: String`
  - `movieCalendar: Date (요청된 영화 날짜)`
  - `movies: List<MovieResponse> (영화 목록)`

#### Request Example:
```json
{
    "movieCalendar": "2025-02-15"
}
```

#### response example:
```json
{
    "movieCalendar": "2025-02-15",
    "movies": [
        {
            "movieId": "b6c96ef2-25ed-4d96-8d9e-c81d348ae531",
            "movieImage": "movie_image_url",
            "movieName": "The Youth Movie",
            "movieType": "Action",
            "movieRating": "5",
            "movieTime": "2025-02-03T14:00:00",
            "movieSeatRemain": 100,
            "movieTheater": "Theater 1"
        }
    ]
}
```

### 2. 영화 시간 저장

#### `POST /api/movie/time`

- Request Body:
  - `movieId: UUID`
  - `movieTime: Date`
  - `movieTheater: String`
- Response:
  - `status: String`

#### response example:
- success
```
{
    "status": "success"
}
```
- failed
```
{
    "status": "failed",
    "message": "Movie not found"
}
```

### 3. 영화 좌석 저장

#### `POST /api/movie/seat`

- Request Body:
  - `movieId: UUID `
  - `movieSeat: String `
  - `disabled: int `
  - `youth: int `
  - `adult: int `
  - `old: int `
- Response:
  - `success: Boolean`
  - `message: String`
  - `movieSeatRemain: int`

#### response example:
- success
```
{
    "success": true,
    "movieSeatRemain": 40
}
```
- failed
```
{
    "success": false,
    "message": "해당좌석을 예매할 수 없습니다."
}
```

### 3. 영화 좌석 저장

#### `POST /api/movie/customer`

- Request Body:
  - `movieId: UUID `
  - `movieImage: String `
  - `movieName: String `
  - `movieType: String `
  - `movieRating: String `
  - `movieTime: Date `
  - `movieSeatRemain: int `
  - `movieTheater: String `
  - `movieCustomerDisabled: int `
  - `movieCustomerYouth: int `
  - `movieCustomerAdult: int `
  - `movieCustomerOld: int `
  - `movieSeat: String `
- Response:
  - `status: String `

#### response example:
- success
```
{
    "status": "success"
}
```
- failed
```
{
    "status": "failed",
    "message": "영화 정보를 찾을 수 없습니다."
}
```

### 3. 영화 좌석 저장

#### `GET /api/movie/payment/history`


#### response example:
- success
```
{
    "totalAmount": 50000,
    "paymentHistory": [
        {
            "movieId": "123e4567-e89b-12d3-a456-426614174000",
            "amount": 10000,
            "paymentDate": "2025-02-03T10:00:00"
        }
    ]
}
```
