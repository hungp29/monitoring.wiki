# Giới thiệu Monitoring và Alert

## **1. Giới thiệu**

* Mục tiêu:
    * Hiểu các khái niệm cơ bản về Metric, Dashboard, Alert
    * Prometheus, Alertmanager, Grafana là gì, tìm hiểu cách tích hợp các công cụ để giám sát hiệu quả hệ thống.
* Câu hỏi khởi động:
    * Tại sao chúng ta cần giám sát?
    * Giám sát giúp gì trong việc duy trì hệ thống?

**Metric:** là một giá trị đo lường (định lượng) biểu diễn trạng thái hoặc hiệu năng của một hệ thống. Nó cung cấp thông tin cụ thể để theo dõi và phân tích.

* **Đặc điểm chính:**
    * **Đơn vị đo lường:** Ví dụ, thời gian phản hồi (ms), lượng CPU sử dụng (%), dung lượng bộ nhớ (GB), số lượng yêu cầu (request/sec).
    * **Tần suất cập nhật:** Metrics thường được thu thập theo chu kỳ (ví dụ: mỗi giây, mỗi phút).
    * **Nguồn dữ liệu:** Thu thập từ hệ điều hành, ứng dụng, máy chủ, hoặc cơ sở dữ liệu.
* **Ví dụ:**
    * Tỷ lệ lỗi HTTP 5xx (%).
    * CPU usage của một máy chủ.

**Dashboard:** là giao diện trực quan hiển thị dữ liệu từ các metrics dưới dạng biểu đồ, bảng, hoặc số liệu tổng hợp. Nó giúp người dùng dễ dàng theo dõi và hiểu tình trạng hệ thống.

* **Đặc điểm chính:**
    * **Tùy biến:** Người dùng có thể lựa chọn cách hiển thị dữ liệu (biểu đồ đường, biểu đồ cột, gauge, v.v.).
    * **Tổng quan**: Hiển thị nhiều thông tin cùng một lúc để cung cấp bức tranh toàn cảnh về hệ thống.
    * **Tương tác**: Một số dashboard cho phép người dùng tương tác với dữ liệu, ví dụ: lọc theo thời gian, xem chi tiết.
* **Ví dụ**:
    * Một dashboard hiển thị CPU, RAM, request rate, ...
    * Dashboard giám sát số lượng request thành công và thất bại của một application.

**Alert:** là một thông báo tự động được kích hoạt khi một hoặc nhiều điều kiện từ metric vượt ngưỡng đã định trước. Mục tiêu của alert là cảnh báo sớm để người dùng xử lý sự cố.

* **Đặc điểm chính**:
    * **Điều kiện kích hoạt**: Xác định ngưỡng và logic, ví dụ:
        * CPU > 90% trong 5 phút.
        * HTTP 5xx > 1% trong 10 phút.
    * **Kênh thông báo**: Email, Slack, SMS, hoặc các hệ thống quản lý sự cố (Opsgenie, PagerDuty, ...).
    * **Độ trễ**: Một số hệ thống alert có thể cấu hình độ trễ để tránh false positive (cảnh báo sai).
* **Ví dụ**:
    * Cảnh báo khi lưu lượng request tăng đột biến.
    * Cảnh báo khi thời gian response vượt ngưỡng

**Sự liên kết giữa Metric, Dashboard, và Alert**

* **Metrics**: Là dữ liệu thô, nền tảng để giám sát.
* **Dashboard**: Cung cấp cái nhìn tổng quan về metrics, giúp người dùng phân tích và so sánh.
* **Alert**: Đưa ra thông báo tự động dựa trên metrics, giúp nhanh chóng xử lý vấn đề.

**Công cụ phổ biến hỗ trợ 3 khái niệm trên:**

* **Prometheus + Alertmanager + Grafana**: Thu thập metrics (Prometheus), hiển thị dashboard (Grafana) và cấu hình alert (Alertmanager).
* **Datadog:** Tích hợp sẵn metric collection, dashboard, và alert.

## **2. Metric và các loại metric phổ biến**

**Metrics là gì?**

* Số liệu định lượng về hiệu suất, trạng thái hoặc hành vi của hệ thống.
* Ví dụ: CPU usage, Memory consumption, Request per second (RPS), Latency, Error rate.

**Phân loại metrics**:

* **Counter**: Đếm số lượng sự kiện (ví dụ: số request, số lỗi).

    ![image](https://github.com/user-attachments/assets/b17e3e53-a26e-49c6-b437-71c58881b91f)

* **Gauge**: Biểu diễn trạng thái tại một thời điểm (ví dụ: số lượng connection tới server hiện tại).

    ![image](https://github.com/user-attachments/assets/5ddfad96-de90-4214-80c0-3e58ed798046)

* **Histogram**: Đo đạc phân phối (ví dụ: độ trễ của các request).

    ![image](https://github.com/user-attachments/assets/25b73583-a8ac-40a1-b22e-ed29e53a0f87)

* **Summary**: Tương tự Histogram nhưng tính toán trước phần trăm phân vị (percentile).

## **3. Prometheus và cơ chế hoạt động**

**Prometheus** là một hệ thống giám sát và cảnh báo mã nguồn mở, tập trung vào việc thu thập, lưu trữ và truy vấn các metrics.

![image](https://github.com/user-attachments/assets/de7d4195-ff9e-4e8d-9ca8-68feb2b089fd)

*  **Chức năng chính:**
    * Thu thập metrics từ các application hoặc service thông qua giao thức HTTP.
    * Lưu trữ dữ liệu theo kiểu time-series (theo thời gian).
    * Hỗ trợ viết **queries** với PromQL để phân tích dữ liệu.
    * Tích hợp với các hệ thống cảnh báo như Alertmanager.
* **Cơ chế hoạt động:**
    * **Pull-based model**: Prometheus pull dữ liệu từ các target (service, app).
        * **Lợi ích của Pull-based**
            * **Đơn giản**: Giám sát dựa trên pull dễ dàng thiết lập và quản lý vì Prometheus chủ động lấy dữ liệu từ các mục tiêu đã định nghĩa theo các khoảng thời gian đã lên lịch.
            * **Service Discovery**: Prometheus dễ dàng tích hợp với các cơ chế Service Discovery (như Kubernetes, Consul, v.v.) để tự động phát hiện và lấy dữ liệu từ các target mới khi chúng xuất hiện, duy trì phạm vi giám sát.
            * **Độ tin cậy:** Prometheus có thể phát hiện khi một target bị gián đoạn, giúp việc xác định và khắc phục sự cố dễ dàng hơn.
            * **Kiểm soát**: Bạn có thể kiểm soát chi tiết về tần suất và các metric nào sẽ được lấy từ mỗi mục tiêu.
        * **Nhược điểm của Pull-based**
            * **Khả năng mở rộng**: Các hệ thống dựa trên pull có thể gặp vấn đề về khả năng mở rộng khi số lượng target tăng lên, đòi hỏi nhiều tài nguyên hơn để quản lý.
            * **Độ phức tạp**: Quản lý và duy trì các tệp cấu hình Prometheus (prometheus.yml) cho việc target discovery và các quy tắc lấy dữ liệu có thể phức tạp, đặc biệt là trong các triển khai quy mô lớn.
            * **Tài nguyên tiêu thụ**: Việc lấy dữ liệu thường xuyên có thể làm tăng tải trên cả các service được giám sát và máy chủ Prometheus, có thể ảnh hưởng đến hiệu suất.
            * **Khả năng gián đoạn**: Nếu Prometheus gặp sự cố hoặc có vấn đề mạng, có thể có sự chậm trễ trong việc thu thập metric cho đến lần lấy dữ liệu theo lịch tiếp theo.
    * **Exporters**: là một **thành phần trung gian** giúp chuyển đổi **metrics** từ các hệ thống hoặc ứng dụng khác nhau thành **định dạng mà Prometheus có thể hiểu và scrape** được.
        * Exporter sẽ thu thập dữ liệu từ các ứng dụng, dịch vụ hoặc hệ thống (ví dụ: Redis, MySQL, Kafka).
        * Chuyển đổi dữ liệu sang định dạng Prometheus metrics.
        * Cung cấp endpoint /metrics để Prometheus có thể scrape dữ liệu.

          |**Exporter**	|**Mô tả**	|**Endpoint cung cấp**	|
          |---	|---	|---	|
          |**Node Exporter**	|Thu thập metrics về hệ thống (CPU, RAM, Disk)	|/metrics	|
          |MySQL Exporter	|Thu thập metrics từ database MySQL	|/metrics	|
          |**Redis Exporter**	|Thu thập metrics từ Redis	|/metrics	|
          |**JMX Exporter**	|Thu thập metrics từ JVM	|/metrics	|
          |**Kafka Exporter**	|Thu thập metrics từ Kafka	|/metrics	|

    * **PromQL**: Ngôn ngữ truy vấn mạnh mẽ để phân tích metrics.

* **Hệ sinh thái Prometheus**:
    * Prometheus Server.
    * Alertmanager: Quản lý và gửi alert.
    * Pushgateway: Xử lý metrics push từ các job tạm thời, Prometheus sau đó sẽ scrape metrics từ Pushgateway thay vì job trực tiếp.

        ![image](https://github.com/user-attachments/assets/207e2ab4-8b73-4e72-944f-9d3ac4cf3345)

        * **Lợi ích của Push-based**
            * **Giảm Tải lên Các Service**: Khi các target đẩy dữ liệu metric, việc tải lên các monitored services giảm xuống vì chúng chỉ report metric khi có, không phải vào mỗi chu kỳ lấy dữ liệu.
            * **Linh Hoạt**: Phù hợp với short-lived jobs vì các job không chạy đủ lâu để monitoring system có thể lấy dữ liệu, các môi trường mà các target không thể expose endpoint để thu thập dữ liệu.
            * **Hiệu Quả trong Việc Sử Dụng Resource**: Vì các metric chỉ được gửi khi có, phương pháp này có thể hiệu quả hơn về việc sử network và CPU.
        * **Nhược điểm của Push-based**
            * **Phụ Thuộc vào External System**: Đối với các short-lived job hoặc batch processes, sự phụ thuộc vào các external system như Pushgateway có thể dẫn đến rủi ro nếu hệ thống này gặp sự cố hoặc trở thành một điểm lỗi duy nhất.
* **Ưu điểm Prometheus:**
    * Mã nguồn mở và dễ tích hợp.
    * Tương thích với nhiều công cụ như Grafana (dùng để tạo dashboard).

## **4. Alertmanager**

**Alertmanager** là một thành phần trong hệ sinh thái của Prometheus, chuyên xử lý và quản lý các cảnh báo (**alerts**) được tạo ra từ **Prometheus Server**. Nhiệm vụ chính của Alertmanager là thu thập, xử lý và gửi thông báo đến người dùng hoặc hệ thống liên quan thông qua các kênh thông báo như email, Slack, PagerDuty, Opsgenie, v.v.

* **Chức năng chính của Alertmanager**
    * Prometheus server sẽ dựa trên các quy tắc cảnh báo (**alert rules**) được định nghĩa trong file cấu hình để gửi alert đến Alertmanager.
    * Alertmanager nhận thông tin và bắt đầu quy trình xử lý.
* **Nhóm các cảnh báo (Alert Grouping)**:
    * Khi có nhiều cảnh báo được kích hoạt, Alertmanager có thể gom nhóm chúng dựa trên các tiêu chí như **labels** (ví dụ: cùng service, cùng máy chủ, cùng loại lỗi).
    * Việc này giúp giảm tải và tránh gửi quá nhiều cảnh báo rời rạc.
* **Silencing**
    * Người dùng có thể tạm thời tắt một số cảnh báo dựa trên điều kiện cụ thể, ví dụ: trong thời gian bảo trì hệ thống.
* **Routing**
    * Alertmanager sử dụng các **routing rules** để định tuyến cảnh báo đến đúng người hoặc kênh thích hợp, dựa trên các nhãn (labels) hoặc nội dung cảnh báo.
    * Ví dụ:
        * Cảnh báo về cơ sở dữ liệu sẽ được gửi đến nhóm DBA.
        * Cảnh báo về mạng sẽ được gửi đến đội vận hành mạng.
        * Cảnh báo service A sẽ được gửi đến team A, ...
        * Cảnh báo warning thì sẽ được gửi đến channel warning, critical sẽ được gửi đến channel critical, ...
* **Notification**:
    * Alertmanager hỗ trợ nhiều hình thức thông báo:
        * Email
        * Slack
        * PagerDuty
        * Opsgenie
        * Webhook (để tích hợp với các hệ thống khác).
    * Các thông báo có thể được tùy chỉnh về nội dung và định dạng.

## **4. Dashboard và Visualization**

* **Vai trò của Dashboard**:
    * Trực quan hóa metrics một cách dễ hiểu.
    * Hỗ trợ quyết định nhanh chóng khi xảy ra sự cố.
* **Công cụ phổ biến**:
    * **Grafana**: Tích hợp hoàn hảo với Prometheus để xây dựng dashboard.

## **4. Best Practice**

Đối với các môi trường có lượng metric nhiều, câu PromQL phức tạp và tốn nhiều tài nguyên, như phép tính ***rate, avg_over_time, histogram_quantile* **thì Prometheus phải tính toán mỗi lần truy vấn. ** Sử dụng Record Rule để lưu kết quả đã tính toán giúp **tăng tốc độ truy vấn** khi dashboard hoặc alert sử dụng metric đó.

Ví dụ:

```
groups:
  - name: example_recording_rules
    interval: 30s
    rules:
      - record: job:http_requests_per_second:rate5m
        expr: rate(http_requests_total[5m])
```

Prometheus chỉ tính toán biểu thức `rate` một lần mỗi 30 giây thay vì tính toán mỗi khi dashboard hoặc alert query nó.

**Lợi ích:**

* Khi bạn có hàng triệu series dữ liệu, các query trực tiếp có thể mất thời gian đáng kể.
* Sử dụng Record Rule để **nén dữ liệu** thành metric đã được tính toán trước.
* Điều này đặc biệt hữu ích khi bạn sử dụng Prometheus để hiển thị các dashboard (ví dụ: Grafana) hoặc trigger alerts.

**Không nên dùng Record Rule trong trường hợp:**

* Nếu query đơn giản hoặc dữ liệu không lớn, việc sử dụng Record Rule là không cần thiết.
* Sử dụng quá nhiều Record Rule có thể làm tăng dung lượng lưu trữ của Prometheus không cần thiết.

