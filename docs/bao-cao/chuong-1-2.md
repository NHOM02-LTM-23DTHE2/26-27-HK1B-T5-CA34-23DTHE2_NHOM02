CHƯƠNG 1. TỔNG QUAN
1.1. Bài toán đặt ra

Kể một lần bạn cần giúp ai đó sửa máy từ xa. Khó ở chỗ nào? (3-4 câu) VIẾT: Nêu hai con số và nói vì sao nó khó: ảnh thô 1536×864 ở 15 khung/giây cần khoảng 478 Mbit/s, còn một cú bấm chuột chỉ 15 byte. (2-3 câu)

1.2. Các công cụ sẵn có

VIẾT: UltraViewer, TeamViewer, VNC khác chương trình của nhóm ở điểm nào? (3-4 câu)

Bảng 1.1. Giao thức của đề tài đặt cạnh RFB

Điểm so sánh	RFB (RFC 6143)	Đề tài
Ai khởi xướng khung hình	Client hỏi, Server trả lời	Server tự gửi theo nhịp
Phần hình được gửi	Các vùng đã thay đổi	Luôn cả màn hình
Sự kiện chuột	6 byte	15 byte
Sự kiện phím	8 byte	10 byte
Xác thực	Có thương lượng kiểu bảo mật	Chưa có
Cổng quen dùng	5900	5900 (đổi được)

VIẾT: Nhìn bảng, vì sao giao thức của nhóm tốn byte hơn RFB mà vẫn chấp nhận được? (2 câu)

1.3. Mục tiêu

Bảng 1.2. Mục tiêu và cách kiểm chứng

Mục tiêu	Biết là đạt khi	Xem ở
Hai máy hiểu nhau qua một giao thức tự thiết kế	Gửi rồi nhận lại đúng cả năm loại thông điệp	2.2; 3.5
Xem và điều khiển được máy kia	Gõ ở Client, chữ hiện trên Server	3.6
So sánh được GZIP với JPEG	Có số liệu cùng điều kiện đo	3.7
Dữ liệu xấu không làm sập Server	Gửi dữ liệu sai, Server vẫn đón người tiếp theo	3.5.2
Kiểm thử không cần màn hình	build.sh chạy hết ở chế độ headless	3.5.1
1.4. Phạm vi

VIẾT: Liệt kê những thứ nhóm KHÔNG làm: qua Internet, nhiều người xem, âm thanh, chép file, mật khẩu, mã hóa. Vì sao bỏ? (3-4 câu)

1.5. Phân công

Bảng 1.3. Phân công trong nhóm

Thành viên	Phần việc	Trên GitHub
Nguyễn Toàn Quân (nhóm trưởng)	Mã nguồn, kiểm thử, chạy thử	Issue 1–6, Pull Request 10–15
Lê Trường Tấn	Chương 1, 2; slide 1–5; duyệt mã	Issue 7
Nguyễn Thanh Minh	Mục 3.1–3.4; slide 6–9; duyệt mã	Issue 8
Trần Thành Đạt	Mục 3.5–3.7, Chương 4; slide 10–14	Issue 9
CHƯƠNG 2. CƠ SỞ LÝ THUYẾT
2.1. Vì sao chọn TCP, không chọn UDP

Bảng 2.1. Hậu quả khi dữ liệu bị mất hoặc sai thứ tự

Dữ liệu	Nếu mất	Nếu sai thứ tự
Một mẩu của khung hình	Hỏng cả khung vì không giải nén được	Hỏng cả khung
Sự kiện nhả chuột	Máy kia coi như đang kéo mãi	Bấm thành kéo
Sự kiện phím	Thiếu chữ, hoặc phím bị giữ	Chữ bị đảo

VIẾT: Từ bảng trên, giải thích vì sao nhóm chọn TCP. (3-4 câu) VIẾT: setTcpNoDelay(true) dùng để làm gì? (1-2 câu)

2.2. Khuôn dạng thông điệp

Mỗi thông điệp gồm 1 byte kiểu, 4 byte độ dài và phần nội dung.
Bảng 2.2. Byte thật của các thông điệp nhỏ

Thông điệp	Số byte	Nội dung (hệ 16)
HELLO, JPEG 70	11	01 00000006 00000001 02 46
MOUSE, nhấn nút trái tại (120, 480)	15	03 0000000A 01 00000078 000001E0 01
KEY, nhấn phím A	10	04 00000005 00 00000041
BYE	5	05 00000000

VIẾT: Vì sao phải gửi trước độ dài? Nếu không có thì bên nhận gặp chuyện gì? (3 câu) VIẾT: Vì sao phải chặn thông điệp quá 32 MiB? (1-2 câu)

2.3. Chụp màn hình bằng Robot

VIẾT: Lớp java.awt.Robot làm được hai việc gì? Nêu một hạn chế của nó, ví dụ không bấm được cửa sổ xin quyền quản trị. (3 câu)

2.4. Nén GZIP và JPEG

VIẾT: Khác nhau thế nào: cái nào giữ nguyên ảnh, cái nào làm mờ chữ? (2-3 câu) VIẾT: Theo số đo trên máy Quân, GZIP nén văn bản 32 lần nhưng video chỉ 6,5 lần. Vì sao? (2 câu)

2.5. Đa luồng

VIẾT: Nếu chụp, nén, gửi nằm chung một vòng lặp thì mạng chậm sẽ gây ra chuyện gì? (2-3 câu) VIẾT: Vì sao hàng đợi chỉ giữ 2 khung và vứt khung cũ? (2 câu)

2.6. An toàn

Bảng 2.3. Các kiểu tấn công và tình trạng hiện tại

Kẻ xấu làm gì	Chương trình hiện tại
Gửi độ dài khổng lồ để làm tràn bộ nhớ	Chặn được, giới hạn 32 MiB
Gửi dữ liệu rác để làm sập Server	Chặn được, chỉ hỏng phiên đó
Nối vào rồi điều khiển máy	Chưa chặn, không hỏi mật khẩu
Nghe lén để đọc phím gõ và màn hình	Chưa chặn, dữ liệu không mã hóa
Nối vào rồi im lặng để chiếm chỗ	Chưa chặn, xem mục 3.5.2
Theo dõi mà chủ máy không hay biết	Chưa chặn, chỉ có một dòng ghi ở cửa sổ lệnh
