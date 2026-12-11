# Thiết kế UI/UX Lilikan (HTML)

Tạo lúc: 02/12/2026; xuất lại 11/12/2026  
Nguồn: canvas thiết kế "Lilikan · Thiết kế UI/UX" trong Claude, bản 1796984890-b3ff.  
Dành cho: các tài khoản cần xem thiết kế mà không mở được canvas.

## Có gì trong thư mục

| Thư mục, tệp | Nội dung |
|---|---|
| `index.html` | Mục lục 53 bảng, nhóm theo trang của canvas. Mở tệp này trước. |
| `html/` | Mỗi bảng một tệp HTML tĩnh, đánh số theo thứ tự trên canvas. Mở thẳng bằng trình duyệt, không cần cài gì. |
| `nguon/` | Mã nguồn `.dc.html` của từng bảng và `canvas.json` (vị trí, kích thước, trang). |

## Cách đọc

- **HTML tĩnh** là ảnh chụp DOM sau khi bảng dựng xong: đủ bố cục, chữ, màu, icon SVG; đã bỏ JavaScript. Dropdown, tab, nút bước… không bấm được, mỗi bảng chỉ giữ trạng thái mặc định khi mở. Font Source Serif 4 tải từ Google Fonts; không có mạng thì trình duyệt dùng font thay thế.
- **Mã nguồn `.dc.html`** chứa đủ logic và mọi trạng thái (các bước, tab, chủ đề, dữ liệu mẫu) trong `renderVals()` và các khối `<sc-if>`, `<sc-for>`. Tệp này cần runtime của canvas để hiển thị, nên mở trực tiếp bằng trình duyệt sẽ không ra giao diện; dùng nó để đọc khi cần trạng thái mà bản tĩnh không có.
- Trang **Đã ghép vào A0** là các bảng cũ đã gộp vào A0 (Trang tổng), và năm bảng nguồn M03, M03b, M06, M07, M08 chưa ghép (bản 02/12, trước khi chia lại mô-đun), cùng B1, B2, B3 là trang tĩnh tách từ A0. Giữ để tra cứu; A0 là bản hiện hành.
- Đặc tả và quyết định nằm ở repo tài liệu Lilikan (`docs/`); khi thiết kế và tài liệu lệch nhau, tài liệu `docs/hien-hanh` là nguồn chính.

## Danh sách bảng

### Trang tổng · 14 bảng

| # | Bảng | Tương tác ở bản gốc |
|---|---|---|
| 01 | [A0 · Trang tổng · navbar, thanh trạng thái, Thư viện kiểu Kệ (Truyện ở đầu, mục khác bên dưới) và trang Truyện, Timeline](html/01-A0-Trang-tong.html) | có |
| 04 | [A1.2 · Quyết định và lộ trình ghép · các chỗ đã chốt, hai cách trình bày Thư viện, thiết lập trong Cài đặt, thứ tự ghép](html/04-A1-2-Quyet-dinh-va-lo-trinh.html) |  |
| 09 | [A6 · Mô phỏng gợi ý Wiki · chậu mai của ông Bảy · 5 nhân vật, 7 chương · phiên bản + nhóm + gợi ý theo lô · số liệu cần](html/09-A6-Mo-phong-goi-y.html) |  |
| 10 | [A7 · Duyệt Wiki sau Chương · chậu cây vỡ ở Chương 20 · xuất hiện theo cảnh, hồ sơ mới, cập nhật, mệnh đề dùng chung, man](html/10-A7-Duyet-Wiki-sau-chuong.html) |  |
| 11 | [A8 · Mệnh đề không cần AI · chậu cây Ch.20–22, phù thủy, Đồ ma lệnh · danh sách và bộ lọc, lượt, ngụ ý, hai tầng, lồng,](html/11-A8-Menh-de.html) |  |
| 12 | [A9 · Hồ sơ Wiki · kiểu Hiện đại (sửa tại chỗ, gõ nhanh, dòng thay đổi) và Cổ điển · 8 mục lớn, mục nhỏ tự tạo, khung tài](html/12-A9-Ho-so-Wiki.html) |  |
| 13 | [A10 · Trang chọn bộ công cụ · cách viết + 13 gói thể loại, cấu trúc, phát hành xếp lớp · tinh chỉnh 4 phần nền, 10 mô-đun có phụ thuộc](html/13-A10-Bo-cong-cu.html) |  |
| 16 | [A13 · Phiên bản, nhánh và đăng tải · bản đồ Chương 12 (VI v1–v5 với 12 mốc gộp, nhánh C, EN v1–v3), bản chính chọn hoặc](html/16-A13-Phien-ban-va-luong-mo.html) |  |
| 17 | [A14 · Bộ định dạng vai trò · 11 ký hiệu (" ", nghiêng, - , Tên:, \[ \], { }, \| \|, \\ \\, < >, *…*, / /) gán vai trò, 4 bộ có](html/17-A14-Bo-dinh-dang-vai-tro.html) |  |
| 18 | [A15 · Soạn Wiki trong Soạn thảo · tab nhãn Wiki, Mục Wiki, Bản thảo / Điền trường, chuyển và sắp xếp mục giữa các khung,](html/18-A15-Soan-Wiki.html) | có |
| 33 | [A16 · Lịch hư cấu · bắt đầu từ “1”; nhiều bộ lịch theo khu vực; mốc thế giới và truyện bắt đầu; Cơ bản / Nâng cao; sự kiện lặp](html/33-A16-Lich-hu-cau.html) |  |
| 34 | [A17 · Ba trường hợp thời gian · ×100 (nơi chốn), 1 = 100 ngày (lịch), trùng sinh (mạch kể)](html/34-A17-Thoi-gian-dac-biet.html) |  |
| 35 | [A18 · Quan hệ Wiki × Wiki v3 · hai mức Cơ bản / Nâng cao · 16 họ, mạng, phả hệ, cấp bậc, cây kỹ năng, nơi chốn](html/35-A18-Quan-he-Wiki.html) |  |
| 50 | [A19 · Khung cửa sổ riêng (Ẩn, Phóng to/Thu gọn, Đóng) và các trạng thái sự cố · P-B16 giao diện sập, P-B17 mở lần hai, màn Chưa mở kho (chạy thử)](html/50-A19-Khung-cua-so-va-su-co.html) | có |

### Tổng quan · 10 bảng

| # | Bảng | Tương tác ở bản gốc |
|---|---|---|
| 02 | [A1.0 · Mục lục · các trang thiết kế và đầu mục trong từng trang](html/02-A1-0-Muc-luc.html) | có |
| 03 | [A1.1 · Nền tảng chung · token màu 5 chủ đề, navbar, thanh trạng thái, 6 loại điều khiển, khối và thẻ thu gọn được](html/03-A1-1-Nen-tang-chung.html) |  |
| 05 | [A1.2 (bản sao) · Quyết định và lộ trình ghép · các chỗ đã chốt, hai cách trình bày Thư viện, thiết lập trong Cài đặt, thứ tự ghép](html/05-A1-2-Quyet-dinh-va-lo-trinh-ban-sao.html) |  |
| 06 | [A3 · Form nhập liệu · ba tầng (phải điền · đoán sẵn · tùy chọn), bộ icon dùng chung, thành phần mới, 23 form (bản đầu A2](html/06-A3-Form-thiet-ke-lai.html) |  |
| 07 | [A4 · Bộ icon gắn mục · 106 icon, 9 nhóm cho Timeline, Wiki, Ý tưởng · bảng chọn F24 · quy tắc](html/07-A4-Bo-icon.html) |  |
| 14 | [A11 · Các dạng cửa sổ · menu, popover có ô lọc, cửa sổ vừa, cửa sổ lớn (bộ duyệt 154 hồ sơ Wiki), bảng lệnh, xác nhận, x](html/14-A11-Cac-dang-cua-so.html) |  |
| 15 | [A12 · Mẫu bộ chọn, bộ lọc · 11 mẫu chọn một (nút đoạn có icon, thẻ, Nhãn: giá trị, thanh nấc, ma trận, ô màu, bậc thang](html/15-A12-Mau-bo-chon.html) |  |
| 20 | [Hệ thiết kế · token, chữ, thành phần](html/20-He-thiet-ke.html) |  |
| 21 | [Trạng thái & ca khó · lỗi lưu, chỉ đọc, kho trống, khung phụ](html/21-Trang-thai.html) |  |
| 22 | [Kế thừa từ Altair · giữ, đổi, bỏ](html/22-Ke-thua-Altair.html) |  |

### Đối chiếu lưu ý repo · 1 bảng

| # | Bảng | Tương tác ở bản gốc |
|---|---|---|
| 28 | [Đối chiếu thiết kế với lưu ý trong repo · đã sửa, đạt, còn mở](html/28-R1-Doi-chieu-luu-y.html) |  |

### Luồng điều hướng · 9 bảng

| # | Bảng | Tương tác ở bản gốc |
|---|---|---|
| 36 | [F1 · Sơ đồ điều hướng · từ thanh điều hướng tới từng màn hình, trạng thái và số thao tác](html/36-F1-So-do-dieu-huong.html) | có |
| 37 | [F2 · Luồng thao tác chức năng · 79 chức năng, đường vào từng bước, hướng sửa](html/37-F2-Luong-thao-tac.html) | có |
| 38 | [F3 · Ma trận tạo, xem, sửa, xóa · 24 loại dữ liệu, thao tác còn thiếu và nơi đã thiết kế](html/38-F3-Ma-tran-CRUD.html) | có |
| 39 | [F4 · Mật độ màn hình · màn ngợp nút, ngợp chữ ở A0 và các bảng chưa ghép](html/39-F4-Mat-do-man-hinh.html) | có |
| 40 | [F5 · Nhóm việc · đợt hai: 16 nhóm, 126 việc, đánh dấu 36 mục chưa có](html/40-F5-Nhom-viec.html) | có |
| 41 | [F6 · Phần chạm dữ liệu · đối chiếu tài liệu; mọi mục thiếu đã có thiết kế ở F7, F8](html/41-F6-Du-lieu-chua-thiet-ke.html) | có |
| 42 | [F7 · Xóa Quyển, lưu trữ Quyển, gộp hồ sơ, chuyển kho · quyết định 02/12](html/42-F7-Xoa-Quyen-gop-ho-so.html) | có |
| 43 | [F8 · Các ca dữ liệu còn lại · đánh số theo loại Chương, xóa Chương, gỡ quan hệ, bỏ lịch, nhập tệp](html/43-F8-Ca-du-lieu-con-lai.html) | có |
| 44 | [F9 · Thư viện chức năng · thống kê sử dụng, gửi về trang quản lý, nhật ký cá nhân](html/44-F9-Thu-vien-chuc-nang.html) | có |

### Đã ghép vào A0 · 19 bảng

| # | Bảng | Tương tác ở bản gốc |
|---|---|---|
| 08 | [A5 · Wiki × Timeline · trạng thái, quan hệ, người biết theo mốc · góc nhìn Sự thật / Độc giả / POV / nhân vật · chạy thử · đã ghép vào A0](html/08-A5-Wiki-x-Timeline.html) |  |
| 19 | [Vỏ ứng dụng bản đầu · Thư viện kiểu Tủ sách đã thành tùy chọn trong A0 (giữ làm lịch sử)](html/19-Main.html) | có |
| 23 | [Vỏ ứng dụng tùy chỉnh · thiết lập đã chuyển vào Cài đặt của A0 (giữ làm bản xem trước) (chạy thử)](html/23-L1-Vo-tuy-chinh.html) | có |
| 24 | [Soạn thảo nhiều tab · đã ghép vào A0 (tab, 5 bố cục, khung Chính / Phụ / Tài liệu) (chạy thử)](html/24-L2-Studio-nhieu-tab.html) | có |
| 25 | [Quy tắc bố cục · thanh, vai trò khung, tab, chủ đề, kiểu trình bày, ngôn ngữ (thiết lập đã vào Cài đặt của A0)](html/25-L3-Quy-tac-bo-cuc.html) |  |
| 26 | [Bộ công cụ soạn thảo · đã ghép đủ vào A0 (thanh định dạng, Thêm có ghim, lưới Công cụ nâng cao)](html/26-T1-Bo-cong-cu.html) | có |
| 27 | [Quy tắc bộ công cụ · tầng lệnh, ma trận, thu gọn, ghim, bàn phím](html/27-T2-Quy-tac-bo-cong-cu.html) |  |
| 29 | [Cột công cụ · đã ghép đủ vào A0 (ray, Bản thảo phụ, Timeline cột, Wiki theo thẻ, Thêm công cụ)](html/29-T3-Cot-cong-cu.html) | có |
| 30 | [Quy tắc cột công cụ · 7 bảng, Timeline cột, phím tắt, cập nhật tài liệu](html/30-T4-Quy-tac-cot-cong-cu.html) |  |
| 31 | [P10 · Cài đặt bản trước · đã làm sạch vào A0 Trang tổng (chạy thử)](html/31-P10-Cai-dat.html) | có |
| 32 | [Danh mục cài đặt · nguyên tắc, khóa, nơi lưu, mốc, cập nhật tài liệu](html/32-P10b-Danh-muc-cai-dat.html) |  |
| 45 | [M03 · Ý tưởng · danh sách, ghi ý nhanh, ý tưởng cạnh bản văn · nguồn cho M1 (chạy thử)](html/45-M03-Y-tuong.html) | có |
| 46 | [M03b · Duyệt nhanh Ý tưởng · đưa ý thành hồ sơ Wiki hoặc bổ sung hồ sơ · nguồn cho M1 + M2 (chạy thử)](html/46-M03b-Duyet-nhanh.html) | có |
| 47 | [M06 · Tìm kiếm toàn kho · phạm vi, kết quả theo nguồn · nguồn cho N5 và trang Tìm kiếm của A0 (chạy thử)](html/47-M06-Tim-kiem.html) | có |
| 48 | [M07 · Ngôn ngữ và đối chiếu bản dịch · nguồn cho M10 (chạy thử)](html/48-M07-Ngon-ngu-doi-chieu.html) | có |
| 49 | [M08 · Hành trình viết · phiên viết, mục tiêu, sản lượng · nguồn cho M8 (chạy thử)](html/49-M08-Hanh-trinh-viet.html) | có |
| 51 | [B1 · Thư viện (kiểu Kệ) · tách từ A0, trang tĩnh, dữ liệu mẫu](html/51-B1-Thu-vien.html) |  |
| 52 | [B2 · Chi tiết Truyện · tách từ A0, trang tĩnh, dữ liệu mẫu](html/52-B2-Chi-tiet-truyen.html) |  |
| 53 | [B3 · Chi tiết Quyển · tách từ A0, trang tĩnh, dữ liệu mẫu](html/53-B3-Chi-tiet-quyen.html) |  |

## Cập nhật

Bản này không tự cập nhật theo canvas. Khi canvas đổi, xuất lại cả thư mục `html/` và `nguon/` cùng lúc để hai bên khớp nhau.
