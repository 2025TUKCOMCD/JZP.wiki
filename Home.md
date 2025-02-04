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
    "movieCalendar": "2025-02-15T00:00:00.000+00:00",
    "movies": [
        {
            "movieId": "36366334-3738-3431-2d65-3165622d3131",
            "movieImage": "https://image.url/frozen.jpg",
            "movieName": "겨울왕국",
            "movieType": "판타지",
            "movieRating": "7",
            "movieTime": "14:00:00",
            "movieSeatRemain": 20,
            "movieTheater": "1관"
        },
        {
            "movieId": "36366334-3739-6666-2d65-3165622d3131",
            "movieImage": "https://image.url/your_name.jpg",
            "movieName": "너의 이름은",
            "movieType": "애니",
            "movieRating": "12",
            "movieTime": "14:00:00",
            "movieSeatRemain": 18,
            "movieTheater": "2관"
        },
    ]
}
```

### 2. 영화 시간 저장

#### `POST /api/movie/time`

- Request Body:
  - `movieId: UUID`
  - `movieTime: Localtime`
  - `movieTheater: String`
- Response:
  - `status: String`

#### Request Example:
```json
{
    "movieId": "36366334-3738-3431-2d65-3165622d3131",
    "movieTime": "14:00:00",
    "movieTheater": "1관"
}
```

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

### 3. 해당 시간 영화 불러오기

#### `POST /api/movie/movietime

- Request Body:
  - `movieId: UUID`
  - `movieTime: Localtime`
  - `movieTheater: String`
- Response:
  - `movieId: UUID`
  - `movieCalendar: Date`
  - `movieImage: String`
  - `movieTime: Localtime`
  - `movieTheater: String`

#### Request Example:
```json
{
    "movieId": "36366334-3738-3431-2d65-3165622d3131",
    "movieTime": "12:00:00",   
    "movieTheater": "1관"
}
```

#### response example:
```json
{
            "movieId": "36366334-3738-3431-2d65-3165622d3131",
            "movieCalendar": "2025-02-15",
            "movieImage": "https://image.url/frozen.jpg",
            "movieName": "겨울왕국",
            "movieTime": "12:00:00",
            "movieTheater": "1관"
}
```


### 4. 영화 좌석 저장

#### `POST /api/movie/seat`

- Request Body:
  - `movieId : UUID `
  - `movieName : String `
  - `movieTime : date `
  - `movieSeat : String `
  - `movietheater : String`

- Response:
  - `success: Boolean`
  - `message: String`
  - `movieSeatRemain: int`

#### Request Example:
```json
{
    "movieId": "36366334-3738-3431-2d65-3165622d3131",
    "movieName ": "겨울왕국",
    "movieTime ": "12:00:00",
    "movieSeat ": "A3,A4",
    "movietheater ": "1관",
}

```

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
    "message": "해당 좌석을 예매할 수 없습니다."
}
```

### 5. 영화 인원수 저장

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

#### Request Example:
```json
{
    "movieId": "36366334-3738-3431-2d65-3165622d3131",
    "movieName ": "겨울왕국",
    "movieTime ": "12:00:00",
    "movieSeat ": "A3,A4",
    "movietheater ": "1관",
}

```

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

### 6. 영화 결제내역 조회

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
