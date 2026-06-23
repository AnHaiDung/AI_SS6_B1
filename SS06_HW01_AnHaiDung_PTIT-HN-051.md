1. PHẦN PHÂN TÍCH BỐI CẢNH VÀ LÝ DO THIẾT KẾ PROMPT

Bối cảnh: Giỏ hàng (Shopping Cart) của SpeedyCart có tần suất đọc/ghi cực kỳ lớn. Việc ghi trực tiếp mọi thao tác vào SQL Database đang tạo ra nghẽn cổ chai I/O, làm giảm hiệu năng hệ thống.

Lý do thiết kế prompt đa chiều: * Giúp hệ thống tránh góc nhìn phiến diện nhờ việc ép AI đưa ra nhiều giải pháp công nghệ (Multiple Options) và phân tích kỹ các ràng buộc đánh đổi (Trade-offs).

Chủ động phòng ngừa rủi ro cho hệ thống phân tán thông qua việc giả định và xử lý các lỗi nghiêm trọng (What-if Scenario).

Đảm bảo tính thực thi mã nguồn được ngay lập tức thông qua yêu cầu cụ thể (Implementation).

2. NỘI DUNG PROMPT TỐI ƯU ĐA CHIỀU (ĐÚNG 5 THÀNH PHẦN)

1. Vai trò (Role): Bạn là một Kiến trúc sư hệ thống (System Architect) có 10 năm kinh nghiệm thiết kế các hệ thống E-commerce tải lớn, hiệu năng cao.

2. Mục tiêu (Goal / Task): Hãy thiết kế, tối ưu lại giải pháp lưu trữ giỏ hàng tạm thời và thực hiện các yêu cầu sau:

Multiple Options: Đề xuất 3 công nghệ lưu trữ giỏ hàng tạm thời (SQL Database, In-memory Redis Cache, Client-side Cookie).

Trade-offs: Lập bảng so sánh chi tiết giữa các phương án theo tiêu chí: Tốc độ đọc/ghi, Tính đồng nhất dữ liệu, Khả năng chịu lỗi và Độ phức tạp triển khai.

What-if Scenario: Giải quyết kịch bản: "Nếu cụm máy chủ Redis đột ngột bị crash hoặc mất nguồn điện, làm sao để giỏ hàng không mất sạch?". Hướng dẫn cấu hình cơ chế Persistence (RDB/AOF) và cơ chế fallback ghi tạm xuống SQL.

Implementation: Cung cấp đoạn mã cấu hình kết nối Redis (RedisTemplate) bằng Java Spring Boot.

3. Ngữ cảnh (Context): Hệ thống SpeedyCart đang bị nghẽn cổ chai và tăng độ trễ nghiêm trọng do tính năng Giỏ hàng tạm thời có tần suất đọc/ghi cực kỳ lớn từ người dùng, nhưng hiện tại hệ thống lại đang ghi trực tiếp mọi hành động này vào SQL Database truyền thống.

4. Ràng buộc (Constraint): Giải pháp phải ưu tiên tính sẵn sàng cao (High Availability). Mã nguồn Java bắt buộc phải tối ưu hóa luồng kết nối (connection pool), cấu hình timeout rõ ràng để không gây treo hệ thống khi tải cao, và sử dụng bộ serialize dữ liệu chuẩn hóa JSON.

5. Định dạng (Format): Trả lời ngắn gọn, phân mục rõ ràng theo đúng các nhiệm vụ. Bảng so sánh định dạng bằng Markdown và mã nguồn viết trong khối block code Java có comment tiếng Việt.

3. MINH CHỨNG CHẠY THỰC TẾ (AI LOG RESPONSE)

3.1. Các phương án công nghệ và Bảng so sánh (Trade-offs)

Tiêu chí 
Phương án 1: SQL Database
Phương án 2: In-memory Redis
Phương án 3: Client Cookie/LocalTốc độ đọc/ghiChậm (Do ghi đĩa cứng và lock row)Cực nhanh (< 1ms, xử lý trên RAM)Nhanh (Xử lý tại Client)Tính đồng nhấtRất cao (Đảm bảo tính ACID)Trung bình (Cần đồng bộ sau)Thấp (Dễ lệch khi đổi thiết bị)Chịu lỗi / Mất dữ liệuAn toàn tuyệt đốiNguy cơ mất nếu sập (Cần RDB/AOF)Mất nếu user xóa cache trình duyệtĐộ phức tạpThấp (Hệ thống có sẵn)Trung bình (Cần quản lý cụm cache)Thấp đến trung bình

3.2. Phân tích kịch bản What-if và Giải pháp xử lý

Rủi ro khi Redis crash: Toàn bộ dữ liệu giỏ hàng trên RAM chưa kịp đồng bộ về DB sẽ biến mất, khiến người dùng bị trống giỏ hàng và làm giảm trải nghiệm mua sắm.

Giải pháp khắc phục:

Redis Persistence: Bật đồng thời RDB (chụp ảnh dữ liệu định kỳ) và AOF (ghi log mọi lệnh write với chiến lược appendfsync everysec) để dữ liệu nếu có mất mát khi sập nguồn chỉ giới hạn tối đa trong vòng 1 giây.

Cơ chế Fallback xuống SQL: Sử dụng khối try-catch trong code ứng dụng. Khi xảy ra ngoại lệ RedisConnectionFailureException, hệ thống kích hoạt hàm Fallback tự động chuyển hướng đọc/ghi trực tiếp xuống SQL Database tạm thời để duy trì dịch vụ.

3.3. Mã nguồn cấu hình Java RedisTemplate (Implementation)

Java



package com.speedycart.config;import org.springframework.context.annotation.Bean;import org.springframework.context.annotation.Configuration;import org.springframework.data.redis.connection.RedisStandaloneConfiguration;import org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory;import org.springframework.data.redis.connection.lettuce.LettuceClientConfiguration;import org.springframework.data.redis.core.RedisTemplate;import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;import org.springframework.data.redis.serializer.StringRedisSerializer;import io.lettuce.core.ClientOptions;import io.lettuce.core.SocketOptions;import java.time.Duration;@Configurationpublic class RedisConfig {



    @Bean

    public LettuceConnectionFactory redisConnectionFactory() {

        RedisStandaloneConfiguration redisConfig = new RedisStandaloneConfiguration("localhost", 6379);



        // Cấu hình tối ưu hóa timeout để tránh treo hệ thống khi tải cao

        SocketOptions socketOptions = SocketOptions.builder().connectTimeout(Duration.ofMillis(2000)).build();

        ClientOptions clientOptions = ClientOptions.builder().socketOptions(socketOptions).build();

        LettuceClientConfiguration clientConfig = LettuceClientConfiguration.builder()

                .clientOptions(clientOptions)

                .commandTimeout(Duration.ofMillis(1000))

                .build();



        return new LettuceConnectionFactory(redisConfig, clientConfig);

    }



    @Bean

    public RedisTemplate<String, Object> redisTemplate(LettuceConnectionFactory connectionFactory) {

        RedisTemplate<String, Object> template = new RedisTemplate<>();

        template.setConnectionFactory(connectionFactory);

        

        // Chuẩn hóa bộ Serialize Key dạng String và Value dạng JSON

        template.setKeySerializer(new StringRedisSerializer());

        template.setHashKeySerializer(new StringRedisSerializer());

        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());

        template.setHashValueSerializer(new GenericJackson2JsonRedisSerializer());

        

        template.afterPropertiesSet();

        return template;

    }

}