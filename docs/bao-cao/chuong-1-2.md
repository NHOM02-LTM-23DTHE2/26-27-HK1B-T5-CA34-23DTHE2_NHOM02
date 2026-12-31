CHƯƠNG 1. TỔNG QUAN
1.1. Bài toán đặt ra
Hãy hình dung hai sinh viên ngồi ở hai phòng khác nhau, một người cài JDK mãi không chạy và người kia muốn sửa giúp. Người giúp cần hai thứ: thấy được màn hình đang báo lỗi gì, và gõ được lệnh lên chính máy đó. Đồ án này xây dựng một chương trình Java nhỏ làm đúng hai việc ấy trong một mạng nội bộ.

Khi đổi yêu cầu trên thành con số, khó khăn lộ ra ngay. Một màn hình 1366×768 lưu ở dạng ba byte mỗi điểm nặng 3 147 264 byte. Muốn hình trông liền mạch ở 15 lần cập nhật mỗi giây thì phải đẩy đi xấp xỉ 378 triệu bit trong một giây, gần gấp bốn lần sức chứa của một đường mạng 100 Mbit/s. Trong khi đó, ở chiều ngược lại, một cú bấm chuột của chương trình chỉ tốn 15 byte nhưng nếu đến muộn nửa giây thì người dùng đã thấy khó chịu.

Như vậy trên cùng một đường nối có một chiều rất nặng và một chiều rất nhẹ nhưng gấp. Toàn bộ các quyết định thiết kế ở những chương sau đều nhằm giải quyết sự chênh lệch này: thu nhỏ chiều nặng, không để nó làm chậm chiều gấp, và khi mạng không kịp thì biết nên bỏ thứ gì.
1.2. Các công cụ sẵn có và chỗ đứng của đề tài
Bài toán này đã có lời giải từ lâu. Hệ thống VNC ra đời ở phòng thí nghiệm Olivetti tại Cambridge coi màn hình là một mảng điểm ảnh, nhờ vậy không cần biết bên trên đang chạy ứng dụng gì [7]. Giao thức của nó, RFB, được công bố thành RFC 6143 nên có thể đọc và đối chiếu trực tiếp [8]. Windows có sẵn Remote Desktop dựa trên RDP [5]. Còn TeamViewer hay AnyDesk nổi tiếng nhờ nối được hai máy ở hai mạng khác nhau qua máy chủ của hãng.

Đồ án không tìm cách thay thế những công cụ đó. Nhóm chọn RFB làm mốc so sánh vì tài liệu công khai và vì cách tiếp cận gần nhất: cùng gửi điểm ảnh, cùng dùng TCP, thậm chí cùng cổng 5900. Bảng dưới đây đặt hai giao thức cạnh nhau.

Bảng 1.1. Giao thức của đề tài đặt cạnh RFB
Điểm so sánh	RFB (RFC 6143)	Đề tài
Ai khởi xướng khung hình	Client hỏi, Server trả lời	Server tự gửi theo nhịp
Phần hình được gửi	Các vùng đã thay đổi	Luôn cả màn hình
Sự kiện chuột	6 byte	15 byte
Sự kiện phím	8 byte	10 byte
Xác thực	Có thương lượng kiểu bảo mật	Chưa có
Cổng quen dùng	5900	5900 (đổi được)
Hai dòng về kích thước cho thấy giao thức của nhóm tốn byte hơn RFB. Đó là cái giá của việc dùng chung một kiểu phần đầu năm byte cho mọi thông điệp và dùng số nguyên bốn byte cho tọa độ. Đổi lại, bộ đọc chỉ có một nhánh xử lý duy nhất cho phần đầu. Với vài chục sự kiện mỗi giây, phần dư này chưa tới một kilobyte nên nhóm chấp nhận.

Dòng cuối cùng cũng đáng chú ý. Vì trùng cổng 5900, nếu máy đã cài sẵn một VNC Server thì chương trình của nhóm sẽ báo lỗi khi mở cổng; người dùng phải truyền số cổng khác qua tham số dòng lệnh.
1.3. Mục tiêu
Nhóm không đặt mục tiêu dạng “tìm hiểu về” mà chọn những điều có thể chạy thử để biết đạt hay chưa.

Bảng 1.2. Mục tiêu và cách kiểm chứng
Mục tiêu	Biết là đạt khi	Xem ở
Hai máy hiểu nhau qua một giao thức tự thiết kế	Gửi rồi nhận lại đúng cả năm loại thông điệp	2.2; 3.5
Xem và điều khiển được máy kia	Gõ ở Client, chữ hiện trên Server	3.6
So sánh được GZIP với JPEG	Có số liệu cùng điều kiện đo	3.7
Dữ liệu xấu không làm sập Server	Gửi dữ liệu sai, Server vẫn đón người tiếp theo	3.5.2
Kiểm thử không cần màn hình	build.sh chạy hết ở chế độ headless	3.5.1
1.4. Phạm vi
Những việc dưới đây được loại ra ngay từ đầu để đồ án vừa sức một học phần:
- Vượt qua bộ định tuyến để nối hai mạng khác nhau. Người dùng phải tự biết địa chỉ IP của máy kia.
- Phục vụ nhiều người xem cùng lúc, hoặc chọn một trong nhiều màn hình.
- Truyền tiếng, chép tệp, dùng chung bộ nhớ tạm, lăn con lăn chuột.
- Mã hóa và mật khẩu. Đây là thiếu sót nghiêm trọng nhất, được phân tích riêng ở mục 2.6.
1.5. Cách làm và phân công
Mã nguồn được chia thành sáu phần nhỏ, mỗi phần gắn với một Issue và một Pull Request trên GitHub. Mã được viết trước ở một kho cũ rồi mới đưa sang kho nộp bài theo từng phần để các thành viên đọc và duyệt; nhánh main bị khóa nên không ai đẩy thẳng lên được. Bảng 1.3 ghi lại phần việc của từng người.

Bảng 1.3. Phân công trong nhóm
Thành viên	Phần việc	Trên GitHub
Nguyễn Toàn Quân (nhóm trưởng)	Mã nguồn, kiểm thử, chạy thử	Issue 1–6, Pull Request 10–15
Lê Trường Tấn	Chương 1, 2; slide 1–5; duyệt mã	Issue 7
Nguyễn Thanh Minh	Mục 3.1–3.4; slide 6–9; duyệt mã	Issue 8
Trần Thành Đạt	Mục 3.5–3.7, Chương 4; slide 10–14	Issue 9
1.6. Bố cục báo cáo
Chương 2 không trình bày lại lý thuyết trong sách mà đi theo các câu hỏi nhóm phải trả lời trước khi viết mã, mỗi câu hỏi kéo theo một mẩu lý thuyết. Chương 3 đi từ thiết kế, qua các đoạn mã khó, tới phần thử lỗi và đo đạc. Chương 4 nhìn lại những gì làm được và những lỗi còn để lại.
CHƯƠNG 2. CƠ SỞ LÝ THUYẾT
2.1. Chọn TCP hay UDP?
Câu hỏi đầu tiên là chọn giao thức vận chuyển. Thay vì so sánh chung chung, nhóm liệt kê ba loại dữ liệu mà chương trình phải gửi rồi tự hỏi: nếu mất một phần thì sao, và nếu đến sai thứ tự thì sao.

Bảng 2.1. Hậu quả khi dữ liệu bị mất hoặc sai thứ tự
Dữ liệu	Nếu mất	Nếu sai thứ tự
Một mẩu của khung hình	Hỏng cả khung vì không giải nén được	Hỏng cả khung
Sự kiện nhả chuột	Máy kia coi như đang kéo mãi	Bấm thành kéo
Sự kiện phím	Thiếu chữ, hoặc phím bị giữ	Chữ bị đảo
Hai trong ba loại dữ liệu không chịu được mất mát. Riêng khung hình thì có thể bỏ, nhưng phải bỏ nguyên khung chứ không thể bỏ một mẩu. Một khung GZIP ở cảnh văn bản dài khoảng 53 KB, tức khoảng 36 gói tin Ethernet. Nếu dùng UDP, nhóm sẽ phải tự đánh số mẩu, ghép lại, phát hiện thiếu và quyết định khi nào bỏ. TCP đã làm sẵn những việc đó: nó giao cho ứng dụng một dòng byte đủ và đúng thứ tự [2].

Cái mất khi chọn TCP là quyền quyết định bỏ dữ liệu. Khi một gói bị rơi, mọi thứ phía sau phải nằm chờ gói đó được gửi lại, kể cả khi khung hình ấy đã lỗi thời. Nhóm không can thiệp được vào phần này, chỉ có thể quyết định trước khi giao dữ liệu cho TCP. Ý này dẫn thẳng tới hàng đợi hai khung ở mục 3.4.3.

Một chi tiết nhỏ nhưng ảnh hưởng rõ là thuật toán Nagle. Nó trì hoãn các mẩu dữ liệu nhỏ với hy vọng gộp được vài mẩu vào một gói. Sự kiện chuột 15 byte rơi đúng vào nhóm bị trì hoãn, nên cả Server lẫn Client đều bật setTcpNoDelay(true) để tắt sự trì hoãn này [4].
2.2. Từ dòng byte đến thông điệp
Dùng TCP rồi lại nảy sinh câu hỏi thứ hai: bên nhận làm sao biết một thông điệp hết ở đâu? Nếu Client gửi liên tiếp hai sự kiện 15 byte, lần đọc đầu của Server có thể thu được 30 byte, hoặc 7 byte, hoặc bất cứ số nào ở giữa. Dữ liệu nén lại chứa đủ mọi giá trị từ 00 đến FF, nên cũng không thể dành riêng một byte làm dấu kết thúc.

Nhóm chọn cách báo trước độ dài. Byte đầu cho biết đây là loại gì, bốn byte tiếp theo cho biết phần thân dài bao nhiêu.

Hình 2.1. Bố cục chung của mọi thông điệp
Kiểu	Độ dài nội dung N	Nội dung
1 byte	4 byte, big-endian	N byte
Bảng 2.2 là các byte thật do lớp MessageCodec sinh ra, in dưới dạng thập lục phân.

Bảng 2.2. Byte thật của các thông điệp nhỏ
Thông điệp	Số byte	Nội dung (hệ 16)
HELLO, JPEG 70	11	01 00000006 00000001 02 46
MOUSE, nhấn nút trái tại (120, 480)	15	03 0000000A 01 00000078 000001E0 01
KEY, nhấn phím A	10	04 00000005 00 00000041
BYE	5	05 00000000
Lấy dòng MOUSE làm ví dụ: 03 là loại thông điệp; 00 00 00 0A báo thân dài 10 byte; 01 là hành động nhấn; 00 00 00 78 là x = 120; 00 00 01 E0 là y = 480; và 01 cuối cùng là nút trái. Bốn byte của mỗi số nguyên xếp theo chiều byte lớn đứng trước, vốn là cách ghi mặc định của DataOutputStream, nên hai máy khác loại bộ xử lý vẫn đọc ra cùng một số.

Phần báo độ dài cũng là chỗ dễ bị lợi dụng nhất, vì con số ấy do máy bên kia gửi sang. Nếu tin ngay và xin cấp bộ nhớ theo nó, chỉ cần năm byte là đủ làm sập chương trình. Vì vậy mọi độ dài âm hoặc lớn hơn 32 MiB đều bị coi là lỗi. Con số 32 MiB được chọn vì một khung hình 4K chưa nén, 3840×2160×3 byte, nặng khoảng 24,9 MB và vẫn lọt.
2.3. Lấy hình và giả lập thao tác bằng Robot
Java có sẵn lớp java.awt.Robot, ban đầu dành cho việc kiểm thử giao diện tự động [6]. Lớp này làm được cả hai đầu của bài toán: createScreenCapture() trả về ảnh màn hình, còn nhóm hàm mouseMove, mousePress, keyPress tạo ra thao tác như thể có người ngồi trước máy. Nhờ vậy nhóm không phải viết mã riêng cho Windows hay Linux.

Dùng Robot thì phải chấp nhận những ràng buộc sau, đều ảnh hưởng tới cách viết chương trình:
- Máy không có màn hình thì không tạo được Robot. Bộ kiểm thử vì thế không được phép phụ thuộc vào nó, và nhóm phải tách phần chụp, phần điều khiển ra sau hai interface.
- Phím được gọi bằng mã VK, ví dụ 65 là phím A, chứ không phải bằng ký tự. Muốn có chữ “ấ” thì máy Server phải đang bật bộ gõ tiếng Việt.
- Trên Windows, cửa sổ xin quyền quản trị nằm ở một vùng riêng; Robot không chụp hay bấm vào đó được.
2.4. Nén khung hình
2.4.1. GZIP và đặc điểm của màn hình máy tính
Bên trong GZIP là thuật toán DEFLATE. Nó tìm những đoạn byte đã gặp trong 32 KB gần nhất và thay bằng một lời nhắc “lùi lại bao xa, chép bao nhiêu”, sau đó mã hóa kết quả bằng bảng Huffman [1].

Cách làm này hợp với màn hình làm việc một cách bất ngờ. Một hàng điểm trắng trong cửa sổ soạn thảo rộng 1366 điểm gồm 4098 byte FF giống hệt nhau. DEFLATE cho phép mỗi lời nhắc chép tối đa 258 byte, nên cả hàng chỉ còn khoảng mười sáu lời nhắc. Cửa sổ 32 KB lại chứa được gần tám hàng, nên những hàng chữ có hình dạng lặp lại cũng được tận dụng.

Đặc điểm đó biến mất khi trên màn hình là phim hay ảnh chụp. Hai điểm cạnh nhau nhìn thì cùng màu nhưng giá trị lệch nhau một vài đơn vị, chuỗi lặp dài không còn, và GZIP gần như bó tay. Kết quả đo ở mục 3.7 cho thấy khoảng cách giữa hai trường hợp lên tới hơn hai mươi lần.
2.4.2. JPEG và chữ trên màn hình
JPEG đi theo hướng ngược lại: chấp nhận sai lệch miễn là mắt khó nhận ra. Ảnh bị cắt thành ô 8×8, mỗi ô được viết lại thành tổng của các dao động từ chậm đến nhanh, rồi các dao động nhanh bị làm tròn mạnh tay, phần lớn thành số không [9]. Tham số chất lượng quyết định làm tròn mạnh đến mức nào.

Chữ đen trên nền trắng là trường hợp xấu của phương pháp này. Mép chữ là một bước nhảy đột ngột, muốn mô tả phải cần nhiều dao động nhanh, đúng thứ mà JPEG muốn vứt bỏ. Hậu quả là quanh nét chữ xuất hiện các vệt mờ, và ô chứa chữ tốn nhiều byte hơn ô chứa một mảng màu chuyển dần. Điều này giải thích một kết quả thoạt nhìn khá lạ ở Bảng 3.5: với chất lượng 50, JPEG nén cảnh chuyển động tốt hơn cảnh văn bản.

Từ hai mục trên, nhóm quyết định không chọn sẵn một phương pháp mà để Client yêu cầu ngay trong thông điệp HELLO.
2.5. Nhiều việc cùng lúc
2.5.1. Vì sao một luồng không đủ
Cách viết đơn giản nhất là một vòng lặp: chụp, nén, gửi, rồi quay lại. Cách này hỏng ở hai chỗ. Khi mạng nghẽn, lệnh gửi đứng im và việc chụp cũng đứng theo. Tệ hơn, trong lúc đứng im chương trình không đọc được cú bấm chuột nào.

Do đó mỗi việc được giao cho một luồng, và hai luồng chụp – gửi trao đổi qua một hàng đợi có giới hạn. ArrayBlockingQueue của Java lo phần khóa và đánh thức [3], còn nhóm phải trả lời câu hỏi khó hơn: khi hàng đợi đầy thì ai phải nhường? Trong bài toán in ấn, bên tạo dữ liệu nên đứng chờ. Với màn hình thì khác, một khung cũ nửa giây không còn giá trị gì nữa, nên khung cũ phải bị vứt đi.
2.5.2. Hai quy tắc ở phía Client
Quy tắc thứ nhất do Swing đặt ra: chỉ luồng giao diện mới được động vào cửa sổ. Luồng nhận mạng vì vậy chỉ cất ảnh vào một biến rồi nhờ luồng giao diện vẽ lại. Quy tắc thứ hai do nhóm tự đặt: mỗi lần ghi ra socket phải ghi trọn một thông điệp trong khối synchronized. Nếu bỏ quy tắc này, năm byte đầu của một phím có thể chen vào giữa một sự kiện chuột, và từ đó về sau Server hiểu sai toàn bộ.
2.6. Nhìn chương trình bằng con mắt kẻ xấu
Một chương trình cho phép người lạ gõ phím lên máy mình thì về bản chất không khác phần mềm gián điệp là mấy; khác biệt nằm ở sự đồng ý và các lớp bảo vệ. Nhóm tự liệt kê những cách phá và đối chiếu với mã hiện có.

Bảng 2.3. Các kiểu tấn công và tình trạng hiện tại
Kẻ xấu làm gì	Chương trình hiện tại
Gửi độ dài khổng lồ để làm tràn bộ nhớ	Chặn được, giới hạn 32 MiB
Gửi dữ liệu rác để làm sập Server	Chặn được, chỉ hỏng phiên đó
Nối vào rồi điều khiển máy	Chưa chặn, không hỏi mật khẩu
Nghe lén để đọc phím gõ và màn hình	Chưa chặn, dữ liệu không mã hóa
Nối vào rồi im lặng để chiếm chỗ	Chưa chặn, xem mục 3.5.2
Theo dõi mà chủ máy không hay biết	Chưa chặn, chỉ có một dòng ghi ở cửa sổ lệnh
Bốn trong sáu dòng còn bỏ ngỏ. Vì thế khi khởi động, ServerMain in ra hai dòng cảnh báo rằng đường truyền không được mã hóa và ai cũng có thể kết nối. Chương trình chỉ nên chạy trong mạng riêng, và Server nên được tắt ngay khi dùng xong.
Tài liệu tham khảo dùng trong Chương 1 và Chương 2
[1] Deutsch, P. (1996). DEFLATE Compressed Data Format Specification version 1.3. RFC 1951, IETF.

[2] Eddy, W. (Ed.) (2022). Transmission Control Protocol (TCP). RFC 9293, IETF.

[3] Goetz, B. et al. (2006). Java Concurrency in Practice. Addison-Wesley.

[4] Harold, E. R. (2013). Java Network Programming, 4th edition. O’Reilly Media.

[5] Microsoft. Understanding Remote Desktop Protocol (RDP). https://learn.microsoft.com/en-us/troubleshoot/windows-server/remote/understanding-remote-desktop-protocol

[6] Oracle. Java SE 21 API Specification: java.awt.Robot. https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/Robot.html

[7] Richardson, T., Stafford-Fraser, Q., Wood, K. R. & Hopper, A. (1998). Virtual Network Computing. IEEE Internet Computing, 2(1), 33–38.

[8] Richardson, T. & Levine, J. (2011). The Remote Framebuffer Protocol. RFC 6143, IETF.

[9] Wallace, G. K. (1992). The JPEG still picture compression standard. IEEE Transactions on Consumer Electronics, 38(1), xviii–xxxiv.
