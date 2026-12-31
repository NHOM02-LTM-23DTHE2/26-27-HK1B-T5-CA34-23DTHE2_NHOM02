# Báo cáo Chương 3 (3.5 – 3.7) và Chương 4: Kết quả, Đánh giá & Kết luận

- **Sinh viên thực hiện:** Trần Thành Đạt – `2380600469`
- **Đề tài:** Remote Desktop Access (Java TCP Socket) – Nhóm 02 (`26-27-HK1B-T5-CA34-23DTHE2`)
- **Phạm vi:** Mục 3.5 – 3.7 của Chương 3, toàn bộ Chương 4 và dàn ý Slide trang 10 – 14 (theo Issue #9).

---

## Chương 3 (tiếp theo): Kiểm thử và Kết quả thực nghiệm

### 3.5. Kết quả thực nghiệm và đo đạc hiệu năng

Để đánh giá hiệu quả truyền tải khung hình giữa hai phương pháp nén GZIP (không mất dữ liệu) và JPEG (có mất dữ liệu ở các mức chất lượng 50, 75, 90), nhóm sử dụng công cụ `rda.tools.Benchmark` có sẵn trong dự án.

**Môi trường và cấu hình đo:**
- Hệ điều hành: Windows, chạy trên JDK `22.0.1`.
- Độ phân giải màn hình chụp thực tế: `1707 × 1067` (khung hình thô `TYPE_3BYTE_BGR` có kích thước `5.46 MB`).
- Tốc độ khung hình mục tiêu (`fps`): `15 FPS`.
- Lệnh chạy đo:
  ```bash
  java -Dfile.encoding=UTF-8 -Dstdout.encoding=UTF-8 -cp out rda.tools.Benchmark 5 15
  ```
- Cơ chế đo: hệ thống lấy 5 mẫu khung hình thật để khởi động JIT và tính kích thước nén trung bình, thời gian nén trung bình; sau đó mở phiên `RemoteServer` – `RemoteClient` qua TCP socket (`127.0.0.1`) để đo FPS thực tế nhận được và suy ra băng thông tiêu thụ.

**Bảng 3.5. Kết quả đo tỷ lệ nén, thời gian nén, FPS và băng thông:**

| Cấu hình | Tỷ lệ nén (lần) | Thời gian nén (ms) | FPS đo được | Băng thông (Mbit/s) |
|---|---:|---:|---:|---:|
| GZIP (`BEST_SPEED`) | 228.86 | 15.8 | 14.0 | 2.67 |
| JPEG 50 | 186.47 | 38.1 | 10.6 | 2.48 |
| JPEG 75 | 186.47 | 38.0 | 10.8 | 2.53 |
| JPEG 90 | 186.47 | 37.9 | 10.6 | 2.48 |

**Nhận xét từ số liệu đo:**
1. **Về thời gian nén và FPS:** `GZIP` sử dụng `Deflater.BEST_SPEED` trên luồng byte BGR thô chỉ mất trung bình `15.8 ms/khung`, nhờ đó đạt `14.0 FPS` (gần sát mức mục tiêu `15 FPS`). Trong khi đó `ImageIO` JPEG mất khoảng `37.9 – 38.1 ms/khung` (chưa tính thời gian chụp `Robot.createScreenCapture`), nên tốc độ thực tế giảm còn `10.6 – 10.8 FPS`.
2. **Về tỷ lệ nén và băng thông:** Với nội dung màn hình giao diện làm việc có nhiều vùng màu phẳng/đồng nhất, GZIP nén rất tốt (`228.86` lần, băng thông `2.67 Mbit/s`) mà vẫn giữ nguyên vẹn từng điểm ảnh. JPEG giữ băng thông ở mức `2.48 – 2.53 Mbit/s`.
3. **Lưu ý thực nghiệm:** Số liệu trên được đo qua giao diện `loopback` trên cùng một máy nên chưa phản ánh độ trễ truyền dẫn của hạ tầng mạng. Khi triển khai thực tế trên hai máy trong cùng mạng LAN (đặc biệt với màn hình có nhiều ảnh phức tạp hoặc video chuyển động liên tục), JPEG ở mức chất lượng `70 – 75` thường ổn định băng thông hơn so với GZIP.

---

### 3.6. Kết quả kiểm thử hệ thống

Hệ thống được kiểm thử tự động thông qua lớp `rda.TestAll` (chạy ở chế độ headless, không cần màn hình đồ họa thật) kết hợp kiểm thử giao diện trực tiếp.

**Lệnh chạy kiểm thử:**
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

**Kết quả chung:** Toàn bộ **17/17** kiểm thử tự động đều đạt (`PASS`), không phát sinh lỗi đóng gói, lỗi rò rỉ luồng hay treo phiên khi ngắt kết nối.

Ngoài ra, khi kiểm tra giao diện `ViewerFrame`, ảnh màn hình Server được co giãn giữ đúng tỷ lệ khung hình, tọa độ chuột trên Client được quy đổi về đúng hệ tọa độ gốc của Server và giới hạn trong vùng hiển thị (`clamp`), đồng thời hộp thoại cảnh báo ngắt kết nối hiển thị kịp thời khi Server dừng.

---

### 3.7. Đánh giá và nhận xét

**Ưu điểm đạt được:**
- **Cài đặt gọn nhẹ, không phụ thuộc thư viện ngoài:** Chỉ dùng Java chuẩn (JDK 17+ với `java.net.Socket`, `java.awt.Robot`, `javax.swing`, `javax.imageio`, `java.util.zip`), dễ biên dịch và chạy đa nền tảng.
- **Giảm độ trễ hiển thị khi mạng chậm:** `RemoteServer` tách phiên làm việc thành 3 luồng độc lập (`producer`, `sender`, `reader`) và dùng hàng đợi giới hạn 2 phần tử (`ArrayBlockingQueue<>(2)`). Khi mạng nghẽn, khung hình cũ được loại bỏ để luôn gửi trạng thái mới nhất thay vì bị dồn trễ.
- **Tối ưu phản hồi điều khiển:** Bật `setTcpNoDelay(true)` ở cả Client và Server giúp sự kiện chuột, bàn phím (kích thước nhỏ) được gửi ngay mà không bị trễ bởi thuật toán Nagle.
- **An toàn bộ nhớ ở tầng giao thức:** `MessageCodec` kiểm tra `MAX_PAYLOAD = 32 MB` trước khi cấp phát mảng byte, tránh lỗi hết bộ nhớ khi luồng dữ liệu bị lỗi.

**Hạn chế còn tồn tại:**
- Đường truyền TCP chưa được mã hóa (chưa có TLS) và chưa có cơ chế xác thực mật khẩu/token, do đó chỉ phù hợp sử dụng trong mạng LAN nội bộ tin cậy.
- Mỗi tiến trình Server chỉ phục vụ tuần tự một Client tại một thời điểm (`serveOne`).
- Chưa hỗ trợ con lăn chuột (scroll), truyền âm thanh, chia sẻ clipboard và truyền tệp tin.
- Sự kiện bàn phím dùng mã `VK` của Java nên yêu cầu bố cục bàn phím giữa hai máy tương đồng; đồng thời `java.awt.Robot` bị hệ điều hành chặn khi thao tác lên các cửa sổ bảo mật (ví dụ hộp thoại UAC trên Windows).
- Mới chỉ hỗ trợ chụp màn hình chính, chưa chọn được màn hình phụ trong thiết lập đa màn hình.

---

## Chương 4: Kết luận và Hướng phát triển

### 4.1. Kết luận

Đồ án đã xây dựng hoàn chỉnh ứng dụng **Remote Desktop Access** theo mô hình Client – Server bằng ngôn ngữ Java và TCP Socket. Các mục tiêu đề ra đều đã được hiện thực hóa và kiểm chứng:
- Thiết kế và cài đặt giao thức nhị phân gọn nhẹ gồm 5 loại thông điệp (`HELLO`, `FRAME`, `MOUSE`, `KEY`, `BYE`) có kiểm soát phiên bản và giới hạn kích thước.
- Hiện thực hóa hai chế độ nén khung hình (`GZIP` không mất dữ liệu và `JPEG` tùy chỉnh chất lượng) giúp giảm mạnh dung lượng truyền tải so với ảnh BGR thô `5.46 MB`.
- Xây dựng Server đa luồng chống dồn khung hình và Client giao diện Swing cho phép quan sát màn hình theo thời gian thực cũng như điều khiển chuột, bàn phím từ xa.
- Hoàn thiện bộ 17 kiểm thử tự động (`TestAll`) và công cụ đo hiệu năng (`Benchmark`) phục vụ đánh giá định lượng.

Qua quá trình thực hiện, nhóm nắm vững hơn cách tổ chức giao thức trên TCP stream, xử lý đa luồng đồng bộ giữa chụp – nén – gửi – nhận sự kiện, cũng như sự đánh đổi giữa chất lượng hình ảnh, thời gian xử lý CPU và băng thông mạng.

### 4.2. Hướng phát triển

Trong các phiên bản tiếp theo, hệ thống có thể được mở rộng theo các hướng sau:
1. **Bảo mật và xác thực:** Bọc kết nối TCP bằng `SSLSocket` / TLS để mã hóa toàn bộ khung hình và thao tác phím, bổ sung bước xác thực bằng mã PIN hoặc tài khoản ngay sau thông điệp `HELLO`.
2. **Tối ưu truyền tải khung hình:** Thay vì gửi toàn bộ màn hình ở mỗi chu kỳ, chia màn hình thành các ô lưới (tiles) và chỉ nén, gửi những vùng có điểm ảnh thay đổi (dirty rectangles), giúp giảm mạnh băng thông và tăng FPS.
3. **Mở rộng tính năng điều khiển và tiện ích:** Bổ sung sự kiện cuộn chuột (`MOUSE_WHEEL`), đồng bộ clipboard, truyền tệp tin giữa hai máy và cho phép chọn màn hình khi máy Server dùng nhiều màn hình.
4. **Hỗ trợ nhiều kết nối và quản lý phiên:** Nâng cấp `RemoteServer` để quản lý nhiều Client theo chế độ xem chung (view-only) hoặc cấp quyền điều khiển luân phiên.

---

## Dàn ý Slide trang 10 – 14 (tham chiếu cho bài thuyết trình)

- **Trang 10 – Môi trường & Kịch bản kiểm thử:** Giới thiệu JDK, `TestAll` (17 test case headless) và `Benchmark` đo 4 cấu hình nén (`GZIP`, `JPEG 50/75/90`).
- **Trang 11 – Kết quả đo hiệu năng:** Trình bày Bảng 3.5 (độ phân giải `1707×1067`, khung thô `5.46 MB`, GZIP `14.0 FPS / 15.8 ms / 2.67 Mbit/s`, JPEG `~10.6–10.8 FPS / ~38 ms / ~2.5 Mbit/s`) và nhận xét ngắn.
- **Trang 12 – Kết quả kiểm thử chức năng:** Trình bày kết quả 17/17 PASS của `TestAll` kèm ảnh chụp màn hình demo Client điều khiển Server.
- **Trang 13 – Đánh giá ưu điểm & hạn chế:** Nêu các điểm mạnh về kiến trúc 3 luồng, hàng đợi 2 khung hình, `TCP_NODELAY` và các hạn chế thực tế (chưa mã hóa TLS, 1 Client/lần, UAC).
- **Trang 14 – Kết luận & Hướng phát triển:** Tổng kết sản phẩm đã hoàn thành và 4 hướng nâng cấp chính (TLS + xác thực, dirty rectangles, mở rộng tiện ích, đa Client).
