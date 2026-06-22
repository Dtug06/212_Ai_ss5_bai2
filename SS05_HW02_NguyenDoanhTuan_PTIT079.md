# BÀI 2: TỐI ƯU PROMPT (MULTIPLE OPTIONS, TRADE-OFFS VÀ WHAT-IF SCENARIO)

## 1. Prompt sau khi tối ưu

```text
Hãy đóng vai trò Software Architect và Senior Java Developer có kinh nghiệm thiết kế hệ thống phân tán quy mô lớn.

Bối cảnh:
Tôi đang xây dựng Notification Service bằng Spring Boot để gửi Email và SMS cho khoảng 1 triệu người dùng khi có chương trình khuyến mãi.

Yêu cầu:
- API chính không được bị timeout.
- Hệ thống phải xử lý bất đồng bộ.
- Khả năng mở rộng cao.
- Có thể triển khai trên nhiều server.

Nhiệm vụ:

1. Đề xuất ít nhất 3 phương án kiến trúc xử lý bất đồng bộ:
   - Spring @Async + ThreadPoolTaskExecutor
   - Message Queue (RabbitMQ)
   - Event Streaming (Kafka)

2. Với mỗi phương án hãy mô tả:
   - Kiến trúc hoạt động.
   - Thành phần hệ thống.
   - Luồng xử lý.

3. Lập bảng Trade-offs so sánh:
   - Hiệu năng.
   - Độ phức tạp.
   - Khả năng mở rộng.
   - Khả năng chịu tải.
   - Độ tin cậy.
   - Chi phí vận hành.

4. Phân tích What-if Scenario:
   - Nếu gửi cho 1 triệu người dùng trong 5 phút?
   - Nếu Mail Server bị chậm?
   - Nếu Consumer bị lỗi?
   - Nếu Queue đầy?
   - Nếu tăng lên 10 triệu người dùng?

5. Sau khi phân tích, hãy lựa chọn giải pháp phù hợp nhất.

6. Cuối cùng sinh ra:
   - Sơ đồ kiến trúc.
   - Mã nguồn Spring Boot minh họa.
   - Ví dụ Producer và Consumer.
```

---

# 2. Bảng so sánh kiến trúc (Trade-offs)

```text
+----------------+-------------+-------------+-------------+
| Tiêu chí       | @Async      | RabbitMQ    | Kafka       |
+----------------+-------------+-------------+-------------+
| Hiệu năng      | Trung bình  | Cao         | Rất cao     |
| Dễ triển khai  | Rất dễ      | Trung bình  | Khó         |
| Scale nhiều server | Kém     | Tốt         | Rất tốt     |
| Chịu tải lớn   | Thấp        | Cao         | Rất cao     |
| Retry message  | Hạn chế     | Tốt         | Tốt         |
| Độ tin cậy     | Trung bình  | Cao         | Rất cao     |
| Vận hành       | Dễ          | Trung bình  | Khó         |
| 1 triệu user   | Không phù hợp | Phù hợp   | Rất phù hợp |
+----------------+-------------+-------------+-------------+
```

---

# 3. Phân tích What-if Scenario

### Trường hợp 1: Gửi cho 1 triệu người trong 5 phút

* @Async:

    * Thread tăng rất lớn.
    * Dễ OutOfMemory.
    * API chậm.

* RabbitMQ:

    * Queue lưu message.
    * Consumer xử lý dần.

* Kafka:

    * Phân vùng dữ liệu.
    * Xử lý song song rất tốt.

---

### Trường hợp 2: Mail Server bị chậm

* @Async:

    * Thread bị chiếm giữ.

* RabbitMQ:

    * Message chờ trong queue.

* Kafka:

    * Consumer đọc lại dữ liệu.

---

### Trường hợp 3: Consumer bị lỗi

* RabbitMQ:

    * Retry.

* Kafka:

    * Offset chưa commit.

---

### Trường hợp 4: Tăng lên 10 triệu người dùng

* @Async:

    * Không đáp ứng.

* RabbitMQ:

    * Cần mở rộng.

* Kafka:

    * Dễ scale theo partition.

---

# 4. Kiến trúc đề xuất

```text
User
   |
REST API
   |
Notification Service
   |
Kafka Topic
   |
------------------------
|         |            |
Email     SMS       Push
Consumer Consumer Consumer
```

---

# 5. Mã nguồn minh họa Kafka

```java
@Service
public class NotificationProducer {

    @Autowired
    private KafkaTemplate<String, String> kafkaTemplate;

    public void sendNotification(String message) {
        kafkaTemplate.send("promotion-topic", message);
    }
}
```

```java
@Service
public class EmailConsumer {

    @KafkaListener(
        topics = "promotion-topic",
        groupId = "email-group")
    public void consume(String message) {

        System.out.println(
            "Send Email: " + message);

        // Gửi email tại đây
    }
}
```

```java
@RestController
@RequestMapping("/notify")
public class NotificationController {

    @Autowired
    private NotificationProducer producer;

    @PostMapping
    public String send() {

        producer.sendNotification(
            "Khuyến mãi mới");

        return "Đã đưa vào Queue";
    }
}
```

---


