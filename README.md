# NEXUS – Edge AI Smart Lock

**Hệ thống khóa cửa thông minh tích hợp nhận diện khuôn mặt sử dụng AI biên trên STM32H750.**

**Graduation Project | Embedded Firmware | Embedded AI | IoT | Bootloader & OTA**

## 1. Project Overview – Tổng quan dự án

NEXUS là hệ thống khóa cửa thông minh được phát triển theo kiến trúc đa vi điều khiển, kết hợp xử lý AI trực tiếp trên thiết bị, xác thực đa phương thức, quản lý từ xa và cập nhật firmware qua mạng.

Khác với các hệ thống nhận diện khuôn mặt sử dụng máy chủ hoặc máy tính nhúng chạy Linux, NEXUS triển khai trực tiếp hai mô hình BlazeFace và MobileFaceNet trên cùng một vi điều khiển STM32H750 sử dụng nhân ARM Cortex-M7, không có bộ tăng tốc NPU chuyên dụng.

Quá trình phát hiện, căn chỉnh, trích xuất đặc trưng và so khớp khuôn mặt được thực hiện tại thiết bị mà không phụ thuộc vào Internet hoặc máy chủ.

Trọng tâm của dự án là giải quyết đồng thời các bài toán về giới hạn tài nguyên phần cứng, tổ chức kiến trúc Firmware, truyền nhận dữ liệu, xử lý AI, bảo mật và quản lý vòng đời firmware.

## 2. Technical Highlights – Điểm nổi bật kỹ thuật

- Triển khai hai mô hình Deep Learning trên STM32H750.
- Thiết kế hệ thống sử dụng hai STM32H750 và một ESP32-S3.
- Xây dựng kiến trúc Hierarchical State Machine (HSM).
- Quản lý bộ nhớ ngoài QSPI Flash và SDRAM bằng Linker Script.
- Xử lý DMA, Interrupt, MPU và D-Cache Coherency.
- Xây dựng giao thức SPI và UART riêng.
- Đồng bộ giao tiếp SPI bằng tín hiệu GPIO READY.
- Tiền xử lý ảnh, giải mã Anchor, Affine Transformation và Bilinear Interpolation.
- Nhận diện khuôn mặt bằng vector đặc trưng 128 chiều.
- Bootloader thực thi chương trình từ Flash ngoài theo cơ chế XIP.
- Cập nhật firmware OTA theo kiến trúc phân vùng A/B.
- Xác thực thiết bị bằng HMAC-SHA256.
- Bảo vệ mật khẩu bằng PBKDF2-HMAC-SHA256.
- Phát triển Server, Desktop, Mobile và quản trị cục bộ qua BLE.

## 3. System Architecture – Kiến trúc hệ thống

Hệ thống được phân chia thành ba khối xử lý chính nhằm tách biệt nhiệm vụ điều khiển, suy luận AI và truyền thông mạng.

| Khối xử lý | Nhiệm vụ |
|---|---|
| MCU1 – STM32H750 | Điều phối hệ thống, thu nhận ảnh, xác thực, điều khiển khóa và OTA |
| MCU2 – STM32H750 | Phát hiện và nhận diện khuôn mặt bằng hai mô hình AI |
| ESP32-S3 | Gateway Wi-Fi, TCP, BLE và xác thực truyền thông |
| NEXUS Server | Quản lý tài khoản, thiết bị, lịch sử và firmware |
| Desktop / Mobile | Giao diện điều khiển và quản lý hệ thống |

**Luồng giao tiếp:**

- MCU1 ↔ MCU2: SPI + GPIO READY.
- MCU1 ↔ ESP32-S3: UART.
- ESP32-S3 ↔ Server: Wi-Fi / TCP.
- ESP32-S3 ↔ Local Admin: BLE GATT.
- Server ↔ Desktop / Mobile: REST API và WebSocket.

Việc tách riêng MCU xử lý AI giúp hạn chế ảnh hưởng của các tác vụ tính toán nặng đến khối điều khiển và xác thực.

MCU1 giữ vai trò điều phối và quyết định điều khiển cơ cấu khóa.

## 4. Hardware Design – Phần cứng

| Thành phần | Chức năng |
|---|---|
| 2 × STM32H750 | Điều khiển hệ thống và xử lý AI |
| ESP32-S3 | Wi-Fi và Bluetooth Low Energy |
| Camera OV7725 M12 | Thu nhận hình ảnh |
| RFID RC522 | Xác thực bằng thẻ |
| Fingerprint ZFM5-12 | Xác thực vân tay |
| LCD ST7735 | Hiển thị trạng thái |
| Keypad 4×4 | Nhập PIN và OTP |
| QSPI Flash | Lưu chương trình và trọng số AI |
| SDRAM | Bộ nhớ làm việc cho AI |
| SD Card | Lưu trữ firmware OTA |
| Relay / Electric Lock | Điều khiển khóa cửa |

## 5. Firmware Architecture – Kiến trúc phần mềm nhúng

### Hierarchical State Machine (HSM)

Firmware MCU1 được tổ chức theo kiến trúc máy trạng thái phân cấp thay vì sử dụng FSM phẳng.

Các nhóm trạng thái chính:

- ST_SYSTEM: xử lý sự kiện toàn cục.
- ST_IDLE: chờ yêu cầu.
- ST_AUTHENTICATING: xử lý xác thực.
- ST_MANAGEMENT: thực hiện nghiệp vụ quản lý.
- ST_UNLOCK: điều khiển khóa cửa.

Các trạng thái xác thực con bao gồm PIN, RFID, vân tay và khuôn mặt.

Các trạng thái quản lý bao gồm đăng ký, xóa người dùng, đổi PIN, tạo OTP, truy vấn danh sách và chụp ảnh.

### Event-driven Architecture

Các sự kiện từ thiết bị ngoại vi và giao tiếp truyền thông được đưa vào hàng đợi FIFO.

Cơ chế phân phối sự kiện:

1. Lấy sự kiện từ hàng đợi.
2. Gọi handler của trạng thái đang hoạt động.
3. Nếu chưa được xử lý, chuyển sự kiện lên trạng thái cha.
4. Tiếp tục cho đến khi sự kiện được xử lý hoặc đến trạng thái gốc.
5. Bỏ qua sự kiện nếu không có handler phù hợp.

Quá trình chuyển sự kiện lên trạng thái cha không làm thay đổi trạng thái đang hoạt động.

### Những bài toán được giải quyết

- Phân chia trách nhiệm giữa các trạng thái.
- Tái sử dụng logic xử lý sự kiện chung.
- Quản lý timeout và lỗi truyền thông.
- Điều phối các nghiệp vụ xác thực và quản lý.
- Hạn chế xung đột giữa các tác vụ.
- Tách lớp giao tiếp truyền thông khỏi logic nghiệp vụ.

Hệ thống sử dụng vòng lặp chính kết hợp DMA, Interrupt, hàng đợi và các máy trạng thái xử lý theo từng giai đoạn.

## 6. Embedded AI – Triển khai AI trên vi điều khiển

Hai mô hình AI được chuyển đổi bằng STM32Cube.AI và tích hợp vào STM32CubeIDE.

| Thông số | BlazeFace (AI1) | MobileFaceNet (AI2) |
|---|---|---|
| Nhiệm vụ | Phát hiện khuôn mặt | Trích xuất đặc trưng |
| Input | 128 × 128 × 3 | 112 × 112 × 3 |
| Kiểu dữ liệu đầu vào | Float32 | INT8 |
| Output | Bounding Box, Landmark, Score | Vector 128 chiều |
| Nền tảng thực thi | STM32H750 | STM32H750 |

### Image Processing Pipeline

1. Thu ảnh từ camera bằng DCMI kết hợp DMA.
2. Truyền ảnh RGB565 kích thước 160 × 120, tương ứng 38.400 byte, từ MCU1 sang MCU2.
3. Cắt ảnh và đệm đen để tạo ảnh 128 × 128.
4. Chuyển đổi RGB565 sang RGB và chuẩn hóa dữ liệu.
5. Thực hiện suy luận BlazeFace.
6. Hậu xử lý bốn tensor đầu ra.
7. Giải mã Bounding Box và Landmark.
8. Kiểm tra Confidence, kích thước và tư thế khuôn mặt.
9. Căn chỉnh khuôn mặt bằng Affine Transformation.
10. Nội suy ảnh bằng Bilinear Interpolation.
11. Chuyển đổi ảnh sang BGR INT8.
12. Chuyển bố cục tensor từ HWC sang CHW.
13. Thực hiện suy luận MobileFaceNet.
14. Chuẩn hóa L2 và so khớp vector đặc trưng.

### BlazeFace Post-processing

Mô hình sử dụng tổng cộng 896 Anchor được phân bố trên hai Feature Map:

- Feature Map 16 × 16: 512 Anchor.
- Feature Map 8 × 8: 384 Anchor.

Firmware thực hiện lựa chọn dự đoán, chuyển đổi Logit bằng Sigmoid, giải mã tọa độ và kiểm tra các điều kiện chất lượng trước khi đưa ảnh vào mô hình thứ hai.

### Face Enrollment & Recognition

Khi đăng ký, hệ thống thu thập ba vector đặc trưng 128 chiều, tính trung bình và chuẩn hóa L2 để tạo vector đại diện cho người dùng.

Khi nhận diện, vector đầu vào được so sánh với dữ liệu đã đăng ký bằng Cosine Similarity.

Ngưỡng nhận diện hiện tại: 0,65.

FaceDB hỗ trợ năm ID người dùng và được lưu trong SDRAM ở phiên bản nguyên mẫu hiện tại.

## 7. Memory Management – Quản lý bộ nhớ

Một trong những thách thức chính của dự án là triển khai hai mô hình AI trên STM32H750 có dung lượng Flash nội giới hạn.

Giải pháp sử dụng kết hợp:

- Internal Flash.
- External QSPI Flash.
- DTCM RAM.
- AXI SRAM.
- SRAM D2.
- External SDRAM.

Linker Script được tùy chỉnh để phân bổ chương trình, trọng số AI, vùng Activation, ảnh đầu vào và bộ đệm giao tiếp vào các vùng nhớ phù hợp.

### Memory Mapping

| Vùng nhớ MCU2 | Địa chỉ |
|---|---|
| QSPI Flash | 0x90000000 |
| DTCM RAM | 0x20000000 |
| AXI SRAM | 0x24000000 |
| SRAM D2 | 0x30000000 |
| SDRAM | 0xC0000000 |

Các kỹ thuật được sử dụng:

- Custom Linker Sections.
- Memory-mapped QSPI.
- Execute In Place (XIP).
- MPU Configuration.
- D-Cache Clean / Invalidate.
- 32-byte Memory Alignment.
- Phân bổ bộ đệm phù hợp với DMA.
- Khởi tạo vùng nhớ ngoài trước khi sử dụng AI.

Việc tổ chức bộ nhớ nhằm đảm bảo đủ tài nguyên cho hai mô hình AI, đồng thời xử lý đúng vấn đề đồng bộ dữ liệu giữa CPU, Cache và DMA.

## 8. Communication Protocols – Giao thức truyền thông

### SPI Communication

MCU1 hoạt động ở chế độ SPI Master, MCU2 hoạt động ở chế độ SPI Slave.

SPI được lựa chọn để truyền dữ liệu ảnh giữa hai vi điều khiển.

Tín hiệu READY được bổ sung vì SPI Slave không thể tự tạo xung clock để chủ động truyền kết quả về Master.

Giao thức hỗ trợ:

- Đăng ký khuôn mặt.
- Nhận diện khuôn mặt.
- Yêu cầu và truyền ảnh.
- Truy vấn danh sách.
- Xóa dữ liệu.
- Trả kết quả và xử lý lỗi.

Các frame được kiểm tra bằng CRC16-CCITT-FALSE.

### UART Communication

MCU1 và ESP32 sử dụng giao thức nhị phân riêng.

Frame điều khiển có cấu trúc:

SOF | CMD | SEQ | LEN | DATA | CRC16 | EOF

Giao thức hỗ trợ:

- ACK và RESULT.
- Thông báo tiến trình.
- Quản lý người dùng.
- Truyền lịch sử.
- Truyền ảnh.
- OTA.
- Local Admin.

CRC16/MODBUS được sử dụng cho các frame UART điều khiển và block ảnh.

Dữ liệu ảnh được chia thành các block 512 byte, kết hợp cơ chế ACK theo INDEX, timeout và retry.

Firmware phân biệt giữa thời điểm truyền DMA hoàn thành và thời điểm thiết bị đối diện xác nhận đã nhận dữ liệu.

### Reliability Mechanisms

- Sequence Number.
- Frame Validation.
- CRC16 / CRC32.
- ACK / RESULT.
- Timeout / Retry.
- Event ID.
- DMA Completion Tracking.
- Transmission Queue.
- Automatic Reconnection.

## 9. Bootloader & OTA Firmware Update

Hệ thống hỗ trợ cập nhật firmware từ xa mà không cần kết nối thiết bị nạp trực tiếp trong mỗi lần cập nhật.

Bootloader được lưu trong Flash nội. Application được thực thi từ QSPI Flash ngoài theo cơ chế XIP.

### A/B Firmware Partition

| Phân vùng | Địa chỉ bắt đầu |
|---|---|
| Slot A | 0x90000000 |
| Slot B | 0x90400000 |

### OTA Update Process

1. Server gửi thông tin firmware đến thiết bị.
2. MCU1 chủ động yêu cầu từng block 1024 byte.
3. Dữ liệu được lưu tạm trên thẻ SD.
4. Kiểm tra kích thước và CRC32 toàn bộ firmware.
5. Chờ yêu cầu cài đặt và điều kiện hệ thống phù hợp.
6. Ghi yêu cầu cập nhật vào RTC Backup Registers.
7. Reset vi điều khiển.
8. Bootloader lựa chọn phân vùng không hoạt động.
9. Ghi firmware mới vào QSPI Flash.
10. Đọc lại và xác minh dữ liệu.
11. Cập nhật Boot Metadata.
12. Cấu hình QSPI Memory-mapped, VTOR và MSP.
13. Chuyển quyền thực thi sang Application.

Firmware cũ được giữ lại làm phương án dự phòng.

Các cơ chế Trial/Confirm và Fallback có trong thiết kế Bootloader. Tuy nhiên, luồng OTA hiện tại xác nhận firmware sau khi kiểm tra dữ liệu ghi thành công; việc tự động rollback khi ứng dụng mới gặp lỗi lúc vận hành vẫn cần hoàn thiện.

## 10. Security – Bảo mật

### Device Authentication

ESP32 và Server sử dụng HMAC-SHA256 kết hợp khóa bí mật và Nonce phiên để thực hiện xác thực kết nối.

Cơ chế Challenge–Response cho phép xác thực mà không cần truyền khóa bí mật trực tiếp qua mạng.

Các bản tin thuộc giao thức TCP được kiểm tra mã xác thực theo quy ước của hệ thống.

### Password Protection

PBKDF2-HMAC-SHA256 được sử dụng để bảo vệ mật khẩu quản trị.

| Thông số | ESP32 Local Admin | NEXUS Server |
|---|---|---|
| Salt | 16 byte | 16 byte |
| Iterations | 100.000 | 600.000 |
| Derived Key | 32 byte | 32 byte |
| Lưu trữ | NVS | SQLite |

Hệ thống lưu giá trị dẫn xuất thay vì lưu trực tiếp mật khẩu gốc.

### Local Admin Security

- Kích hoạt chế độ quản trị tại thiết bị.
- Ghép đôi BLE bằng Passkey hiển thị trên LCD.
- Xác thực Setup Code hoặc mật khẩu quản trị.
- Quản lý Session ID.
- Cấp và thu hồi quyền quản trị.
- Giới hạn số lần xác thực sai.

HMAC không mã hóa nội dung truyền thông. TLS và chữ ký số firmware là những nội dung cần bổ sung trước khi triển khai sản phẩm thực tế.

## 11. NEXUS Software Suite

Phần mềm quản lý được tổ chức theo kiến trúc Client–Server.

| Thành phần | Công nghệ |
|---|---|
| NEXUS Server | Python, FastAPI, SQLite |
| NEXUS Desktop | Python, Web UI |
| NEXUS Mobile | Flutter / Dart |
| Remote Communication | REST API, WebSocket, TCP |
| Local Administration | BLE GATT |

Các chức năng quản lý:

- Đăng nhập tài khoản.
- Quản lý ID người dùng.
- Đăng ký và xóa dữ liệu xác thực.
- Đổi PIN và tạo OTP.
- Mở khóa từ xa.
- Theo dõi lịch sử truy cập.
- Chụp và xem ảnh camera.
- Quản lý cập nhật firmware.
- Cấu hình Wi-Fi thông qua BLE.

Các chức năng xác thực tại thiết bị được thiết kế để không phụ thuộc vào kết nối Server.

## 12. Engineering Challenges – Các bài toán kỹ thuật

| Bài toán | Giải pháp triển khai |
|---|---|
| Giới hạn Flash và RAM | QSPI, SDRAM, Custom Linker Script |
| AI và điều khiển cùng hệ thống | Phân chia nhiệm vụ giữa hai STM32 |
| Dữ liệu ảnh kích thước lớn | SPI, DMA và truyền theo block |
| Đồng bộ Master và Slave | GPIO READY, State Machine |
| Cache và DMA không đồng nhất | Memory Alignment, Clean/Invalidate |
| Nhiều nghiệp vụ và sự kiện | HSM, FIFO, Event Dispatch |
| Khuôn mặt khác nhau về tư thế | Landmark, Affine, Bilinear |
| Phát hiện lỗi truyền nhận | CRC, ACK, SEQ, Timeout, Retry |
| Cập nhật firmware từ xa | Bootloader XIP, OTA A/B |
| Xác thực thiết bị | HMAC-SHA256 |
| Bảo vệ mật khẩu | PBKDF2-HMAC-SHA256 |

## 13. Experimental Results – Kết quả đánh giá

Số liệu thử nghiệm sơ bộ được trình bày trong báo cáo đồ án:

| Điều kiện | Kết quả nhận diện đúng |
|---|---:|
| Chính diện, đủ sáng | 85% |
| Ánh sáng yếu | 50% |
| Khuôn mặt nghiêng nhẹ | 65% |
| Khoảng cách 30 cm | 80% |
| Khoảng cách 50 cm | 85% |
| Người dùng đeo kính | 50% |

Tổng hợp kết quả:

- Nhận diện đúng người đã đăng ký: 83/120 lượt (69,17%).
- Từ chối đúng người chưa đăng ký: 46/50 lượt (92%).
- False Acceptance Rate (FAR): 4/50 lượt (8%).

Đây là số liệu đánh giá sơ bộ trên nguyên mẫu, chưa phải kết quả chứng nhận hoặc kiểm thử độc lập. Độ chính xác và FAR cần tiếp tục cải thiện trước khi ứng dụng vào sản phẩm kiểm soát truy cập thực tế.

## 14. Current Limitations & Future Development

- Nâng cao độ chính xác nhận diện khuôn mặt.
- Bổ sung Face Anti-Spoofing.
- Lưu trữ FaceDB trong bộ nhớ không mất dữ liệu.
- Lưu lịch sử offline lâu dài thay cho hàng đợi RAM giới hạn.
- Tối ưu thời gian suy luận AI và truyền nhận dữ liệu.
- Bổ sung TLS và bảo mật dữ liệu lưu trữ.
- Xác thực firmware bằng chữ ký số.
- Hoàn thiện Trial/Confirm/Rollback.
- Thiết kế PCB và cải thiện khả năng chống nhiễu.
- Tối ưu năng lượng và kiểm thử độ ổn định dài hạn.

## 15. Technologies & Skills

**Programming Languages**

C, C++, Python, Dart.

**Embedded Systems**

ARM Cortex-M7, STM32, ESP32, STM32 HAL, GPIO, Interrupt, DMA, RTC, DCMI, FMC, QSPI.

**Firmware Engineering**

HSM, Event-driven Architecture, State Machine, Linker Script, MPU, Cache Coherency, Bootloader, XIP, OTA.

**Communication**

SPI, UART, TCP/IP, Wi-Fi, BLE GATT, REST API, WebSocket.

**Embedded AI**

STM32Cube.AI, BlazeFace, MobileFaceNet, Tensor Processing, Image Processing, Affine Transformation, Cosine Similarity.

**Security**

CRC16, CRC32, HMAC-SHA256, PBKDF2, Challenge–Response Authentication.

**Development Tools**

STM32CubeIDE, STM32CubeMX, STM32Cube.AI, Arduino Framework, Python, Flutter.

## 16. Project Objectives

Dự án hướng đến việc phát triển năng lực thiết kế Firmware và tích hợp hệ thống nhúng, từ lựa chọn kiến trúc phần cứng, quản lý tài nguyên bộ nhớ, xây dựng giao thức truyền thông, triển khai AI cho đến quản lý và cập nhật thiết bị.

NEXUS là nguyên mẫu phục vụ nghiên cứu và phát triển kỹ thuật, hướng tới một hệ thống khóa cửa thông minh có khả năng xử lý AI tại thiết bị, quản lý linh hoạt và mở rộng trong tương lai.

---

**Project Status:** Graduation Project – Functional Prototype.

**Focus:** Embedded Firmware Engineering, Embedded AI and System Architecture.
