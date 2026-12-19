<p align="center"><img src="logo.png" width="96" alt="Logo"></p>

# Soạn Hợp đồng Xây dựng

Phần mềm soạn hợp đồng xây dựng, hồ sơ đấu thầu và tiến độ thi công theo pháp luật hiện hành (Luật Xây dựng, Luật Đấu thầu, NĐ 210/2026, mẫu hợp đồng QĐ 1040/QĐ-BXD). Chạy trên máy, không cần mạng, không thu thập dữ liệu người dùng.

## Tải về — bản mới nhất 1.7.5

Link dưới đây luôn trỏ tới bản mới nhất, không đổi khi có phiên bản mới.

| Tệp | Dung lượng | Link tải |
|---|---|---|
| Gói cài đặt (.zip, gồm tệp cài, hướng dẫn) — **nên dùng** | 17 MB | [SoanHopDongXayDung.zip](https://github.com/tuyentvtkthainguyen/soan-hop-dong-xay-dung/raw/main/SoanHopDongXayDung.zip) |
| Tệp cài đặt (.exe) | 26 MB | [SoanHopDongXayDung-Setup.exe](https://github.com/tuyentvtkthainguyen/soan-hop-dong-xay-dung/raw/main/SoanHopDongXayDung-Setup.exe) |
| Hướng dẫn sử dụng | 19 KB | [huong-dan-su-dung.html](https://github.com/tuyentvtkthainguyen/soan-hop-dong-xay-dung/raw/main/huong-dan-su-dung.html) |

Bản cũ 1.7.3 vẫn giữ để tham khảo: [zip](https://github.com/tuyentvtkthainguyen/soan-hop-dong-xay-dung/raw/main/SoanHopDongXayDung-1.7.3.zip), [exe](https://github.com/tuyentvtkthainguyen/soan-hop-dong-xay-dung/raw/main/SoanHopDongXayDung-Setup-1.7.3.exe).

### Có gì mới ở 1.8.2
- Mẫu hợp đồng chính thức theo **Quyết định số 1040/QĐ-BXD ngày 26/6/2026** (hiệu lực 01/7/2026), đủ 7 Phụ lục: lập báo cáo nghiên cứu khả thi, thiết kế, quản lý dự án, giám sát, khảo sát, thi công, EPC. Các mục [Ghi cụ thể…] có dữ liệu được điền tự động.
- Tải văn bản pháp luật lên làm căn cứ (PDF kể cả bản scan, Word, ảnh, .txt): tự nhận số hiệu, ngày, cơ quan ban hành, tên văn bản và soạn câu căn cứ; đọc ngay trên máy, không gửi dữ liệu đi.
- Bổ sung căn cứ NĐ 217/2026/NĐ-CP, NĐ 212/2026/NĐ-CP.

### Bản 1.8.1
- Nút **Cập nhật** trong phần mềm: kiểm tra `version.json` trên kho này, tải bộ cài, kiểm tra SHA-256 rồi tự cài và mở lại.

### Bản 1.8.0
- Mẫu hợp đồng thi công NĐ 210/2026 dạng e-HSMT: trang bìa, mục lục, Phần 1 thông tin giao dịch, Phần 2 căn cứ, Phần 3 Điều kiện chung 27 điều, Phần 4 Điều kiện cụ thể.
- Hỗ trợ nhà thầu liên danh: thành viên, tỷ lệ giá trị, tài khoản nhận tạm ứng, khung ký từng thành viên.
- Chọn Ông/Bà cho người đại diện.

### Bản 1.7.7
- Căn cứ pháp lý ghi rõ cơ quan ban hành và nội dung (quy định về…, về việc…); nhắc khi căn cứ tự nhập còn thiếu nội dung.
- Bảo đảm thực hiện hợp đồng chỉ áp dụng khi đấu thầu, chào hàng cạnh tranh, mua sắm trực tiếp; chỉ định thầu không ghi số tiền bảo đảm.

### Bản 1.7.6
- Chọn ngân hàng từ danh sách tích hợp sẵn (49 ngân hàng, tên mới sau tái cơ cấu) và chọn chi nhánh theo 34 tỉnh, thành phố; tự điền ô “Tại ngân hàng”.
- Nút đổi thông tin Bên A ↔ Bên B.

### Bản 1.7.5
- Chọn số lần thanh toán hợp đồng: theo giai đoạn thi công, chia đều, hoặc hằng tháng theo khối lượng hoàn thành; tự giữ lại đợt cuối sau bảo hành/quyết toán.
- Bộ cài tạo được lối tắt trên Desktop và Start Menu (bản trước bị lỗi khi tên có dấu tiếng Việt).

### Bản 1.7.4
- Lấy dữ liệu báo giá từ nhiều trang tính (sheet) của file dự toán cùng lúc; mỗi trang thành một hạng mục.

## Cài đặt

1. Tải gói .zip, giải nén, bấm đúp **SoanHopDongXayDung-Setup-1.8.1.exe**, chọn **Yes**.
2. Nếu Windows hiện *"Windows protected your PC"*: bấm **More info** → **Run anyway**. Cảnh báo xuất hiện vì phần mềm chưa có chữ ký số.
3. Không cần quyền quản trị. Cài hàng loạt không hỏi: chạy tệp cài với tham số `/S`.

Yêu cầu: Windows 10/11, có Microsoft Edge (có sẵn) hoặc Google Chrome.

## Tính năng chính

- Hợp đồng thi công, tư vấn, thiết bị, nội thất, mua sắm hàng hóa; theo mẫu Bộ Xây dựng hoặc mẫu rút gọn.
- Đọc quyết định (PDF, Word, ảnh chụp, bản scan) để tự điền thông tin; chuyển bản scan sang Word.
- Lấy khối lượng, đơn giá từ file dự toán (.xlsx, .csv) để lập báo giá.
- Biên bản thương thảo, tạm ứng nhiều lần, bảo lãnh, Mẫu 03.a, nghiệm thu, bàn giao, thanh lý.
- Bảng tiến độ thi công có nhắc việc; thư viện văn bản pháp luật có cảnh báo hiệu lực.

## Kiểm tra tệp tải về (SHA-256, bản 1.7.5)

- SoanHopDongXayDung-Setup.exe: `2167ba35d47b1c6f9982f15361c0c5bf2f22630f3a88c8b7db3ca33d295a3b59`
- SoanHopDongXayDung.zip: `c43568bf353af6dc938447de21900a1e00adfd50412584f68f4035c4e0554e41`

## Bản quyền thành phần

Đi kèm pdf.js (Mozilla), tesseract.js-core và dữ liệu tessdata_best tiếng Việt, đều theo giấy phép Apache 2.0.

© 2026 Vũ Xuân Tuyến

### Phát hành bản mới (cho người bảo trì)
Cập nhật đồng thời `SoanHopDongXayDung-Setup.exe` và `version.json` (version, sha256, size, notes). Nút Cập nhật trong phần mềm chỉ cài khi mã SHA-256 khớp.
