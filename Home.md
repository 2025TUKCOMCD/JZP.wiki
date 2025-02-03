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