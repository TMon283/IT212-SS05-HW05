# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt cho Bộ Giới hạn Tần suất - Rate Limiter)

### 1. Mô tả ngắn gọn ý đồ thiết kế quy trình 3 bước
Quy trình 3 bước được thiết kế theo tư duy kiến trúc hệ thống chuẩn mực: **Nghiên cứu -> Mở rộng quy mô -> Thực thi và Phòng vệ (Fallback)**.
- **Bước 1 (Tư vấn kiến trúc):** Ép AI so sánh các thuật toán để hiểu bản chất kỹ thuật, tránh nhảy ngay vào code. Bước này giúp nhận diện hiện tượng "tràn lưu lượng ở ranh giới thời gian" (Bursting traffic) của Fixed Window.
- **Bước 2 (Kiến trúc phân tán):** Đưa bài toán từ môi trường đơn máy chủ (Monolithic/Single Server) lên cụm máy chủ phân tán (Distributed System). Bước này giúp người học hiểu rõ sự sai lệch của bộ nhớ cục bộ (Local memory) và lý do tại sao phải dùng Redis.
- **Bước 3 (Thực thi & Dự phòng rủi ro):** Sử dụng kỹ thuật Chain-of-Thought để AI sinh mã nguồn Spring Boot tích hợp Redis. Điểm mấu chốt là thiết kế cơ chế **Resilience (Bảo vệ chủ động)**: Nếu Redis sập, hệ thống tự động Fallback cho phép đi qua (Fail-open) kèm cảnh báo lỗi, thay vì làm sập toàn bộ API Gateway của ứng dụng tài chính.

---

### 2. Nội dung của 3 đoạn Prompt tương ứng với các bước

#### ○ Bước 1: Tư vấn và lựa chọn thuật toán (Multiple Options & Trade-offs)
```text
[Vai trò] Hãy đóng vai trò là một Kiến trúc sư Hệ thống (System Architect) chuyên nghiệp.
[Bối cảnh] Tôi đang xây dựng một cổng API Gateway cho ứng dụng tài chính "SafePay". Nhằm chống lại các cuộc tấn công từ chối dịch vụ (DDoS), tôi cần triển khai tính năng Rate Limiting với quy tắc: Mỗi API Key chỉ được phép gửi tối đa 100 requests trong 1 phút. Nếu vượt quá, trả về mã lỗi HTTP 429.
[Nhiệm vụ] Đừng viết code ngay. Hãy đề xuất ít nhất 2 thuật toán Rate Limiting phổ biến (ví dụ: Token Bucket và Fixed Window). Lập bảng so sánh ưu/nhược điểm của chúng về khía cạnh: Độ chính xác khi gặp luồng dữ liệu tăng đột biến (Burst Traffic) và Chi phí tiêu thụ tài nguyên bộ nhớ trong Java.
```

#### ○ Bước 2: Phân tích kịch bản giả định (What-if Distributed Scenario)
```text
[Bối cảnh & Giả định] Tiếp tục ngữ cảnh ở bước 1. Hiện tại hệ thống "SafePay" đã được mở rộng và chạy trên một cụm gồm 3 máy chủ (Distributed System) đứng sau một bộ cân bằng tải (Load Balancer). Nếu tôi vẫn tiếp tục lưu trữ biến đếm (Request Counter) trong bộ nhớ cục bộ (Local Memory/AtomicInteger) của từng máy chủ thì hệ thống sẽ gặp lỗi sai lệch nghiệp vụ gì?
[Nhiệm vụ] Hãy phân tích lỗ hổng này và đề xuất giải pháp kiến trúc sử dụng Redis làm kho lưu trữ dữ liệu tập trung (Centralized Memory Cache) để giải quyết triệt để bài toán đồng bộ dữ liệu giữa 3 máy chủ.
```

#### ○ Bước 3: Thiết kế Prompt sinh mã nguồn CoT (Code Generation with CoT)
```text
[Vai trò] Hãy đóng vai trò là một Senior Developer chuyên nghiệp.
[Nhiệm vụ] Dựa trên giải pháp phân tán với Redis đã thống nhất ở bước 2, hãy viết một class Java Spring Boot sử dụng Spring Data Redis để triển khai giải pháp Rate Limiter này.
[Ràng buộc & Quy trình CoT] Hãy suy nghĩ và viết ra từng bước phân tích (Chain-of-thought) trước khi sinh code:
1. Giải thích cấu trúc dữ liệu của Key và Value khi lưu trên Redis (Sử dụng kiểu dữ liệu nào, cách đặt tên Key theo API Key, cài đặt TTL/Thời gian sống ra sao).
2. Xử lý bẫy ngoại lệ phòng vệ (Resilience): Nếu cụm Redis đột ngột sập (Connection Timeout/Down), hệ thống phải có cơ chế Fallback gì để bảo vệ ứng dụng tài chính "SafePay" không bị sập theo? (Gợi ý: Áp dụng Fail-open cho phép request đi qua nhưng ghi log lỗi khẩn cấp).
3. Sử dụng thư viện Lombok `@Slf4j` để ghi log chi tiết cho từng hành vi.
[Định dạng] Trình bày mã nguồn Java hoàn chỉnh trong khối code markdown.
```

---

### 3. Minh chứng thực tế (Toàn bộ bản ghi Log chat 3 lượt liên tiếp)

#### ================= LƯỢT CHAT 1 =================

**AI Phản hồi (Bước 1):**
Chào bạn, dưới góc nhìn kiến trúc sư hệ thống, tôi xin phân tích và lập bảng so sánh hai thuật toán phổ biến là **Fixed Window** (Cửa sổ cố định) và **Token Bucket** (Thùng chứa token) để bạn lựa chọn:

| Tiêu chí so sánh | Thuật toán Fixed Window | Thuật toán Token Bucket |
| :--- | :--- | :--- |
| **Cơ chế hoạt động** | Chia thời gian thành các khối cố định (ví dụ từ phút 01:00 đến 02:00). Reset biến đếm về 0 khi sang block mới. | Cấp token vào thùng theo một tốc độ cố định. Mỗi request đến sẽ tiêu thụ 1 token. Nếu thùng hết token -> Từ chối. |
| **Xử lý Burst Traffic (Luồng tăng đột biến)** | **Kém.** Gặp hiện tượng "Tràn lưu lượng ở ranh giới thời gian". Ví dụ: Khách gửi 100 requests ở giây thứ 59 và 100 requests ở giây thứ 61. Hệ thống vẫn chấp nhận nhưng thực tế trong 2 giây khách đã gửi 200 requests (Gấp đôi tải định mức). | **Tốt.** Thùng chứa có một dung lượng tối đa giới hạn (`Capacity`). Cho dù có lượng truy cập tăng vọt, số lượng request tối đa được xử lý cùng lúc không bao giờ vượt quá dung lượng thùng chứa. |
| **Chi phí bộ nhớ (RAM)** | Thấp. Chỉ cần lưu trữ 1 biến đếm (Counter) kiểu Integer cho mỗi API Key. | Cao hơn một chút. Cần lưu cả số lượng token hiện tại kèm mốc thời gian cập nhật cuối cùng (Timestamp). |

**Gợi ý:** Đối với hệ thống tài chính "SafePay", sự ổn định và an toàn là tối thượng, bạn nên ưu tiên chọn **Token Bucket** hoặc biến thể của nó để chặn đứng hiện tượng Burst Traffic ở ranh giới thời gian.

#### ================= LƯỢT CHAT 2 =================

**AI Phản hồi (Bước 2):**
Khi hệ thống của bạn nâng cấp lên cụm **3 máy chủ phân tán (Distributed System)** đứng sau Load Balancer, việc sử dụng bộ nhớ cục bộ (In-Memory như `ConcurrentHashMap` hay `AtomicInteger` của Java) sẽ dẫn đến các lỗi hệ quả nghiêm trọng sau:

1. **Sai lệch giới hạn (Rate Limit Bypass):** Load Balancer sẽ chia đều các request của một khách hàng sang 3 máy chủ khác nhau. Nếu khách hàng gửi 300 requests, mỗi máy chủ nhận 100 requests. Lúc này bộ nhớ cục bộ của cả 3 máy chủ đều báo "Hợp lệ" (vì chưa máy nào vượt ngưỡng 100). Kết quả là khách hàng đã lọt lưới gửi thành công 300 requests/phút, phá vỡ quy tắc nghiệp vụ 100 requests/phút ban đầu.
2. **Không đồng bộ trạng thái:** Nếu máy chủ số 1 nhận phần lớn request và khóa API Key đó lại, nhưng các request tiếp theo của khách hàng bị chuyển sang máy chủ số 2 và 3, khách hàng vẫn truy cập được bình thường.

**Giải pháp kiến trúc tập trung với Redis:**
Để giải quyết triệt để, chúng ta loại bỏ biến đếm cục bộ và sử dụng **Redis làm Centralized Memory Cache** (Bộ nhớ đệm tập trung). Cả 3 máy chủ Spring Boot đều sẽ đóng vai trò là Client kết nối về một cụm Redis chung. Khi một request đính kèm API Key đi vào bất kỳ máy chủ nào, máy chủ đó sẽ gửi lệnh kiểm tra và trừ biến đếm trực tiếp trên Redis thông qua một cơ chế nguyên tử (Atomic operation). Trạng thái giới hạn của khách hàng luôn được đồng bộ duy nhất trên toàn hệ thống.

#### ================= LƯỢT CHAT 3 =================

**AI Phản hồi (Bước 3):**

Dưới đây là phần phân tích từng bước (Chain-of-thought) và mã nguồn triển khai chi tiết cho hệ thống "SafePay":

**Suy luận từng bước (CoT):**
1. **Thiết kế cấu trúc Key/Value trên Redis:** Để đơn giản và tối ưu hiệu năng tối đa cho Redis, chúng ta sẽ áp dụng thuật toán Fixed Window cải tiến bằng lệnh `INCR` và `EXPIRE` nguyên tử của Redis. Cấu trúc Key sẽ là `ratelimit:safepay:<API_KEY>`. Value là một chuỗi số đếm số lượng request. Thời gian sống (TTL) của Key được cấu hình là 60 giây.
2. **Cơ chế dự phòng rủi ro sập Redis (Fail-open Fallback):** Trong hệ thống tài chính, nếu Redis sập, chúng ta không được phép làm sập toàn bộ cổng API Gateway của khách hàng (gây gián đoạn thanh toán). Giải pháp đưa ra là bao bọc toàn bộ khối lệnh gọi sang Redis bằng khối lệnh `try-catch`. Nếu có ngoại lệ `RedisConnectionFailureException`, hệ thống sẽ ghi log lỗi ở mức độ nguy hiểm (`log.error`), sau đó thực hiện **Fallback Fail-open**: Cho phép request đi qua hệ thống (`return true`) để bảo vệ luồng thanh toán của khách hàng, chấp nhận hy sinh tính năng giới hạn tần suất trong khoảnh khắc Redis gặp sự cố.

**Mã nguồn triển khai hoàn chỉnh (Java Spring Boot):**

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.RedisConnectionFailureException;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Component;
import java.util.concurrent.TimeUnit;

@Slf4j
@Component
@RequiredArgsConstructor
public class DistributedRateLimiter {

    private final StringRedisTemplate redisTemplate;
    
    private static final int MAX_REQUESTS_PER_MINUTE = 100;
    private static final long WINDOW_SIZE_IN_SECONDS = 60;
    private static final String KEY_PREFIX = "ratelimit:safepay:";

    /**
     * Kiểm tra tần suất truy cập của một API Key
     * @param apiKey Mã định danh duy nhất của người dùng
     * @return true nếu request được phép đi qua, false nếu vượt quá giới hạn (HTTP 429)
     */
    public boolean isAllowed(String apiKey) {
        if (apiKey == null || apiKey.trim().isEmpty()) {
            log.warn("RateLimiter: API Key bị trống hoặc null. Từ chối truy cập.");
            return false;
        }

        String redisKey = KEY_PREFIX + apiKey;

        try {
            // Thực hiện tăng biến đếm nguyên tử trên Redis
            Long currentCount = redisTemplate.opsForValue().increment(redisKey);

            // Nếu đây là request đầu tiên của cửa sổ thời gian, thiết lập TTL cho key
            if (currentCount != null && currentCount == 1) {
                redisTemplate.expire(redisKey, WINDOW_SIZE_IN_SECONDS, TimeUnit.SECONDS);
            }

            // Kiểm tra xem số lượng request hiện tại có vượt ngưỡng cho phép không
            if (currentCount != null && currentCount > MAX_REQUESTS_PER_MINUTE) {
                log.warn("RATE LIMIT EXCEEDED: API Key [{}] đã vượt quá giới hạn. Hiện tại: {}/{} requests", 
                        apiKey, currentCount, MAX_REQUESTS_PER_MINUTE);
                return false; // Trả về false để Controller chặn lại và ném ra HTTP 429
            }

            log.debug("RateLimiter: API Key [{}] hợp lệ. Số lượng request hiện tại: {}/{}", apiKey, currentCount, MAX_REQUESTS_PER_MINUTE);
            return true;

        } catch (RedisConnectionFailureException | org.springframework.data.redis.RedisSystemException e) {
            // [CƠ CHẾ PHÒNG VỆ CHỦ ĐỘNG - FALLBACK FAIL-OPEN]
            log.error("CRITICAL ERROR: Kết nối tới cụm Redis bị sập đột ngột! Lỗi: {}. " +
                      "Kích hoạt cơ chế tự động Fallback Fail-Open để bảo vệ luồng thanh toán hệ thống SafePay.", 
                      e.getMessage(), e);
            
            // Cho phép request đi qua để tránh làm sập nghẽn cục bộ cổng API Gateway
            return true; 
        } catch (Exception e) {
            log.error("RateLimiter: Gặp lỗi hệ thống không xác định: {}", e.getMessage(), e);
            return true;
        }
    }
}
```
