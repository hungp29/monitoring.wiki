## 1. Time Series data là gì?

Time Series (Dữ liệu chuỗi thời gian) là một tập hợp các điểm dữ liệu được thu thập theo các khoảng thời gian (ngày, tháng, năm, ...) cho phép theo dõi sự thay đổi của một yếu tố nào đó theo thời gian.

Dữ liệu chuỗi thời gian được ứng dụng phổ biến không chỉ trong đời sống (theo dõi lượng mưa, nhiệt độ, ...) mà còn được sử dụng để theo dõi và tìm ra xu hướng trong các hoạt động trong doanh nghiệp theo thời gian. Trong việc monitoring, time series giúp theo dõi các chỉ số của hệ thống (request rate, error rate, ...), giúp ta dự báo khả năng bị lỗi của hệ thống, từ đó chúng ta có thể kiểm tra và xử lý trước tránh trường hợp hệ thống bị gián đoạn.

Ví dụ: Metric HTTP Request
- Metric Name: http_request_total
- Labels:
  - method: Phương thức HTTP (GET, POST, PUT, DELETE)
  - status: Mã trạng thái HTTP (200, 404, 500)
  - handler: api xử lý request (ví dụ: /api/v1/users)
  
  |**Timestamp** |**Value** |**Labels** |
  |--- |--- |--- |
  |2023-12-21 10:00 |150 |{method="GET", status="200", handler="/"} |
  |2023-12-21 10:01 |155 |{method="GET", status="200", handler="/"} |
  |2023-12-21 10:00 |10 | {method="POST", status="500", handler="/api/v1/login"} |
  |2023-12-21 10:01 |12 |{method="POST", status="500", handler="/api/v1/login"} |

## 2. Một số khái niệm
### Trend: là sự chuyển động lên/xuống của dữ liệu trong một khoảng thời gian đủ lớn.
- Upward Trend: Giá trị của dữ liệu có xu hướng tăng theo thời gian
- Downward Trend: Giá trị của dữ liệu có xu hướng giảm theo thời gian
- Horizontal Trend: Giá trị của dữ liệu không có sự thay đổi đáng kẻ theo thời gian
- Damped Trend: Giá trị của dữ liệu giảm dần theo thời gian, nhưng tốc độ càng lúc càng chậm
- Non-linear Trend: Giá trị dữ liệu thay đổi không theo một xu hướng chung
### Seasonality (Tính mùa vụ): những biến động tăng/giảm lặp đi lặp lại một cách đều đặn trong một khoảng thời gian.
  - Weekly Seasonality
  - Monthly Seasonality
  - Annual Seasonality
  - Holiday Seasonality
### Cyclicity (Tính chu kỳ): những biến động lên/xuống lặp lại, hoặc những thay đổi định kỳ, có thể kéo dài trong nhiều năm và chuyển từ giai đoạn này qua giai đoạn khác.
Sự khác nhau giữ Seasonality và Cyclicity