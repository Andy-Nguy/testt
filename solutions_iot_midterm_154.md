# Đáp án Đề Thi Giữa Kì Môn IoT - Mã Đề 312

*Lưu ý: Nội dung dưới đây được biên soạn lại dựa trên hình ảnh đề thi mã 312 và đối chiếu với dữ liệu giải thích có sẵn.*

## Trang 1

**Câu 1:** Công nghệ RFID (Radio-frequency identification) có phạm vi hoạt động (Range) tối đa được đề cập trong tài liệu là bao nhiêu?
*   **Đáp án:** D. 200 mét.
*   **Giải thích:** Theo tài liệu (Chương 2), công nghệ RFID (đặc biệt là UHF/Microwave) có phạm vi hoạt động tối đa được đề cập là 200m.

**Câu 2:** Vấn đề I4 trong bảo mật IoT là gì?
*   **Đáp án:** B. Thiếu mã hóa tầng giao vận/Xác minh tính toàn vẹn (Lack of Transport Encryption/Integrity Verification).
*   **Giải thích:** I4 đề cập đến rủi ro dữ liệu truyền tải không được mã hóa (ví dụ dùng giao thức bản rõ) hoặc không được xác minh toàn vẹn.

**Câu 3:** Khái niệm IoE (Internet of Everything) của Cisco bao gồm các thành phần nào?
*   **Đáp án:** B. People, Data, Process, Things.
*   **Giải thích:** 4 trụ cột của IoE theo Cisco: Con người, Dữ liệu, Quy trình và Vạn vật.

**Câu 4:** Khi lập trình GPIO cho Raspberry Pi, thư viện Python nào thường được sử dụng?
*   **Đáp án:** D. RPi.GPIO (mặc định đi kèm trong HĐH Raspbian).
*   **Giải thích:** `RPi.GPIO` là thư viện tiêu chuẩn và phổ biến nhất để điều khiển chân GPIO trên Raspberry Pi bằng Python.

**Câu 5:** Đâu là một trong những nền tảng dịch vụ đám mây (Cloud Platforms) được liệt kê trong phần công nghệ IoT?
*   **Đáp án:** D. AWS IoT.
*   **Giải thích:** AWS IoT là nền tảng đám mây phổ biến của Amazon hỗ trợ kết nối và quản lý thiết bị IoT.

**Câu 6:** Thành phần nào được coi là quan trọng nhất trong các công nghệ phần cứng của IoT?
*   **Đáp án:** B. Các cảm biến (Sensors).
*   **Giải thích:** Cảm biến là thiết bị thu thập dữ liệu từ môi trường, là nguồn gốc của dữ liệu trong hệ thống IoT.

**Câu 7:** Trong phân loại nguy cơ bảo mật IoT, hành động "Disrupt" ám chỉ điều gì?
*   **Đáp án:** D. Phá vỡ hoặc làm gián đoạn tính sẵn sàng của các thiết bị và dịch vụ.
*   **Giải thích:** Disrupt (Làm gián đoạn) nhắm vào tính sẵn sàng (Availability), khiến hệ thống hoặc dịch vụ ngưng hoạt động.

**Câu 8:** Các công nghệ IoT chính được liệt kê trong Chương 1 bao gồm những gì?
*   **Đáp án:** C. Phần cứng, Truyền thông, Các giao thức, Phân tích dữ liệu, Nền tảng đám mây.
*   **Giải thích:** Đây là các khối công nghệ nền tảng cấu thành hệ sinh thái IoT.

**Câu 9:** Vấn đề I8 (Insufficient Security Configurability) nghĩa là gì?
*   **Đáp án:** B. Cấu hình bảo mật không an toàn hoặc không đầy đủ, không cho phép người dùng tùy chỉnh mức độ bảo mật.
*   **Giải thích:** Thiết bị thiếu các tùy chọn cấu hình bảo mật cần thiết hoặc cấu hình mặc định yếu kém.

**Câu 10:** Yêu cầu bảo mật Confidentiality (Tính bảo mật) đảm bảo điều gì?
*   **Đáp án:** A. Thông tin chỉ (có thể) được truy cập bởi những người được ủy quyền.
*   **Giải thích:** Confidentiality đảm bảo tính bí mật, ngăn chặn truy cập trái phép.

**Câu 11:** Trong 10 vấn đề mất an toàn bảo mật IoT (I1-I10), I2 (Insufficient Authentication/Authorization) nghĩa là gì?
*   **Đáp án:** C. Xác thực/Ủy quyền không đủ an toàn.
*   **Giải thích:** Hệ thống có cơ chế xác thực (đăng nhập) hoặc ủy quyền (phân quyền) yếu, dễ bị vượt qua.

## Trang 2

**Câu 12:** Khi giao diện Cloud (I6) được coi là không an toàn, điều đó dẫn đến nguy cơ nào?
*   **Đáp án:** C. Dễ bị tấn công vào các dịch vụ và dữ liệu được lưu trữ trên nền tảng Cloud.
*   **Giải thích:** Giao diện đám mây yếu kém là cửa ngõ để tấn công vào kho dữ liệu và dịch vụ backend.

**Câu 13:** Hệ thống IoT và các công nghệ (Chương 2) bao gồm những phần nội dung chính nào?
*   **Đáp án:** D. Kiến trúc phân tầng, Các giao thức, Phần cứng, Ứng dụng, Thách thức.
*   **Giải thích:** Câu trả lời bao quát đầy đủ nhất các khía cạnh của một hệ thống IoT tổng thể.

**Câu 14:** Giao thức truyền thông điệp MQTT hoạt động theo mô hình nào?
*   **Đáp án:** C. Publish/Subscribe.
*   **Giải thích:** MQTT sử dụng Broker để phân phối tin nhắn từ Publisher đến Subscriber, không kết nối trực tiếp (Peer-to-Peer) hay Client/Server truyền thống.

**Câu 15:** Để cấu hình một chân GPIO trên Raspberry Pi là đầu ra (Output), hàm nào sau đây được sử dụng?
*   **Đáp án:** A. GPIO.setup([pin], [GPIO.IN, GPIO.OUT]). (Chọn đáp án chứa GPIO.OUT) -> Chính xác là `GPIO.setup(pin, GPIO.OUT)`.
*   **Giải thích:** Hàm `setup` dùng để định nghĩa hướng (direction) cho chân GPIO.

**Câu 16:** Một thách thức bảo mật được nêu trong tài liệu, liên quan đến lịch sử phát triển IOT là gì?
*   **Đáp án:** B. Thiết kế mạng truyền thông riêng, sau đó chuyển sang Internet gây rủi ro.
*   **Giải thích:** Các giao thức OT cũ được thiết kế cho mạng kín, khi tích hợp vào Internet (IT) sẽ lộ ra nhiều lỗ hổng chưa được vá.

**Câu 17:** "Tiến hóa của IoT" mô tả chuyển đổi từ hình thức ban đầu nào sang Internet of Things?
*   **Đáp án:** C. Internet of People.
*   **Giải thích:** Sự phát triển đi từ kết nối nội dung (Web) -> kết nối con người (Social/IoP) -> kết nối vạn vật (IoT).

**Câu 18:** Tốc độ dữ liệu tối đa của GSM?
*   **Đáp án:** B. 9.6 kbps.
*   **Giải thích:** Công nghệ GSM (2G ban đầu) hỗ trợ truyền dữ liệu CS với tốc độ khoảng 9.6 kbps.

**Câu 19:** Phương pháp nào để đọc trạng thái nút bấm trên Raspberry Pi, tránh việc chương trình phải liên tục kiểm tra trạng thái chân vào?
*   **Đáp án:** A. Interrupt/event-detect.
*   **Giải thích:** Sử dụng ngắt (interrupt) giúp tối ưu hiệu năng so với Polling (hỏi vòng liên tục).

**Câu 20:** Fake Control Server là dạng tấn công gì?
*   **Đáp án:** D. Giả mạo máy chủ điều khiển.
*   **Giải thích:** Attacker dựng một server giả để lừa thiết bị kết nối và nhận lệnh độc hại (Spoofing).

**Câu 21:** Integrity đảm bảo:
*   **Đáp án:** D. Dữ liệu không bị sửa đổi trái phép.
*   **Giải thích:** Tính toàn vẹn đảm bảo thông tin đến nơi nhận y nguyên như khi gửi đi.

**Câu 22:** Giao thức thường sử dụng tầng ứng dụng IOT?
*   **Đáp án:** B. MQTT.
*   **Giải thích:** Ethernet, ZigBee, TCP/IP nằm ở các tầng dưới (Network Access, Transport), MQTT nằm ở tầng Ứng dụng (Application).

**Câu 23:** I5 Privacy Concerns là vấn đề gì?
*   **Đáp án:** C. Quyền riêng tư truy cập dữ liệu cá nhân.
*   **Giải thích:** Lo ngại về việc dữ liệu cá nhân (thói quen, sức khỏe, vị trí) bị thu thập trái phép.

**Câu 24:** ESP32 trong hệ thống thủy canh Chương 3 thực hiện nhiệm vụ?
*   **Đáp án:** B. Thu thập dữ liệu & điều khiển thiết bị.
*   **Giải thích:** Vi điều khiển ESP32 đọc cảm biến và đóng ngắt rơ-le (máy bơm/đèn) theo logic.

**Câu 25:** Định nghĩa cơ bản về IoT?
*   **Đáp án:** B. Mạng vật thể có định danh rõ ràng, nhưng với phần mềm thông minh, cảm biến và khả năng kết nối Internet phổ biến.
*   **Giải thích:** Định nghĩa bao gồm các từ khóa: Định danh, Cảm biến, Kết nối Internet.

**Câu 26:** Arduino Uno dùng vi điều khiển?
*   **Đáp án:** C. ATmega 8 bit. (Cụ thể là ATmega328P).
*   **Giải thích:** Raspberry Pi dùng ARM 32/64 bit, ESP32 dùng Xtensa 32 bit, Arduino Uno dùng AVR 8 bit.

## Trang 3

**Câu 27:** Thành phần cơ bản cấu thành IoT?
*   **Đáp án:** B. Sensors, Identifiers, Software, Internet.
*   **Giải thích:** 4 thành phần cốt lõi: Cảm biến, Định danh, Phần mềm, Kết nối.

**Câu 28:** Decorator tạo route xử lý trong Flask?
*   **Đáp án:** D. @app.route().
*   **Giải thích:** Cú pháp chuẩn của Flask để map URL.

**Câu 29:** Ví dụ thiết bị Wearables?
*   **Đáp án:** A. Mũ bảo hiểm, kính, đồng hồ, vòng tay, nhẫn.
*   **Giải thích:** Các thiết bị đeo trên người.

**Câu 30:** Chương Lập trình IoT bao gồm các nội dung chính nào?
*   **Đáp án:** D. Lập trình Arduino/ESP32/RPi + Dịch vụ Cloud IoT + Lập trình hệ thống IoT.
*   **Giải thích:** Bao gồm cả lập trình nhedung (firmware) và lập trình hệ thống/kết nối.

**Câu 31:** Để khởi tạo tín hiệu PWM ("Analog") trên Raspberry Pi, hàm nào sau đây được sử dụng để thiết lập tần số?
*   **Đáp án:** C. GPIO.PWM([pin], [frequency]).
*   **Giải thích:** Hàm khởi tạo đối tượng PWM với tham số chân và tần số.

**Câu 32:** Dạng tấn công "Inject bad configuration/firmware" là gì?
*   **Đáp án:** A. Tiêm cấu hình/firmware độc hại.
*   **Giải thích:** Thay đổi cài đặt hoặc nạp firmware giả mạo để chiếm quyền kiểm soát.

**Câu 33:** RabbitMQ dùng giao thức?
*   **Đáp án:** B. AMQP.
*   **Giải thích:** Advanced Message Queuing Protocol là giao thức chính của RabbitMQ.

**Câu 34:** Vấn đề I10 (Poor Physical Security) nói về?
*   **Đáp án:** A. Thiếu bảo mật tầng vật lý.
*   **Giải thích:** Thiết bị dễ bị tháo gỡ, trích xuất dữ liệu trực tiếp từ cổng debug/chip nhớ.

**Câu 35:** Khi chạy Web Server bằng Flask trên Raspberry Pi, tham số host='0.0.0.0' trong lệnh app.run() có nghĩa gì?
*   **Đáp án:** D. Truy cập được từ mọi thiết bị trong LAN.
*   **Giải thích:** Lắng nghe trên tất cả các IP interfaces có sẵn.

**Câu 36:** Bluetooth hoạt động ở tần số?
*   **Đáp án:** B. 2.4 GHz.
*   **Giải thích:** Bluetooth sử dụng băng tần ISM 2.4GHz.

**Câu 37:** Theo tài liệu, khái niệm "Things" trong IoT bao gồm những gì?
*   **Đáp án:** A. Mọi thứ: thiết bị, con người, động vật, cây, xe...
*   **Giải thích:** Bất kỳ thực thể nào có thể được gán định danh và truyền dữ liệu.

**Câu 38:** Nền tảng dịch vụ đám mây IoT nào sau đây được liệt kê trong Chương 2?
*   **Đáp án:** A. AWS IoT.
*   **Giải thích:** (Câu hỏi lặp lại ý của Câu 5).

**Câu 39:** Yêu cầu bảo mật Availability đảm bảo?
*   **Đáp án:** B. Các dịch vụ và tài nguyên của hệ thống sẵn sàng.
*   **Giải thích:** Đảm bảo người dùng hợp lệ luôn truy cập được dịch vụ khi cần.

**Câu 40:** Khi lập trình Web Server trên Raspberry Pi để điều khiển GPIO qua Internet, framework Python nào được sử dụng để xây dựng Pi thành một Local Web Server?
*   **Đáp án:** C. Flask Microframework.
*   **Giải thích:** Flask nhẹ và phù hợp cho các ứng dụng IoT nhúng trên Pi.

**Câu 41:** Yêu cầu bảo mật Authenticity đảm bảo?
*   **Đáp án:** D. Xác minh danh tính người dùng, dịch vụ.
*   **Giải thích:** Xác thực đúng nguồn gốc/danh tính của đối tượng tham gia giao tiếp.

**Câu 42:** Trong thư viện RPi.GPIO, để thiết lập giá trị đầu ra kỹ thuật số (Digital Output) cho một chân, người ta sử dụng hàm nào?
*   **Đáp án:** A. GPIO.output([pin], [GPIO.LOW, GPIO.HIGH]).
*   **Giải thích:** Cú pháp: `GPIO.output(pin, value)`. (Lưu ý: trong đề hình ảnh đáp án A có thể bị in thiếu hoặc đây là ký hiệu rút gọn của đáp án đúng, chọn đáp án có chứa logic Output pin + value).

## Trang 4

**Câu 43:** Dạng tấn công nào liên quan đến việc sử dụng các công cụ để "Sniff data on private network"?
*   **Đáp án:** B. Nghe lén dữ liệu.
*   **Giải thích:** Sniffing là hành vi bắt gói tin để đọc trộm thông tin.

**Câu 44:** Vấn đề I3 (Insecure Network Service) nói về?
*   **Đáp án:** D. Dịch vụ mạng không an toàn, ví dụ như Telnet, FTP không được bảo vệ.
*   **Giải thích:** Các dịch vụ chạy trên thiết bị (SSH, HTTP, Telnet...) có lỗ hổng hoặc cấu hình yếu.

**Câu 45:** MQTT QoS đảm bảo phía nhận chỉ nhận được dữ liệu đúng 1 lần và quá trình này phải trải qua 4 bước bắt tay?
*   **Đáp án:** D. QoS2.
*   **Giải thích:** QoS 2 (Exactly once) là cấp độ tin cậy cao nhất, chậm nhất do quy trình bắt tay 4 bước.

**Câu 46:** Giao thức truyền thông KHÔNG PHẢI là giao thức truyền thông tầng ứng dụng?
*   **Đáp án:** B. TCP/UDP.
*   **Giải thích:** TCP và UDP thuộc tầng Giao vận (Transport Layer). HTTP, MQTT, CoAP thuộc tầng Ứng dụng.

**Câu 47:** ESP32 chạy hệ điều hành nào?
*   **Đáp án:** D. FreeRTOS.
*   **Giải thích:** Hệ điều hành thời gian thực phổ biến cho dòng chip ESP32.

**Câu 48:** Trong ví dụ về ứng dụng sử dụng HTTP Smart Locker, thiết bị có vai trò điều khiển là?
*   **Đáp án:** C. ATmega2560 (hoặc Vi điều khiển trung tâm).
*   **Giải thích:** MCU (Arduino Mega/ATmega2560) chịu trách nhiệm nhận lệnh và điều khiển khóa/màn hình.

**Câu 49:** Thách thức chung lớn nhất của IoT?
*   **Đáp án:** B. Privacy & Security.
*   **Giải thích:** Bảo mật và quyền riêng tư là rào cản lớn nhất.

**Câu 50:** Lĩnh vực áp dụng IoT nhanh nhất với nhiều cảm biến để theo dõi bệnh nhân?
*   **Đáp án:** B. Healthcare.
*   **Giải thích:** Y tế thông minh (IoMT).

**Câu 51:** Công nghệ IoT có tần số hoạt động 13.56 MHz?
*   **Đáp án:** C. NFC.
*   **Giải thích:** Near Field Communication hoạt động ở tần số này (HF).

**Câu 52:** Vấn đề I7 (Insecure Mobile Interface) liên quan?
*   **Đáp án:** D. Giao diện Mobile app.
*   **Giải thích:** Lỗ hổng trong ứng dụng di động điều khiển thiết bị IoT.

**Câu 53:** Hàm `loop()` trong Arduino dùng để?
*   **Đáp án:** B. Chạy lặp sau khi setup.
*   **Giải thích:** Chứa mã lệnh chính được thực thi lặp đi lặp lại vô hạn.

**Câu 54:** Vấn đề I9 (Insecure Software/Firmware) là?
*   **Đáp án:** B. Software/Firmware chứa lỗ hổng. (Hoặc "Phần mềm/Firmware không an toàn").
*   **Giải thích:** Phần mềm không được cập nhật hoặc chứa lỗi bảo mật.

**Câu 55:** Hai hàm chính của Arduino?
*   **Đáp án:** A. setup() & loop().
*   **Giải thích:** Cấu trúc sketch cơ bản của Arduino.

**Câu 56:** Vấn đề I1 (Insecure Web Interface) là?
*   **Đáp án:** B. Web interface insecure. (Giao diện web không an toàn).
*   **Giải thích:** Lỗ hổng trên trang web quản lý thiết bị (XSS, Injection...).

**Câu 57:** Nguy cơ bảo mật "Capture" là?
*   **Đáp án:** A. Đánh cắp/trộm dữ liệu.
*   **Giải thích:** Capture IoT nodes hoặc Capture data traffic.

**Câu 58:** Một thách thức cho IoT?
*   **Đáp án:** B. Privacy & security.
*   **Giải thích:** (Lặp lại ý câu 49).

**Câu 59:** Hệ thống MQTT gồm?
*   **Đáp án:** C. Broker - Clients. (Hoặc Publisher - Subscriber - Broker).
*   **Giải thích:** Trong các đáp án (A. Gateway-Cloud, B. Pub-Sub, C. Broker-Clients, D. Sensors-Actuators), Broker và Clients là cách mô tả kiến trúc triển khai chính xác nhất. Clients bao gồm cả Pub và Sub.

**Câu 60:** Ví dụ task giao tiếp MQTT của ESP32 với server là?
*   **Đáp án:** D. Publish Sensor_Data.
*   **Giải thích:** Gửi dữ liệu cảm biến lên server thông qua MQTT Publish.
