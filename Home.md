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
            "movieRating": 7,
            "movieTime": "14:00:00",
            "movieSeatRemain": 20,
            "movieTheater": "1관",
            "movieGrade": "전체이용가"
        },
        {
            "movieId": "36366334-3739-6666-2d65-3165622d3131",
            "movieImage": "https://image.url/your_name.jpg",
            "movieName": "너의 이름은",
            "movieType": "애니",
            "movieRating": 12,
            "movieTime": "14:00:00",
            "movieSeatRemain": 18,
            "movieTheater": "2관"
            "movieGrade": "12세 이상"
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
  - `movieGrade": String`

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
            "movieGrade": "전체이용가"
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
  - `movieCustomerDisabled: int `
  - `movieCustomerYouth: int `
  - `movieCustomerAdult: int `
  - `movieCustomerOld: int `
- Response:
  - `status: String `

#### Request Example:
```json
{
    "movieId": "36366334-3738-3431-2d65-3165622d3131",
    "movieCustomerDisabled": "0",
    "movieCustomerDisabled": "3",
    "movieCustomerDisabled": "2",
    "movieCustomerDisabled": "1",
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
    "movieHistory": [
        {
            "movie": {
                "movieImage": "https://image.url/avengers-endgame.jpg",
                "movieType": "애니",
                "movieRating": "7",
                "movieTime": "14:00:00",
                "movieSeatRemain": 40,
                "movieId": "36366334-3738-3431-2d65-3165622d3131",
                "movieName": "겨울왕국",
                "movieTheater": "1관",
                "movieGrade": "전체이용가"
            },
            "price": {
                "youthPrice": 0,
                "oldPrice": 8000,
                "adultPrice": 30000,
                "disabledPrice": 5000
            },
            "movieCustomer": {
                "movieCustomerAdult": 2,
                "movieCustomerDisabled": 1,
                "movieCustomerYouth": 0,
                "movieCustomerOld": 1
            },
            "ticketId": "cf3d9dfd-776a-4b44-b991-5fbac37edc96"
        }
    ],
    "totalPrice": 43000
}
```

###7. 영화 예매내역 조회

#### `POST /api/movie/ticket`

- Request Body:
  - `ticket_Id: UUID `

#### Request Example:
```json
{
    "ticket_Id": "cf3d9dfd-776a-4b44-b991-5fbac37edc96",
}

```
```
{
    "movieHistory": [
        {
            "movie": {
                "movieImage": "https://image.url/avengers-endgame.jpg",
                "movieType": "애니",
                "movieRating": "7",
                "movieTime": "14:00:00",
                "movieSeatRemain": 40,
                "movieId": "36366334-3738-3431-2d65-3165622d3131",
                "movieName": "겨울왕국",
                "movieTheater": "1관",
                "movieGrade": "전체이용가"
            },
            "movieCustomer": {
                "movieCustomerAdult": 2,
                "movieCustomerDisabled": 1,
                "movieCustomerYouth": 0,
                "movieCustomerOld": 1
            },
            "ticketId": "cf3d9dfd-776a-4b44-b991-5fbac37edc96"}
}
```

###7. 홈화면 배너 불러오기

#### `get /api/movie/banner`


#### Resopnse Example:
```json
{
    "movieImage" :"http://3.106.89.95/images/harry2.jpg"
}

```

