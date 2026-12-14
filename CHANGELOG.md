## V33 — PDF print colors / clean header and footer

- Preserve dark-blue elevator headings, pale-blue section headings and bilingual text colors in print, even with Background graphics disabled in current Chromium.
- Empty all six CSS page margin boxes to suppress automatic browser date, title, URL and page numbers (Chromium 131+). A3 landscape, 10 mm margins unchanged. Older browsers: disable Headers and footers and enable Background graphics in the print dialog if needed.
- No changes to XLSX, calculations, logos, material or TI rules.

## V32 — Centered manufacturer logo / feature abbreviations

- XLSX: use Calibri 12 digit-width geometry to center maker logo under manufacturer text; HTML/PDF preview uses a block-centered logo.
- Preserve documented feature abbreviations in Vietnamese and bilingual exports; ESS, BLS and selected ESD included. Additional standard features export when explicitly selected; default unchanged.
- No changes to V31 calculation, materials or TI rules.

# V31 – SUS304 / Technical Inquiry

- Tick SUS304 theo từng cột; mặc định bỏ tick (SUS Default).
- Chuyển vật liệu inox sọc nhuyễn sang SUS304; giữ nguyên các vật liệu khác, không đổi nguồn bao che do khách hàng cung cấp.
- Tự thêm `TI for SUS304` vào T/I no., giữ các TI khác. Check Spec cảnh báo cần xác nhận nhà máy và nguồn cung bao che nhập khẩu.
- Không thay đổi engine kích thước và phản lực.

# V30 – Dry contact for CSB

- Thêm option CSB, mặc định không chọn, hiển thị trong bảng tính năng.
- Khi chọn: thêm TI for drycontact CSB vào T/I no., giữ TI khác; cảnh báo TI không chặn export.
- Không chọn ở mọi cột: không xuất dòng option.

# V29 – Double truss / Technical Inquiry

- FC1150, TG vượt giới hạn, không trụ giữa, không Outdoor: hiện lựa chọn Double truss.
- Áp dụng: T/I no. = Double truss – T/I (giữ số TI đã nhập); xuất dòng Double truss ngay sau FC. Đây là cấu hình đề xuất, cần xác nhận nhà máy.
- Không áp dụng: chặn xuất nếu chưa chọn trụ giữa. Khi cấu hình không còn thuộc điều kiện, tự bỏ Double truss.
- Không thay đổi giới hạn Extend/Shorten, mặc định 35°, công thức pit.

## V28 – Default 35°
- Mặc định góc nghiêng 35°, 2 bậc ngang khi tạo mới.
- Giữ nguyên dữ liệu đã lưu và cơ chế sao chép cột.
- Không thay đổi rule tính toán hoặc export.

## V27 – Calculate TJ/TK ranges
- Tra Database!Y2:AI27 theo Type, HE, góc và bậc ngang; Top và Bottom tra độc lập.
- MM = TG + 100; extend TJ tối đa trước, phần còn lại chuyển TK. Shorten TK theo range, chỉ viền nhựa; không shorten TJ.
- Cảnh báo riêng nếu vượt giới hạn chung Rev.G 4800/4400; chặn ngoài range Calculate.

## V26 – Pit export rows
- Dòng 38: Kích thước hố thang cuốn Rộng × Dài × Sâu (mm), theo cấu hình từng cột.
- Dòng 39: Loại Pit (Có/Không), gộp A:B, không có đơn vị.
- Không pit: không xuất kích thước giả; giữ cảnh báo xác nhận layout.

## V25 – Direction, fixed beam gap, bold technical codes
- Cố định MM = TG + 100 mm; bỏ input gap.
- Chiều chạy Auto: số lượng chẵn hai chiều, lẻ một chiều lên; cho phép chọn Lên/Xuống.
- Bold mã tính năng, mã vật liệu, ký hiệu kích thước trong Excel/PDF.

## V24 – Pit dimensions
- Có pit / Non-pit; gộp kích thước Rộng × Dài × Sâu.
- F15/F27: sâu 1100 mm; dài TK + 2100 + 50 mm, theo TK thực tế.
- Non-pit cần xác nhận layout; giữ chiều rộng ô chờ riêng khi có Non-pit.

## V23 – Excel Calculate reactions
- Phản lực theo F24, E33:E38, B41:B43 của ESC U SERIES CALCULATE(1).xlsx. E38 = B26 = TG + 100, khác nhãn TG + 250.
- Bỏ cảnh báo phản lực chung cho FC1150 và TJ/TK điều chỉnh; giữ kiểm tra cấu hình FC/trụ/TI.
- Không báo thiếu dữ liệu phản lực khi không xuất chi tiết; vẫn kiểm tra bố trí trụ và LA/LB sai nếu đã nhập.
- Giữ nhập phản lực theo bản vẽ tùy chọn; 35° có trụ giữa chưa có công thức Excel.

## V22 – Check Spec popup
- Compact check dialog; per-column jump, error focus and hidden-field reveal.
- Export checks use the same current validation; no change to ESC technical rules.

# Changelog

## v0.21-beta

- Thêm Copy Spec giữa hai cột bất kỳ.
- Bao che mặc định Nhập khẩu.

## v0.20-beta
- Gọn bảng nhập: chiều rộng bậc thang thay cho Type, mã Model in đậm.
- Tính và xuất tổng bề rộng ô chờ theo bố trí đơn/song song/so le; hỗ trợ cặp khác loại.
- Giữ rule và tài liệu V19 khác.


## v0.19-beta — GitHub-ready package
- Đóng gói root-level để upload repository, bổ sung hướng dẫn và Git metadata.
- Thay mẫu dự án thực tế bằng dữ liệu minh họa trung tính.
- Giữ nguyên UI, rule engine, thư viện và export V19.
- Chưa tách backend, chưa thiết lập xác thực hoặc triển khai online.

## V19
- Ẩn dòng optional feature khi tất cả các thang không lựa chọn.
- Giữ lựa chọn MON mặc định tắt; nếu chọn ở một thang, giữ dòng để thể hiện khác biệt.
