1. Time Series data là gì?
Time Series (Dữ liệu chuỗi thời gian) là một tập hợp các điểm dữ liệu được thu thập theo các khoảng thời gian (ngày, tháng, năm, ...) cho phép theo dõi sự thay đổi của một yếu tố nào đó theo thời gian.

Dữ liệu chuỗi thời gian được ứng dụng phổ biến không chỉ trong đời sống (theo dõi lượng mưa, nhiệt độ, ...) mà còn được sử dụng để theo dõi và tìm ra xu hướng trong các hoạt động trong doanh nghiệp theo thời gian. Trong việc monitoring, time series giúp theo dõi các chỉ số của hệ thống (request rate, error rate, ...), giúp ta dự báo khả năng bị lỗi của hệ thống, từ đó chúng ta có thể kiểm tra và xử lý trước tránh trường hợp hệ thống bị gián đoạn.

Ví dụ: Metric HTTP Request
- Metric Name: http_request_total
- Labels:
  - method: Phương thức HTTP (GET, POST, PUT, DELETE)
  - status: Mã trạng thái HTTP (200, 404, 500)
  - handler: api xử lý request (ví dụ: /api/v1/users)
  
