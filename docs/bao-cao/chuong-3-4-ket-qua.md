# Báo cáo Chương 3 (3.5 – 3.7) và Chương 4: Kết quả, Đánh giá & Kết luận

- **Sinh viên thực hiện:** Trần Thành Đạt – `2380600469`
- **Đề tài:** Remote Desktop Access (Java TCP Socket) – Nhóm 02 (`26-27-HK1B-T5-CA34-23DTHE2`)
- **Phạm vi:** Mục 3.5 – 3.7 của Chương 3, toàn bộ Chương 4 và dàn ý Slide trang 10 – 14 (theo Issue #9).

---

## Chương 3 (tiếp theo): Kiểm thử và Kết quả thực nghiệm

### 3.5. Kết quả thực nghiệm và đo đạc hiệu năng

Để đánh giá hiệu quả truyền tải khung hình giữa hai phương pháp nén GZIP (không mất dữ liệu) và JPEG (có mất dữ liệu ở các mức chất lượng 50, 75, 90), nhóm đo đạc trên hai kịch bản nội dung màn hình đại diện: **(1) Màn hình soạn thảo văn bản (Word phủ kín màn hình)** và **(2) Màn hình phát video / hình ảnh màu phức tạp**.

**Môi trường và cấu hình đo (đo trên máy Đạt):**
- Máy đo: máy cá nhân của Trần Thành Đạt (`2380600469`) – Windows, chạy trên JDK `22.0.1`.
- Độ phân giải khung hình đo: `1707 × 1067` (ảnh thô `TYPE_3BYTE_BGR` có dung lượng `5.46 MB/khung`).
- Tốc độ khung hình mục tiêu (`fps`): `15 FPS`.
- Cơ chế đo (theo `rda.tools.Benchmark`): khởi động JIT với 5 khung hình mẫu, đo tỷ lệ nén, thời gian nén và kích thước payload nén trung bình trên các mẫu; sau đó chạy phiên `RemoteServer` – `RemoteClient` qua TCP socket loopback (`127.0.0.1`, cùng một máy) để đo FPS thực nhận.
- Lưu lượng payload ước tính (Mbit/s) = FPS thực nhận × kích thước payload nén trung bình (byte/khung) × 8 / 1.000.000. Đây là giá trị ước tính từ các mẫu nén, không phải tổng byte nhận được trong phiên hay thông lượng đo trên LAN; chưa gồm overhead giao thức TCP/IP và tầng liên kết.

**Bảng 3.5a. Kết quả đo với màn hình soạn thảo văn bản – Word (đo trên máy Đạt):**

| Cấu hình | Tỷ lệ nén (lần) | Thời gian nén (ms) | FPS đo được (loopback) | Lưu lượng payload ước tính (Mbit/s) |
|---|---:|---:|---:|---:|
| GZIP (`BEST_SPEED`) | 36.17 | 18.2 | 13.0 | 15.70 |
| JPEG 50 | 33.49 | 49.0 | 13.5 | 17.59 |
| JPEG 75 | 25.80 | 57.3 | 12.7 | 21.58 |
| JPEG 90 | 18.82 | 74.3 | 11.0 | 25.47 |

**Bảng 3.5b. Kết quả đo với màn hình phát video / hình ảnh phức tạp (đo trên máy Đạt):**

| Cấu hình | Tỷ lệ nén (lần) | Thời gian nén (ms) | FPS đo được (loopback) | Lưu lượng payload ước tính (Mbit/s) |
|---|---:|---:|---:|---:|
| GZIP (`BEST_SPEED`) | 3.45 | 124.3 | 9.2 | 117.30 |
| JPEG 50 | 54.48 | 63.1 | 13.2 | 10.60 |
| JPEG 75 | 31.33 | 74.6 | 12.7 | 17.75 |
| JPEG 90 | 15.02 | 86.0 | 10.7 | 31.20 |

**Nhận xét từ số liệu đo:**
1. **Với nội dung văn bản (Word):** Do trang tài liệu và giao diện có nhiều mảng màu đồng nhất lặp lại, `GZIP` (`Deflater.BEST_SPEED`) cho hiệu quả tốt nhất: thời gian nén chỉ `18.2 ms`, đạt tỷ lệ nén `36.17` lần, giữ nguyên độ sắc nét từng ký tự (lossless) và lưu lượng payload ước tính thấp nhất (`15.70 Mbit/s` ở `13.0 FPS`). Ngược lại, `JPEG` tốn nhiều thời gian nén hơn (`49.0 – 74.3 ms`), tỷ lệ nén giảm dần theo chất lượng (`33.49` -> `25.80` -> `18.82` lần) và lưu lượng payload ước tính tăng từ `17.59` lên `25.47 Mbit/s`.
2. **Với nội dung video / hình ảnh màu phức tạp:** `GZIP` giảm hiệu quả rõ rệt do dữ liệu điểm ảnh biến thiên mạnh, tỷ lệ nén chỉ còn `3.45` lần, thời gian nén tăng vọt lên `124.3 ms`, FPS tụt xuống `9.2` và lưu lượng payload ước tính lên tới `117.30 Mbit/s`. Giá trị này vượt tốc độ danh nghĩa của đường truyền 100 Mbit/s nếu giả định duy trì cùng FPS và kích thước khung hình; kết quả loopback không chứng minh hiện tượng nghẽn Wi-Fi/LAN thực tế. Trong khi đó `JPEG` phát huy ưu thế vượt trội: `JPEG 50` nén tới `54.48` lần (`10.60 Mbit/s`, `13.2 FPS`), `JPEG 75` nén `31.33` lần (`17.75 Mbit/s`, `12.7 FPS`), còn `JPEG 90` giữ chi tiết cao hơn nhưng lưu lượng payload ước tính tăng lên `31.20 Mbit/s` và FPS còn `10.7`.
3. **Lựa chọn cấu hình khuyến nghị:** Dựa trên kết quả loopback, ưu tiên `GZIP` với văn bản, mã nguồn cần chữ sắc nét; `JPEG 75` là cấu hình tham khảo cho nội dung hỗn hợp hoặc đồ họa/video vì cân bằng tỷ lệ nén, chất lượng ảnh và FPS. Cần kiểm chứng lựa chọn này trên kết nối LAN thực tế.

**Phạm vi kiểm chứng và công việc còn thiếu:** Bảng 3.5a–3.5b chỉ phản ánh benchmark trên một máy. Báo cáo này chưa có log kiểm thử hai máy trong LAN theo Issue #9, nên chưa kết luận thông lượng hay nghẽn mạng thực tế. Khi kiểm thử LAN, dùng cùng phiên bản chương trình, độ phân giải, FPS mục tiêu, nội dung và thời lượng; ghi nhận số khung hình và số byte payload nén thực nhận tại Client theo thời gian đo. Tách thông lượng payload với lưu lượng trên đường truyền (nếu đo thêm bằng công cụ mạng).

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
- Hiện thực hóa hai chế độ nén khung hình (`GZIP` không mất dữ liệu và `JPEG` tùy chỉnh chất lượng) giúp giảm mạnh dung lượng truyền tải so với ảnh BGR thô `5.46 MB`, đồng thời ghi nhận sự khác biệt giữa nội dung văn bản và video qua benchmark loopback.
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

- **Trang 10 – Môi trường & Kịch bản kiểm thử:** Giới thiệu JDK, `TestAll` (17 test case headless) và 2 kịch bản `Benchmark` (Word văn bản vs Video phức tạp) với 4 cấu hình (`GZIP`, `JPEG 50/75/90`). FPS đo trên cùng máy qua TCP loopback `127.0.0.1`; lưu lượng payload ước tính = FPS × byte nén trung bình × 8 / 1.000.000.
- **Trang 11 – Kết quả đo hiệu năng:** Trình bày Bảng 3.5a & 3.5b với cột **Lưu lượng payload ước tính (Mbit/s)** (Word: GZIP `36.17x / 18.2 ms / 15.70 Mbit/s` nổi bật; Video: GZIP `3.45x / 117.30 Mbit/s`, JPEG 50/75 `54.48x – 31.33x / 10.60 – 17.75 Mbit/s`). Các giá trị Mbit/s đều là ước tính payload, không phải thông lượng LAN; chưa có log hai máy.
- **Trang 12 – Kết quả kiểm thử chức năng & lỗi biên:** Trình bày 17/17 PASS của `TestAll` và 2 lỗi biên phát hiện khi test thực tế (treo Server khi thiếu `HELLO`, hộp thoại ngắt kết nối hiện `"null"`).
- **Trang 13 – Đánh giá ưu điểm & hạn chế:** Nêu các điểm mạnh về kiến trúc 3 luồng, hàng đợi 2 khung hình, `TCP_NODELAY` và các hạn chế thực tế (chưa mã hóa TLS, 1 Client/lần, UAC, chưa có dữ liệu đo hiệu năng hai máy trong LAN).
- **Trang 14 – Kết luận & Hướng phát triển:** Tổng kết các chức năng đã hiện thực hóa, phạm vi kiểm thử hiện tại và 4 hướng nâng cấp chính (xử lý timeout/`null`, TLS + xác thực, dirty rectangles, mở rộng tiện ích & đa Client).
