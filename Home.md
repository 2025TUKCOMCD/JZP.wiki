Welcome to the JZP wiki!

### 📌 API 명세서

| HTTP Method | Endpoint | 설명 | 요청 데이터 (Body/Param) | 응답 데이터 |
|------------|---------|-----|-----------------|----------|
| **POST** | `/api/movie/showmovie/{group}` | 특정 연령대(청소년/노인) 우선순위로 영화 목록 조회 | `{ "movieCalendar": "yyyy-MM-dd" }` | `{ "movieCalendar": "yyyy-MM-dd", "movies": [...] }` |
| **POST** | `/api/movie/time` | 영화 상영 시간 저장 | `{ "movieId": "UUID", "movieTime": "yyyy-MM-dd HH:mm:ss", "movieTheater": "string" }` | `{ "status": "success" }` 또는 `{ "status": "failed", "message": "Movie not found" }` |
| **POST** | `/api/movie/seat` | 좌석 및 고객 수 저장 | `{ "movieId": "UUID", "movieSeat": "string", "disabled": int, "youth": int, "adult": int, "old": int }` | `{ "success": true, "movieSeatRemain": int }` 또는 `{ "success": false, "message": "Movie not found or seat reservation failed" }` |
| **POST** | `/api/movie/customer` | 고객 정보 저장 | `{ "movieId": "UUID", "movieImage": "string", "movieName": "string", "movieType": "string", "movieRating": "string", "movieTime": "yyyy-MM-dd HH:mm:ss", "movieSeatRemain": int, "movieTheater": "string", "movieCustomerDisabled": int, "movieCustomerYouth": int, "movieCustomerAdult": int, "movieCustomerOld": int, "movieSeat": "string" }` | `{ "status": "success" }` 또는 `{ "status": "failed", "message": "영화 정보를 찾을 수 없습니다." }` |
| **GET** | `/api/movie/payment/history` | 결제 내역 확인 | 없음 | `{ "totalAmount": int, "paymentDetails": [...] }` |
