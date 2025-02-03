Welcome to the JZP wiki!

### 📌 API 명세서

### 1. 영화 그룹별 추천 영화 조회

#### `POST /api/movie/showmovie/{group}`

- **설명**: 사용자 그룹에 따라 추천 영화 리스트를 조회, 그룹은 `youth` (청소년) 또는 `old` (노인)으로 구분
- **요청 파라미터**: 
    Path Variable:
    group: String (사용자 그룹, 예: "youth", "old")
    Request Body:
    movieCalendar: Date (영화 상영일)
        Response:
        success: Boolean
        message: String
        movieCalendar: Date (요청된 영화 날짜)
        movies: List<MovieResponse> (영화 목록)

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
- **설명**: 특정 영화의 상영 시간과 상영관 정보 업데이트

Request Body:

movieId: 영화 UUID
movieTime: 상영 시간 (형식: yyyy-MM-dd HH:mm:ss)
movieTheater: 상영관 이름

#### request example:
```json
{
    "movieCalendar": "2025-02-15"
}
#### response example: