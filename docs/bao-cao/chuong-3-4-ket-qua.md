# Báo cáo Chương 3 (3.5 – 3.7) và Chương 4: Kết quả, Đánh giá & Kết luận

- **Sinh viên thực hiện:** Trần Thành Đạt – `2380600469`
- **Đề tài:** Remote Desktop Access (Java TCP Socket) – Nhóm 02 (`26-27-HK1B-T5-CA34-23DTHE2`)
- **Phạm vi:** Mục 3.5 – 3.7 của Chương 3, toàn bộ Chương 4 và dàn ý Slide trang 10 – 14 (theo Issue #9).

---

## Chương 3 (tiếp theo): Kiểm thử và Kết quả thực nghiệm

### 3.5. Kết quả thực nghiệm và đo đạc hiệu năng

Để đánh giá hiệu quả truyền tải khung hình giữa hai phương pháp nén GZIP (không mất dữ liệu) và JPEG (có mất dữ liệu ở các mức chất lượng 50, 75, 90), nhóm đo trên hai kịch bản: **(1) màn hình văn bản** và **(2) phát video toàn màn hình**.

**Môi trường và cấu hình đo (đo trên máy Quân):**
- Máy đo: máy tính xách tay của Nguyễn Toàn Quân (`2380601834`) – Windows 64 bit, OpenJDK 21.
- Màn hình `1920 × 1080`, Windows phóng to 125% nên Java nhìn thấy `1536 × 864`; khung hình thô `TYPE_3BYTE_BGR` nặng `3.98 MB`.
- Tốc độ khung hình mục tiêu (`fps`): `15 FPS`, mỗi cấu hình đo `10` giây.
- Lệnh chạy đo: `java -cp out rda.tools.Benchmark 10 15`.
- Cơ chế đo: nén trước 5 khung hình mẫu để JVM làm nóng, đo tỷ lệ nén và thời gian nén trung bình, sau đó chạy một phiên `RemoteServer` – `RemoteClient` thật qua `127.0.0.1` để đếm FPS nhận được.
- Lưu lượng payload ước tính (Mbit/s) = FPS thực nhận × kích thước payload nén trung bình (byte/khung) × 8 / 1.000.000. Đây là giá trị ước tính từ các mẫu nén, không phải tổng byte nhận được trong phiên hay thông lượng đo trên LAN; chưa gồm overhead giao thức TCP/IP và tầng liên kết.

**Bảng 3.5a. Kết quả đo với màn hình văn bản (đo trên máy Quân):**

| Cấu hình | Tỷ lệ nén (lần) | Thời gian nén (ms) | FPS đo được (loopback) | Lưu lượng payload ước tính (Mbit/s) |
|---|---:|---:|---:|---:|
| GZIP (`BEST_SPEED`) | 32.35 | 8.7 | 13.1 | 12.90 |
| JPEG 50 | 99.40 | 47.4 | 7.7 | 2.46 |
| JPEG 75 | 83.12 | 42.3 | 12.1 | 4.64 |
| JPEG 90 | 65.66 | 18.7 | 14.3 | 6.93 |

**Bảng 3.5b. Kết quả đo khi phát video toàn màn hình (đo trên máy Quân):**

| Cấu hình | Tỷ lệ nén (lần) | Thời gian nén (ms) | FPS đo được (loopback) | Lưu lượng payload ước tính (Mbit/s) |
|---|---:|---:|---:|---:|
| GZIP (`BEST_SPEED`) | 6.54 | 46.1 | 6.5 | 31.64 |
| JPEG 50 | 38.68 | 55.6 | 8.0 | 6.58 |
| JPEG 75 | 27.87 | 57.2 | 7.9 | 9.03 |
| JPEG 90 | 18.37 | 68.7 | 7.5 | 12.99 |

**Nhận xét từ số liệu đo:**
1. **Màn hình văn bản:** `GZIP` nén nhanh nhất (`8.7 ms`) và giữ nguyên từng điểm ảnh, nhưng dung lượng lớn hơn cả ba mức `JPEG` (`12.90 Mbit/s` so với `2.46 – 6.93 Mbit/s`). Mức này vẫn vừa sức một mạng LAN thông thường.
2. **Phát video:** `GZIP` giảm từ `32.35` lần xuống `6.54` lần vì các điểm ảnh kề nhau thay đổi liên tục, cần tới `31.64 Mbit/s`. `JPEG 50` chỉ cần `6.58 Mbit/s`, nhẹ hơn gần 5 lần.
3. **Không cấu hình nào đạt 15 FPS.** Phép đo chạy trong một máy nên mạng không phải nguyên nhân. Với `JPEG 50` khi phát video, riêng việc nén đã mất `55.6 ms` trong khi một nhịp ở 15 FPS chỉ dài khoảng `66 ms`, mà việc chụp màn hình lại nằm chung một luồng với việc nén.
4. **Lưu ý:** mỗi cấu hình chỉ đo một lần. Ở màn hình văn bản, `JPEG 50` nén lâu hơn `JPEG 90` là điều bất thường, có thể do lúc đó máy đang bận việc khác, nên cột thời gian chỉ mang tính tham khảo.
5. **Khuyến nghị:** dùng `GZIP` khi đọc văn bản, mã nguồn trong LAN; dùng `JPEG 50 – 75` khi có video hoặc mạng yếu.

**Phạm vi kiểm chứng:** Bảng 3.5a – 3.5b chỉ phản ánh phép đo trên một máy. Nhóm chưa đo giữa hai máy trong LAN, nên chưa kết luận về thông lượng hay nghẽn mạng thực tế.

---

### 3.6. Kết quả kiểm thử hệ thống

Hệ thống được kiểm thử tự động thông qua lớp `rda.TestAll` (chạy ở chế độ headless, không cần màn hình đồ họa thật) kết hợp kiểm thử các tình huống vận hành thực tế trên `RemoteServer`, `RemoteClient` và giao diện `ViewerFrame`.

**Lệnh chạy kiểm thử tự động:**
```bash
java -Dfile.encoding=UTF-8 -Dstdout.encoding=UTF-8 -Djava.awt.headless=true -cp out rda.TestAll
```

**Bảng 3.6. Tổng hợp 17 kịch bản kiểm thử tự động (`TestAll`):**

| STT | Nhóm kiểm thử | Nội dung kiểm tra | Kết quả |
|---:|---|---|---|
| 1 – 5 | Đóng gói giao thức (`MessageCodec`) | Ghi và đọc khôi phục đúng 5 loại thông điệp: `HELLO`, `FRAME`, `MOUSE`, `KEY`, `BYE` | PASS (5/5) |
| 6 | Kiểm tra biên kích thước | Từ chối thông điệp có độ dài payload vượt `MAX_PAYLOAD` (`32 MB`), ném `IOException` đúng thiết kế | PASS |
| 7 – 9 | Nén GZIP (`FrameEncoder`) | Giữ đúng kích thước `200×120`, khôi phục chính xác 100% giá trị từng điểm ảnh, dung lượng nhỏ hơn ảnh thô | PASS (3/3) |
| 10 – 11 | Nén JPEG (`FrameEncoder`) | Giữ đúng kích thước `200×120`, chất lượng `90` cho sai số trung bình mỗi kênh màu `4.11` (nhỏ hơn ngưỡng `10`) | PASS (2/2) |
| 12 – 17 | Phiên tích hợp Client – Server | Mở phiên qua socket `127.0.0.1`: nhận đủ tối thiểu 5 khung hình kích thước `160×90`, Server nhận đủ 3 sự kiện chuột/phím (`MOVE`, `PRESS`, `KEY`) đúng thứ tự và tọa độ, đóng phiên sạch sau khi Client gửi `BYE` | PASS (6/6) |

**Kết quả kiểm thử tự động:** Toàn bộ **17/17** kiểm thử tự động đều đạt (`PASS`).

**Kiểm thử giao diện và các lỗi biên phát hiện trong thực tế:**
- Giao diện `ViewerFrame` hiển thị khung hình co giãn giữ đúng tỷ lệ, quy đổi tọa độ chuột về đúng hệ tọa độ gốc của Server và giới hạn trong vùng hiển thị (`clamp`).
- **Lỗi biên 1 – Client kết nối nhưng không gửi `HELLO` làm Server treo:** Trong `RemoteServer.session()`, lệnh `MessageCodec.read(in)` đọc thông điệp `HELLO` đầu tiên không đặt timeout cho socket (`socket.setSoTimeout`). Nếu một Client mở kết nối TCP nhưng không gửi `HELLO` và giữ kết nối mở, luồng đọc sẽ bị chặn vô hạn khiến Server treo và không thể phục vụ Client khác.
- **Lỗi biên 2 – Hộp thoại mất kết nối hiển thị lý do `"null"`:** Khi Server dừng hoặc đóng kết nối đột ngột, `DataInputStream.readByte()` trong `RemoteClient.readLoop()` ném `EOFException` với `e.getMessage()` trả về `null`. Do không kiểm tra giá trị `null`, `ViewerFrame.onDisconnected(reason)` đang hiển thị hộp thoại `"Mất kết nối tới Server:\nnull"` và tiêu đề `"Remote Desktop – đã ngắt kết nối: null"`.

---

### 3.7. Đánh giá và nhận xét

**Ưu điểm đạt được:**
- **Cài đặt gọn nhẹ, không phụ thuộc thư viện ngoài:** Chỉ dùng Java chuẩn (JDK 17+ với `java.net.Socket`, `java.awt.Robot`, `javax.swing`, `javax.imageio`, `java.util.zip`), dễ biên dịch và chạy đa nền tảng.
- **Giảm độ trễ hiển thị khi mạng chậm:** `RemoteServer` tách phiên làm việc thành 3 luồng độc lập (`producer`, `sender`, `reader`) và dùng hàng đợi giới hạn 2 phần tử (`ArrayBlockingQueue<>(2)`). Khi mạng nghẽn, khung hình cũ được loại bỏ để luôn gửi trạng thái mới nhất thay vì bị dồn trễ.
- **Tối ưu phản hồi điều khiển:** Bật `setTcpNoDelay(true)` ở cả Client và Server giúp sự kiện chuột, bàn phím (kích thước nhỏ) được gửi ngay mà không bị trễ bởi thuật toán Nagle.
- **An toàn bộ nhớ ở tầng giao thức:** `MessageCodec` kiểm tra `MAX_PAYLOAD = 32 MB` trước khi cấp phát mảng byte, tránh lỗi hết bộ nhớ khi luồng dữ liệu bị lỗi.

**Hạn chế còn tồn tại:**
- Benchmark hiện trình bày FPS qua loopback và lưu lượng payload ước tính; chưa có bằng chứng đo hiệu năng trên hai máy trong LAN trong báo cáo này.
- Đường truyền TCP chưa được mã hóa (chưa có TLS) và chưa có cơ chế xác thực mật khẩu/token, do đó chỉ phù hợp sử dụng trong mạng LAN nội bộ tin cậy.
- Mỗi tiến trình Server chỉ phục vụ tuần tự một Client tại một thời điểm (`serveOne`) và chưa đặt `SO_TIMEOUT` khi chờ `HELLO`, nên dễ bị treo nếu Client kết nối rồi im lặng.
- Chưa xử lý chuỗi thông báo thân thiện khi gặp `EOFException` (`getMessage() == null`) trên hộp thoại ngắt kết nối của Client.
- Chưa hỗ trợ con lăn chuột (scroll), truyền âm thanh, chia sẻ clipboard và truyền tệp tin.
- Sự kiện bàn phím dùng mã `VK` của Java nên yêu cầu bố cục bàn phím giữa hai máy tương đồng; đồng thời `java.awt.Robot` bị hệ điều hành chặn khi thao tác lên các cửa sổ bảo mật (ví dụ hộp thoại UAC trên Windows).
- Mới chỉ hỗ trợ chụp màn hình chính, chưa chọn được màn hình phụ trong thiết lập đa màn hình.

---

## Chương 4: Kết luận và Hướng phát triển

### 4.1. Kết luận

Đồ án đã xây dựng ứng dụng **Remote Desktop Access** theo mô hình Client – Server bằng ngôn ngữ Java và TCP Socket. Các chức năng chính đã được hiện thực hóa và kiểm thử trên môi trường nội bộ; đo hiệu năng hai máy trong LAN vẫn cần được bổ sung:
- Thiết kế và cài đặt giao thức nhị phân gọn nhẹ gồm 5 loại thông điệp (`HELLO`, `FRAME`, `MOUSE`, `KEY`, `BYE`) có kiểm soát phiên bản và giới hạn kích thước.
- Hiện thực hóa hai chế độ nén khung hình (`GZIP` không mất dữ liệu và `JPEG` tùy chỉnh chất lượng) giúp giảm mạnh dung lượng truyền tải so với ảnh BGR thô `3.98 MB`, đồng thời ghi nhận sự khác biệt giữa nội dung văn bản và video qua benchmark loopback.
- Xây dựng Server đa luồng chống dồn khung hình và Client giao diện Swing cho phép quan sát màn hình theo thời gian thực cũng như điều khiển chuột, bàn phím từ xa.
- Hoàn thiện bộ 17 kiểm thử tự động (`TestAll`), công cụ đo hiệu năng (`Benchmark`) và chỉ ra rõ các lỗi biên cần khắc phục (`HELLO` timeout và thông báo `null` khi đứt kết nối).

Qua quá trình thực hiện, nhóm nắm vững hơn cách tổ chức giao thức trên TCP stream, xử lý đa luồng đồng bộ giữa chụp – nén – gửi – nhận sự kiện, cũng như sự đánh đổi giữa chất lượng hình ảnh, thời gian xử lý CPU và băng thông mạng.

### 4.2. Hướng phát triển

Trong các phiên bản tiếp theo, hệ thống có thể được mở rộng theo các hướng sau:
1. **Khắc phục lỗi biên và tăng độ ổn định:** Đặt `socket.setSoTimeout` khi chờ gói `HELLO` để tránh treo Server; chuẩn hóa thông báo lỗi khi `IOException.getMessage() == null` trên `RemoteClient`.
2. **Bảo mật và xác thực:** Bọc kết nối TCP bằng `SSLSocket` / TLS để mã hóa toàn bộ khung hình và thao tác phím, bổ sung bước xác thực bằng mã PIN hoặc tài khoản ngay sau thông điệp `HELLO`.
3. **Tối ưu truyền tải khung hình:** Thay vì gửi toàn bộ màn hình ở mỗi chu kỳ, chia màn hình thành các ô lưới (tiles) và chỉ nén, gửi những vùng có điểm ảnh thay đổi (dirty rectangles), giúp giảm mạnh băng thông và tăng FPS.
4. **Mở rộng tính năng điều khiển và tiện ích:** Bổ sung sự kiện cuộn chuột (`MOUSE_WHEEL`), đồng bộ clipboard, truyền tệp tin giữa hai máy, cho phép chọn màn hình khi máy Server dùng nhiều màn hình và hỗ trợ nhiều Client kết nối đồng thời.

---

## Dàn ý Slide trang 10 – 14 (tham chiếu cho bài thuyết trình)

- **Trang 10 – Môi trường & Kịch bản kiểm thử:** Giới thiệu JDK, `TestAll` (17 test case headless) và 2 kịch bản `Benchmark` (màn hình văn bản và phát video) với 4 cấu hình (`GZIP`, `JPEG 50/75/90`). FPS đo trên cùng máy qua TCP loopback `127.0.0.1`; lưu lượng payload ước tính = FPS × byte nén trung bình × 8 / 1.000.000.
- **Trang 11 – Kết quả đo hiệu năng:** Trình bày Bảng 3.5a và 3.5b (đo trên máy Quân). Văn bản: GZIP `32.35x / 8.7 ms / 12.90 Mbit/s`, chữ giữ nét. Video: GZIP còn `6.54x / 31.64 Mbit/s`, JPEG 50 – 75 đạt `38.68x – 27.87x / 6.58 – 9.03 Mbit/s`. Máy thật đạt `6.5 – 14.3 FPS`. Các giá trị Mbit/s là ước tính, không phải thông lượng LAN.
- **Trang 12 – Kết quả kiểm thử chức năng & lỗi biên:** Trình bày 17/17 PASS của `TestAll` và 2 lỗi biên phát hiện khi test thực tế (treo Server khi thiếu `HELLO`, hộp thoại ngắt kết nối hiện `"null"`).
- **Trang 13 – Đánh giá ưu điểm & hạn chế:** Nêu các điểm mạnh về kiến trúc 3 luồng, hàng đợi 2 khung hình, `TCP_NODELAY` và các hạn chế thực tế (chưa mã hóa TLS, 1 Client/lần, UAC, chưa có dữ liệu đo hiệu năng hai máy trong LAN).
- **Trang 14 – Kết luận & Hướng phát triển:** Tổng kết các chức năng đã hiện thực hóa, phạm vi kiểm thử hiện tại và 4 hướng nâng cấp chính (xử lý timeout/`null`, TLS + xác thực, dirty rectangles, mở rộng tiện ích & đa Client).
