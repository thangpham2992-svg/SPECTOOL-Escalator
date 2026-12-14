## V35 — 1000 mm balustrade / Polyurethane handrail

- Default for new and VN Default configurations: 1000 mm rectangular glass balustrade (8 mm nominal inclined glass; Sales Manual Table 7-2 also lists 10 mm newel) and black Polyurethane No. 5001. Outdoor defaults to black No. 5301 according to Sales Manual colour table.
- Horizontal steps: default 2; VN Default selects 3 when HE > 6000 mm. Reject 1.5 steps and require 3 above 6000 mm. At exactly 6000 mm, accept 2 or 3 (consistent with the existing EN check; Table 7-2 uses strict < and >). Preserve prior JSON selections and flag invalid values. The 35° rise limit remains 6000 mm.
- Per-column blocking checks regardless of selected Code: 1000 mm balustrade, valid environment-specific polyurethane handrail code (including antibacterial PU indoor/semi-outdoor). Retain previous JSON selections so invalid legacy values are explicitly flagged.
- This is the requested Series u configuration rule referencing Table 7-2, not a claim that TCVN 6397-1:2020 universally prohibits 900 mm or rubber. No declaration of full EN115 compliance. Existing Outdoor/EN restrictions remain.

## V34 — Manufacturer name / pit rough-opening note

- Manufacturer: MITSUBISHI ELECTRIC in all exports.
- Add the requested rough-opening note under the pit dimensions label in the same cell; English translation in bilingual mode. Preserve dimensions, units and all other calculation and print rules.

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

# ESC SpecTool — Series u

**Version:** v0.31-beta (GitHub-ready package) · Internal use only.

WebApp lập đặc tính kỹ thuật thang cuốn, dựa trên V27. Chạy tĩnh, không cần npm, Node.js, CDN hoặc build.

Mặc định dự án mới: góc nghiêng 35°, 2 bậc ngang. Các cấu hình đã lưu giữ nguyên lựa chọn.

## Chạy offline

Giữ nguyên cấu trúc thư mục. Mở `index.html` bằng Chrome hoặc Edge. Thư mục `library/` phải nằm cùng cấp với `index.html`. Nút Nạp mẫu sử dụng dự án minh họa, không dùng tên dự án thực tế.

## Đưa lên GitHub

1. Tạo repository **Private**, ví dụ `esc-spectool`, trong tài khoản/tổ chức đã được công ty cho phép.
2. Giải nén ZIP. Upload toàn bộ nội dung bên trong (không upload nguyên ZIP); `index.html` và `library/` nằm tại root của repository. Dùng Git nếu giao diện upload không giữ cấu trúc thư mục hoặc file ẩn.
3. Commit với thông điệp `Initial ESC SpecTool v0.31-beta`. Có thể tạo tag `v0.31-beta`.
4. Không đưa file Excel/PDF nguồn, JSON dự án thực tế, tài khoản, mật khẩu hoặc token vào repository. `.gitignore` hỗ trợ loại bỏ các file này, nhưng không bảo vệ file đã commit hoặc upload thủ công.

## Triển khai thử nghiệm (chỉ khi được phê duyệt)

Webapp không cần build. Thư mục xuất bản tĩnh là thư mục chứa `index.html` và `library/`. Không tự bật GitHub Pages hoặc triển khai public. Nếu dùng Cloudflare Pages, kết nối private repo và chọn cấu hình web tĩnh (không build; output là root). Thiết lập xác thực và kiểm tra mọi URL triển khai, kể cả URL mặc định, preview và tài nguyên ảnh, trước khi cấp quyền truy cập. Nếu chưa bảo vệ được toàn bộ đường dẫn, không phát hành online.

## Bảo mật và quyền sử dụng

- Đây là bản beta phục vụ lưu trữ private/offline, **không phải bản online đã được bảo mật**.
- Rule Engine, database và ảnh được gửi về trình duyệt; người có quyền truy cập có thể xem/sao chép bằng DevTools. Private repo không bảo vệ frontend đã triển khai.
- Một số ảnh và rule có nguồn từ tài liệu nội bộ của hãng. Chỉ upload khi chính sách công ty cho phép lưu trữ trên GitHub; không cấp quyền cho người ngoài. Không cấp giấy phép mã nguồn mở cho tài sản của hãng.
- Muốn bảo vệ rule/database khi online, cần tách backend (ví dụ Workers), xác thực và phân quyền server-side; chưa thực hiện trong gói này.
- Kết quả kích thước, phản lực và cấu hình đặc biệt cần xác nhận theo hồ sơ kỹ thuật nhà máy trước khi sử dụng chính thức.

## Cấu trúc

```text
index.html          # UI, database, engine, export
library/            # ảnh option và manifest
README.md           # hướng dẫn sử dụng/triển khai
CHANGELOG.md        # lịch sử phiên bản
.gitignore          # loại trừ file nguồn/dữ liệu dự án
.gitattributes      # chuẩn hóa kết thúc dòng
```

## Kiểm tra trước release

Kiểm tra đủ Type/góc nghiêng/HE/FC/trụ giữa, dữ liệu JSON, option, Excel tiếng Việt/song ngữ, PDF và mobile; đối chiếu bản vẽ nhà máy với phản lực đặc biệt. Gói này không thay đổi engine hoặc export V19.

## V20: Kích thước ô chờ
- Đơn: W1 + 100 mm. Song song: W1 + W1 bên cạnh + 100 mm. So le: W1 + W1 bên cạnh + 150 mm. Mặc định thang bên cạnh cùng loại; có thể chọn khác loại. Đây là tổng bề rộng ô chờ cho một cặp, không nhân theo số lượng thang.
- Mã Model giữ mã chính thức Sales Manual (ví dụ U1JSE (S1000)), in đậm trong giao diện và bản xuất.

## V21: Copy Spec và bao che

- Copy Spec: chọn cột nguồn/đích bất kỳ; giữ tên thang, tòa nhà, cụm và số T/I.
- Bao che mặc định Nhập khẩu khi tạo mới/thêm cột; giữ dữ liệu bao che đã lưu khi nạp JSON.


### V23 – Nguồn phản lực
Tự tính theo Excel Calculate. Công thức dùng TG + 100 mm như E38=B26, khác khoảng cách gối đỡ TG + 250 mm trên catalogue. Kết quả dùng cho dự toán/spec; đối chiếu bản vẽ nhà máy trước thiết kế kết cấu. Khi xuất chi tiết, 30° có trụ giữa cần LA thực tế, 35° có trụ giữa cần số liệu bản vẽ. Không xuất phản lực nếu không bật Thông số chi tiết.

## Hố Pit (V24)
- Mặc định Có pit; chiều rộng theo bố trí, chiều dài = TK thực tế + 2100 + 50 mm, sâu 1100 mm theo F15/F27 của Excel Calculate.
- Non-pit không xuất kích thước pit; cần xác nhận layout.
- JSON phiên bản cũ chưa có pitMode sẽ dùng Có pit và chiều sâu theo Calculate, không dùng chiều sâu nhập tay cũ.

## V25
- MM = TG + 100 cố định; JSON cũ không còn áp dụng gap tùy chỉnh.
- Tầng phục vụ: nhập tầng dưới - tầng trên; chiều chạy Auto theo số lượng (chẵn: hai chiều, lẻ: lên), có thể chọn Lên/Xuống.
- Bôi đậm mã tính năng, vật liệu và ký hiệu kỹ thuật trong bản xuất.
