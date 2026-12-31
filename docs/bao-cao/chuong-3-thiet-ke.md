# Báo cáo Chương 3 (3.1 – 3.4): Thiết kế Hệ thống

- **Sinh viên thực hiện:** Nguyễn Thanh Minh – `2380601361`
- **Đề tài:** Remote Desktop Access (Java TCP Socket) – Nhóm 02 (`26-27-HK1B-T5-CA34-23DTHE2`)
- **Phạm vi:** Mục 3.1 – 3.4 của Chương 3 và dàn ý Slide trang 6 – 9 (theo Issue #8).

---

## Chương 3: Thiết kế và Hiện thực Hệ thống

### 3.1. Kiến trúc tổng thể hệ thống

Hệ thống **Remote Desktop Access** được xây dựng theo mô hình **Client – Server** giao tiếp trực tiếp qua **TCP Socket**. Trong đó:
- **Máy bị điều khiển (Server):** Chụp liên tục hình ảnh màn hình chính, nén dữ liệu khung hình rồi truyền qua mạng đến Client; đồng thời tiếp nhận các sự kiện chuột và bàn phím từ Client gửi về để thực thi trực tiếp lên hệ điều hành.
- **Máy điều khiển (Client):** Kết nối tới Server, nhận và giải nén các khung hình để hiển thị lên giao diện đồ họa theo thời gian thực, đồng thời thu nhận thao tác chuột, bàn phím của người dùng và gửi ngược lại Server.

Để dễ bảo trì, kiểm thử và phân tách trách nhiệm rõ ràng, mã nguồn được tổ chức thành 5 package chính trong `src/main/java/rda/`:

| Package | Thành phần chính | Vai trò trong hệ thống |
|---|---|---|
| `rda.network` | `Codec`, `Message`, `MessageCodec` | Định nghĩa giao thức ứng dụng, kiểu thông điệp, thuật toán nén hỗ trợ và cơ chế đóng gói/giải mã nhị phân trên luồng TCP. |
| `rda.capture` | `FrameSource`, `ScreenCapturer`, `FrameEncoder` | Chụp khung hình từ màn hình hệ điều hành, chuẩn hóa định dạng điểm ảnh và nén/giải nén bằng GZIP hoặc JPEG. |
| `rda.server` | `RemoteServer`, `InputSink`, `InputInjector`, `ServerMain` | Quản lý vòng đời phiên kết nối trên Server, điều phối đa luồng gửi khung hình và thực thi lệnh điều khiển chuột/bàn phím. |
| `rda.client` | `RemoteClient`, `ViewerFrame`, `ClientMain` | Thiết lập kết nối TCP tới Server, đọc khung hình ở luồng nền, hiển thị giao diện Swing và quy đổi tọa độ thao tác. |
| `rda.tools` | `Benchmark` | Công cụ đo đạc thực nghiệm tỷ lệ nén, thời gian xử lý, FPS và băng thông giữa GZIP và JPEG. |

Luồng dữ liệu giữa hai phía diễn ra song song theo hai chiều độc lập trên cùng một kết nối TCP (đã bật `TCP_NODELAY` để giảm độ trễ gói tin nhỏ):
1. **Chiều Server → Client:** `ScreenCapturer` → `FrameEncoder` → hàng đợi 2 khung hình → `MessageCodec` → TCP Socket → `RemoteClient` → `FrameEncoder.decode()` → `ViewerFrame`.
2. **Chiều Client → Server:** `ViewerPanel` (sự kiện Swing) → `RemoteClient.send()` → TCP Socket → `RemoteServer` (luồng đọc) → `InputInjector` (`java.awt.Robot`).

---

### 3.2. Thiết kế giao thức truyền thông

Do TCP là giao thức truyền luồng byte liên tục (byte stream) không tự phân định ranh giới thông điệp, nhóm tự thiết kế giao thức nhị phân ở tầng ứng dụng trong `MessageCodec` theo khuôn dạng **Type – Length – Payload**:

```text
+---------------+------------------------+------------------------------+
| Type (1 byte) | Length (4 bytes, BE)   | Payload (Length bytes)       |
+---------------+------------------------+------------------------------+
```

Trong đó:
- **Type (1 byte):** Xác định loại thông điệp (`1` đến `5`).
- **Length (4 bytes, big-endian):** Độ dài phần dữ liệu `Payload`. Phía nhận kiểm tra điều kiện `0 <= len <= MAX_PAYLOAD` (`32 MB`) trước khi cấp phát bộ nhớ để tránh lỗi tràn bộ nhớ khi dữ liệu đường truyền bị sai lệch.
- **Payload:** Dữ liệu nhị phân đặc thù của từng loại thông điệp, được định nghĩa bằng `sealed interface Message` (gồm 5 `record` tương ứng). Phiên bản giao thức hiện tại là `PROTOCOL_VERSION = 1`.

**Bảng 3.1. Đặc tả các thông điệp trong giao thức (`Message`):**

| Mã (Hex) | Tên | Chiều truyền | Cấu trúc Payload | Ý nghĩa |
|---|---|---|---|---|
| `0x01` | `HELLO` | Client → Server | `version` (int, 4B), `codec` (byte, 1B), `jpegQuality` (byte, 1B) | Bắt tay khởi tạo phiên, thỏa thuận phiên bản giao thức và phương pháp nén (`1`: GZIP, `2`: JPEG cùng chất lượng 1–100). |
| `0x02` | `FRAME` | Server → Client | `width` (int, 4B), `height` (int, 4B), `codec` (byte, 1B), `data` (byte[]) | Truyền một khung hình đã nén kèm kích thước ảnh gốc để Client giải mã và vẽ lại. |
| `0x03` | `MOUSE` | Client → Server | `action` (byte: `0` MOVE, `1` PRESS, `2` RELEASE), `x` (int), `y` (int), `button` (byte: `1` trái, `2` giữa, `3` phải) | Gửi thao tác di chuyển hoặc nhấn/nhả chuột theo tọa độ thực trên màn hình Server. |
| `0x04` | `KEY` | Client → Server | `action` (byte: `0` PRESS, `1` RELEASE), `keyCode` (int) | Gửi thao tác nhấn/nhả phím theo mã `VK_*` của `java.awt.event.KeyEvent`. |
| `0x05` | `BYE` | Hai chiều | Không có payload (`Length = 0`) | Thông báo kết thúc phiên làm việc một cách chủ động trước khi đóng socket. |

---

### 3.3. Thiết kế phía Server: Chụp màn hình, nén dữ liệu và thực thi điều khiển

#### a) Chụp và nén khung hình (`ScreenCapturer` & `FrameEncoder`)
- **Chụp màn hình:** `ScreenCapturer` triển khai giao diện `FrameSource`, sử dụng `GraphicsEnvironment` để lấy vùng kích thước (`bounds`) của màn hình chính và gọi `Robot.createScreenCapture(bounds)` để thu nhận ảnh `BufferedImage`.
- **Chuẩn hóa và nén (`FrameEncoder`):** Trước khi nén, khung hình được đưa về định dạng `BufferedImage.TYPE_3BYTE_BGR` (3 byte/điểm ảnh) để thống nhất cấu trúc dữ liệu thô:
  - **Chế độ `GZIP`:** Lấy trực tiếp mảng byte BGR từ `DataBufferByte` và nén bằng lớp `FastGzipOutputStream` (kế thừa `GZIPOutputStream` với bộ đệm `64 KB` và mức nén `Deflater.BEST_SPEED`). Cách này bảo toàn 100% chất lượng hình ảnh (lossless) và ưu tiên tốc độ nén cao.
  - **Chế độ `JPEG`:** Sử dụng `ImageWriter` của `ImageIO` với `ImageWriteParam.MODE_EXPLICIT` để thiết lập tỷ lệ nén theo tham số `jpegQuality` (chuẩn hóa về `0.01f – 1.0f`). Cách này chấp nhận suy hao nhẹ để giảm băng thông trên các màn hình có nhiều ảnh phức tạp.

#### b) Điều phối phiên làm việc đa luồng (`RemoteServer`)
`RemoteServer` lắng nghe kết nối trên `ServerSocket` và phục vụ tuần tự từng Client qua phương thức `session(Socket)`. Sau khi kiểm tra thông điệp `HELLO` hợp lệ và khớp `PROTOCOL_VERSION`, Server khởi tạo một hàng đợi giới hạn `ArrayBlockingQueue<Message.Frame>(2)` cùng 3 luồng xử lý song song:
1. **Luồng `producer`:** Chụp và mã hóa khung hình theo chu kỳ `periodMs = 1000 / fps`. Khi hàng đợi đầy (tức mạng chậm hơn tốc độ chụp), `producer` chủ động gọi `queue.poll()` để **loại bỏ khung hình cũ** và đưa khung hình mới nhất vào, đảm bảo Client luôn nhìn thấy trạng thái màn hình hiện tại mà không bị trễ dồn.
2. **Luồng `sender`:** Liên tục lấy khung hình từ hàng đợi (`queue.poll(100, MILLISECONDS)`) và ghi ra `DataOutputStream` thông qua `MessageCodec.write()`.
3. **Luồng đọc (`reader` – luồng chính của phiên):** Đọc các thông điệp `MOUSE`, `KEY`, `BYE` từ Client gửi lên. Khi nhận `BYE` hoặc có lỗi kết nối, hàm `stopAll` đặt cờ dừng, đóng socket và dọn dẹp `ExecutorService` cùng `FrameEncoder`.

#### c) Thực thi điều khiển (`InputInjector`)
`InputInjector` cài đặt giao diện `InputSink` với các phương thức `mouse()` và `key()` được đánh dấu `synchronized` để đảm bảo an toàn luồng khi gọi `java.awt.Robot`:
- Tọa độ `(x, y)` từ Client được cộng thêm độ lệch gốc `(bounds.x, bounds.y)` của màn hình Server trước khi gọi `robot.mouseMove(sx, sy)`, `mousePress` hoặc `mouseRelease` với mặt nạ nút tương ứng (`BUTTON1_DOWN_MASK`, `BUTTON2_DOWN_MASK`, `BUTTON3_DOWN_MASK`).
- Với sự kiện bàn phím, `robot.keyPress` / `keyRelease` thực thi trực tiếp mã `keyCode`; nếu gặp mã phím không được hệ điều hành Server hỗ trợ (`IllegalArgumentException`), hệ thống bắt ngoại lệ và bỏ qua an toàn thay vì làm sập phiên.

---

### 3.4. Thiết kế phía Client và giao diện hiển thị

#### a) Kết nối và luồng nhận dữ liệu (`RemoteClient`)
- Khi khởi tạo, `RemoteClient` tạo `Socket`, bật `setTcpNoDelay(true)` để các thao tác chuột/phím được đẩy đi ngay lập tức, kết nối tới `host:port` với timeout `5000 ms`, rồi gửi ngay thông điệp `HELLO` chứa cấu hình `codec` và `jpegQuality`.
- Luồng nền `rda-client-reader` chạy vòng lặp `readLoop()` để đọc thông điệp từ Server: khi gặp `Message.Frame`, gọi `FrameEncoder.decode(f)` và chuyển ảnh `BufferedImage` cho `Listener.onFrame()`; khi gặp `Message.Bye` hoặc đứt kết nối, gọi `Listener.onDisconnected(reason)` và đóng tài nguyên.
- Mọi thao tác gửi lệnh điều khiển qua `send(Message m)` đều được đồng bộ hóa (`synchronized (out)`) nhằm tránh xung đột ghi đồng thời giữa các sự kiện giao diện và thao tác đóng kết nối.

#### b) Giao diện hiển thị và quy đổi tọa độ (`ViewerFrame`)
`ViewerFrame` (kế thừa `JFrame`) chứa thành phần vẽ `ViewerPanel` (kế thừa `JPanel`) với hai nhiệm vụ chính:
1. **Hiển thị mượt mà và giữ đúng tỷ lệ:**
   - Khi `onFrame(image)` được gọi từ luồng nền, ảnh mới được lưu vào biến `volatile BufferedImage latest` và sử dụng cờ `AtomicBoolean repaintPending` để gom các yêu cầu vẽ lại trên Swing EDT (`SwingUtilities.invokeLater`), tránh làm nghẽn hàng đợi sự kiện giao diện.
   - Trong `paintComponent(Graphics g)`, hệ thống tính hệ số co giãn đồng nhất `s = Math.min(getWidth() / img.getWidth(), getHeight() / img.getHeight())`, từ đó xác định vùng vẽ `(dx, dy, dw, dh)` căn giữa khung cửa sổ mà không làm méo hình.
2. **Thu nhận và quy đổi sự kiện điều khiển:**
   - `ViewerPanel` tắt phím chuyển focus mặc định (`setFocusTraversalKeysEnabled(false)`) để có thể bắt được cả phím `Tab` khi điều khiển từ xa.
   - Khi người dùng di chuyển, kéo hoặc nhấn/nhả chuột tại tọa độ `(e.getX(), e.getY())` trên panel, hệ thống quy đổi ngược về tọa độ gốc trên màn hình Server theo công thức:
     - `rx = clamp((int) ((e.getX() - dx) * (double) img.getWidth() / dw), img.getWidth() - 1)`
     - `ry = clamp((int) ((e.getY() - dy) * (double) img.getHeight() / dh), img.getHeight() - 1)`
   - Các sự kiện phím hợp lệ (khác `VK_UNDEFINED`) được đóng gói thành `Message.Key(PRESS/RELEASE, keyCode)` và gửi về Server qua `RemoteClient.send()`.

---

## Dàn ý Slide trang 6 – 9 (tham chiếu cho bài thuyết trình)

- **Trang 6 – Kiến trúc tổng thể hệ thống:** Sơ đồ Client – Server qua TCP Socket, vai trò 5 package (`network`, `capture`, `server`, `client`, `tools`) và luồng dữ liệu hai chiều.
- **Trang 7 – Giao thức ứng dụng (`MessageCodec`):** Cấu trúc gói tin `[1B Type][4B Length][Payload]`, giới hạn `32 MB` và bảng 5 thông điệp (`HELLO`, `FRAME`, `MOUSE`, `KEY`, `BYE`).
- **Trang 8 – Thiết kế Server (Chụp, Nén & Điều khiển):** Luồng `ScreenCapturer` → `FrameEncoder` (`GZIP` `BEST_SPEED` / `JPEG`), kiến trúc 3 luồng của `RemoteServer` với `ArrayBlockingQueue<>(2)` chống dồn khung hình và `InputInjector`.
- **Trang 9 – Thiết kế Client (`RemoteClient` & `ViewerFrame`):** Luồng nền đọc `FRAME`, cơ chế `repaintPending` trên Swing EDT, thuật toán co giãn giữ tỷ lệ và quy đổi tọa độ chuột `(rx, ry)`.
