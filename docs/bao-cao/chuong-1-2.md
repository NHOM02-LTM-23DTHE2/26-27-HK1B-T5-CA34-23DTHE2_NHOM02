# Báo cáo Chương 1 và Chương 2: Tổng quan và Cơ sở lý thuyết

- **Sinh viên thực hiện:** Lê Trường Tấn – `2380602003`
- **Đề tài:** Remote Desktop Access (Java TCP Socket) – Nhóm 02 (`26-27-HK1B-T5-CA34-23DTHE2`)
- **Phạm vi:** Chương 1, Chương 2 và dàn ý slide trang 1 – 5 (theo Issue #7).

---

## Chương 1: Tổng quan

### 1.1. Bài toán đặt ra

Khi một người ở xa nhờ sửa máy tính, cách quen thuộc là gọi điện rồi chỉ từng bước. Cách này chậm, vì người giúp không thấy màn hình đang báo gì, còn người được giúp thì không biết phải đọc lên dòng nào. Nếu người giúp nhìn thấy màn hình và tự bấm được chuột trên máy kia thì mọi chuyện nhanh hơn nhiều. Nhóm viết một chương trình Java làm việc đó cho hai máy trong cùng mạng LAN.

Điểm khó là hai chiều dữ liệu rất khác nhau:

- **Chiều gửi hình** rất nặng. Trên laptop của nhóm, Java chụp được ảnh `1536 × 864`, mỗi điểm 3 byte, tức khoảng `3.98 MB` một khung. Gửi 15 khung mỗi giây mà không nén thì cần khoảng `478 Mbit/s`.
- **Chiều gửi chuột, phím** rất nhẹ, một lần bấm chuột chỉ tốn `15 byte`, nhưng phải đến ngay. Bấm mà một lúc sau máy kia mới phản ứng thì không dùng được.

Vì vậy chương trình vừa phải nén hình cho nhỏ, vừa không được để việc gửi hình làm chậm chuột và phím.

### 1.2. Các công cụ sẵn có

UltraViewer và TeamViewer kết nối được hai máy qua Internet nhờ máy chủ của hãng, có mật khẩu phiên và nhiều tiện ích đi kèm. Windows có sẵn Remote Desktop. VNC thì gần với đề tài nhất, vì cũng gửi hình màn hình qua TCP và giao thức của nó (RFB) được công bố trong RFC 6143 [1].

Chương trình của nhóm nhỏ hơn nhiều: chỉ chạy trong LAN, người dùng tự nhập địa chỉ IP và chưa có mật khẩu. Mục đích là tự làm phần lõi để hiểu một công cụ như vậy hoạt động ra sao, không phải để thay thế các phần mềm trên.

**Bảng 1.1. Giao thức của đề tài đặt cạnh RFB**

| Điểm so sánh | RFB (RFC 6143) | Đề tài |
|---|---|---|
| Ai khởi xướng khung hình | Client hỏi, Server trả lời | Server tự gửi theo nhịp |
| Phần hình được gửi | Các vùng đã thay đổi | Luôn cả màn hình |
| Sự kiện chuột | 6 byte | 15 byte |
| Sự kiện phím | 8 byte | 10 byte |
| Xác thực | Có thương lượng kiểu bảo mật | Chưa có |
| Cổng quen dùng | 5900 | 5900 (đổi được) |

Sự kiện chuột và phím của nhóm dài hơn RFB vì thông điệp nào cũng có 5 byte đầu giống nhau và tọa độ dùng số nguyên 4 byte. Đổi lại, phần đọc thông điệp đơn giản và dễ kiểm tra. Vài byte dư này không đáng kể so với một khung hình nặng hàng chục nghìn byte.

### 1.3. Mục tiêu

**Bảng 1.2. Mục tiêu và cách kiểm chứng**

| Mục tiêu | Biết là đạt khi | Xem ở |
|---|---|---|
| Hai máy hiểu nhau qua một giao thức tự thiết kế | Ghi rồi đọc lại đúng cả năm loại thông điệp | 2.2; 3.2; 3.6 |
| Xem và điều khiển được máy kia | Server nhận đúng sự kiện chuột, phím do Client gửi | 3.3; 3.4; 3.6 |
| So sánh được GZIP với JPEG | Có số liệu đo trong cùng điều kiện | 3.5 |
| Dữ liệu sai không làm hỏng chương trình | Thông điệp quá dài bị từ chối | 2.2; 3.6 |
| Kiểm thử được trên máy không có màn hình | `build.sh` chạy hết ở chế độ headless | 3.6 |

### 1.4. Phạm vi

Để vừa sức một học phần, nhóm **không** làm các phần sau:

- Kết nối qua Internet, vì cần thêm máy chủ trung gian để đi qua router.
- Nhiều người cùng xem, hoặc chọn một trong nhiều màn hình.
- Truyền âm thanh, chép file, dùng chung clipboard, lăn con lăn chuột.
- Mật khẩu và mã hóa đường truyền.

Nhóm ưu tiên ba phần chính là giao thức, đa luồng và nén ảnh. Thiếu mật khẩu và mã hóa là hạn chế lớn nhất, được nói rõ ở mục 2.6.

### 1.5. Phân công

**Bảng 1.3. Phân công trong nhóm**

| Thành viên | Phần việc | Trên GitHub |
|---|---|---|
| Nguyễn Toàn Quân (nhóm trưởng) | Mã nguồn, kiểm thử, chạy thử | Issue #1 – #6, PR #10 – #15 |
| Lê Trường Tấn | Chương 1, 2; slide 1 – 5 | Issue #7, PR #18 |
| Nguyễn Thanh Minh | Mục 3.1 – 3.4; slide 6 – 9 | Issue #8, PR #17 |
| Trần Thành Đạt | Mục 3.5 – 3.7, Chương 4; slide 10 – 14 | Issue #9, PR #16 |

---

## Chương 2: Cơ sở lý thuyết

### 2.1. Vì sao chọn TCP, không chọn UDP

**Bảng 2.1. Hậu quả khi dữ liệu bị mất hoặc sai thứ tự**

| Dữ liệu | Nếu mất | Nếu sai thứ tự |
|---|---|---|
| Một mẩu của khung hình | Hỏng cả khung vì không giải nén được | Hỏng cả khung |
| Sự kiện nhả chuột | Máy kia coi như đang kéo mãi | Bấm thành kéo |
| Sự kiện phím | Thiếu chữ, hoặc phím bị giữ | Chữ bị đảo |

Cả ba loại dữ liệu đều hỏng việc nếu mất hoặc đến sai thứ tự. TCP bảo đảm dữ liệu đến đủ và đúng thứ tự [2], nên nhóm không phải tự viết phần đánh số, ghép gói và gửi lại. Với UDP thì phải tự làm hết những việc đó, vì một khung hình sau khi nén vẫn dài hơn một gói tin rất nhiều.

Nhược điểm của TCP là khi mạng rớt một gói, các dữ liệu phía sau phải chờ gói đó được gửi lại. Nhóm giảm ảnh hưởng của việc này bằng cách bỏ bớt khung hình cũ trước khi gửi (mục 2.5).

Ngoài ra, TCP có thuật toán Nagle, hay giữ lại các mẩu dữ liệu nhỏ để gộp chung. Sự kiện chuột chỉ 15 byte nên dễ bị giữ lại. Lệnh `setTcpNoDelay(true)` tắt cơ chế này để chuột và phím được gửi đi ngay.

### 2.2. Khuôn dạng thông điệp

TCP chỉ là một dòng byte nối tiếp, không cho biết thông điệp này hết ở đâu và thông điệp kia bắt đầu từ đâu. Một lần đọc có thể chỉ được nửa thông điệp, hoặc được hai thông điệp dính liền. Vì vậy nhóm gửi độ dài trước, bên nhận đọc độ dài rồi đọc đúng bấy nhiêu byte.

```
+-----------+----------------+------------------------+
| Kiểu (1B) | Độ dài N (4B)  | Nội dung (N byte)      |
+-----------+----------------+------------------------+
```

**Bảng 2.2. Byte thật của các thông điệp nhỏ**

| Thông điệp | Số byte | Nội dung (hệ 16) |
|---|---:|---|
| HELLO, JPEG 70 | 11 | `01 00000006 00000001 02 46` |
| MOUSE, nhấn nút trái tại (120, 480) | 15 | `03 0000000A 01 00000078 000001E0 01` |
| KEY, nhấn phím A | 10 | `04 00000005 00 00000041` |
| BYE | 5 | `05 00000000` |

Ví dụ ở dòng KEY: `04` là loại phím, `00000005` là nội dung dài 5 byte, `00` là nhấn xuống, `00000041` là mã 65 của phím A.

Con số độ dài do máy bên kia gửi sang nên không thể tin ngay. Nếu ai đó gửi một độ dài khổng lồ và chương trình xin bộ nhớ theo con số đó thì sẽ bị tràn bộ nhớ. Nhóm chặn mọi độ dài âm hoặc lớn hơn 32 MiB. Mức này vẫn đủ cho một khung hình 4K chưa nén, khoảng 24,9 MB.

### 2.3. Chụp màn hình bằng Robot

Lớp `java.awt.Robot` có sẵn trong Java và làm được cả hai việc nhóm cần: chụp màn hình bằng `createScreenCapture()`, và giả lập chuột, phím bằng `mouseMove()`, `mousePress()`, `keyPress()` [3]. Nhờ vậy không cần viết mã riêng cho từng hệ điều hành.

Robot cũng có các hạn chế:

- Không chạy được trên máy không có màn hình đồ họa. Vì vậy phần kiểm thử dùng nguồn ảnh giả thay cho Robot.
- Gửi phím theo mã phím, không theo ký tự. Muốn gõ tiếng Việt thì máy Server phải bật bộ gõ.
- Trên Windows, không bấm được vào cửa sổ xin quyền quản trị (UAC).

### 2.4. Nén GZIP và JPEG

| | GZIP | JPEG |
|---|---|---|
| Chất lượng | Giữ nguyên từng điểm ảnh | Bỏ bớt chi tiết, chữ có thể bị nhòe |
| Cách nén | Tìm đoạn byte lặp lại và ghi ngắn gọn [4] | Chia ảnh thành ô 8 × 8 rồi làm tròn các chi tiết nhỏ |
| Hợp với | Văn bản, mã nguồn | Ảnh, video |
| Tùy chỉnh | Không | Chất lượng từ 1 đến 100 |

GZIP nén tốt màn hình văn bản vì nền trắng là những dãy byte giống hệt nhau và rất dài. Khi phát video, các điểm ảnh cạnh nhau hơi khác nhau nên gần như không còn đoạn lặp, và tỷ lệ nén giảm mạnh. Số liệu đo ở mục 3.5 cho thấy rõ sự khác biệt này.

Không có cách nào tốt cho mọi trường hợp, nên nhóm để người dùng chọn cách nén ở Client. Lựa chọn được gửi sang Server trong thông điệp HELLO.

### 2.5. Đa luồng

Nếu chụp, nén và gửi nằm chung một vòng lặp thì khi mạng chậm, lệnh gửi bị kẹt và cả vòng lặp đứng theo. Lúc đó Server cũng không đọc được chuột và phím, người điều khiển thấy máy như bị treo.

Vì vậy Server tách thành ba luồng: một luồng chụp và nén, một luồng gửi, một luồng đọc chuột và phím. Hai luồng đầu trao đổi qua một hàng đợi chỉ chứa 2 khung hình. Khi hàng đợi đầy, khung cũ bị bỏ để nhường chỗ cho khung mới. Người xem cần thấy màn hình lúc này, nên gửi bù các khung cũ chỉ làm hình trễ thêm.

Ở phía Client, Swing chỉ cho luồng giao diện vẽ lên cửa sổ. Luồng nhận mạng chỉ cất khung hình mới nhất rồi nhờ luồng giao diện vẽ lại.

### 2.6. An toàn

**Bảng 2.3. Các kiểu tấn công và tình trạng hiện tại**

| Kẻ xấu làm gì | Chương trình hiện tại |
|---|---|
| Gửi độ dài khổng lồ để làm tràn bộ nhớ | Chặn được, giới hạn 32 MiB |
| Gửi dữ liệu rác để làm sập Server | Chặn được, chỉ hỏng phiên đó |
| Nối vào rồi điều khiển máy | Chưa chặn, không hỏi mật khẩu |
| Nghe lén để đọc phím gõ và màn hình | Chưa chặn, dữ liệu không mã hóa |
| Nối vào rồi im lặng để chiếm chỗ | Chưa chặn, xem mục 3.6 |
| Theo dõi mà chủ máy không hay biết | Chưa chặn, chỉ có một dòng ghi ở cửa sổ lệnh |

Nguy hiểm nhất là việc không có mật khẩu: ai ở cùng mạng và biết địa chỉ IP đều có thể điều khiển máy. Vì vậy Server in cảnh báo ngay khi khởi động. Chương trình chỉ nên chạy trong mạng LAN tin cậy, và nên tắt Server khi dùng xong.

---

## Dàn ý Slide trang 1 – 5 (tham chiếu cho bài thuyết trình)

- **Trang 1 – Bìa:** Tên đề tài, giảng viên hướng dẫn, bốn thành viên.
- **Trang 2 – Giới thiệu đề tài:** Xem và điều khiển một máy khác trong LAN; chọn được GZIP hoặc JPEG; có 17 kiểm thử tự động.
- **Trang 3 – Lý do và mục tiêu:** Chỉ dẫn sửa máy bằng lời vừa chậm vừa dễ sai; bốn mục tiêu của hệ thống.
- **Trang 4 – TCP và giao thức ứng dụng:** TCP không giữ ranh giới thông điệp; khuôn dạng 1 byte kiểu, 4 byte độ dài, nội dung; năm loại thông điệp.
- **Trang 5 – Nén khung hình:** GZIP giữ nguyên ảnh, hợp với văn bản; JPEG giảm chất lượng để nhẹ hơn, hợp với ảnh và video.

---

## Tài liệu tham khảo

[1] T. Richardson, J. Levine, *The Remote Framebuffer Protocol*, RFC 6143, IETF, 2011.

[2] W. Eddy (Ed.), *Transmission Control Protocol (TCP)*, RFC 9293, IETF, 2022.

[3] Oracle, *Java SE 17 API Specification: java.awt.Robot*.

[4] P. Deutsch, *DEFLATE Compressed Data Format Specification version 1.3*, RFC 1951, IETF, 1996.
