# Báo cáo doanh thu

Trang web làm **Báo cáo doanh thu + Doanh số nhân viên** chạy hoàn toàn trong trình duyệt, cùng quy tắc với script `bao_cao_doanh_thu.py`: chọn 4 file SR, VP, TRADE, SÀN (thêm file báo cáo tháng trước để giữ đúng mẫu), chọn tháng, bấm **Làm báo cáo**. Kết quả là 2 file Excel:

- `BAO_CAO_DOANH_THU_NGUYEN_VU_T<tháng>_<năm>.xlsx`: sheet BÁO CÁO DOANH THU và NHÂN VIÊN
- `DU_LIEU_DA_XU_LY_T<tháng>_<năm>.xlsx`: sheet SHOWROOM, VP, TRADE đã xử lý

File dữ liệu **không được tải lên máy chủ nào**; mọi phép tính chạy ngay trên máy người dùng. Repo này chỉ chứa mã nguồn, không chứa dữ liệu bán hàng.

## Kết nối thư mục (Chrome hoặc Edge trên máy tính)

Bấm **Kết nối thư mục**, chọn thư mục lớn chứa dữ liệu. Trang tự quét cả các thư mục con và nhận file theo tên (có dấu hay không dấu đều được; nếu trùng loại thì lấy file mới sửa gần nhất):

| Loại | Tên file cần có |
|---|---|
| Showroom | chữ `SR` đứng riêng, ví dụ `SR.xlsx`, `SR T11.xlsx` |
| Văn phòng | chữ `VP` |
| Trade | chữ `TRADE` |
| Sàn TMĐT | chữ `SAN` hoặc `SÀN` |
| File mẫu (không bắt buộc) | `BAO_CAO_THANG_TRUOC.xlsx`, hoặc báo cáo cũ `BAO_CAO_DOANH_THU_..._T10_2026.xlsx` (tự lấy bản gần nhất không sau tháng đang làm) |
| Cùng kỳ năm trước (không bắt buộc) | `BAO_CAO_CUNG_KY_NAM_TRUOC.xlsx` |
| Logo (không bắt buộc) | `logo.png` |

Trang tính luôn và lưu 2 file kết quả vào thư mục đã chọn, nên tháng sau file báo cáo này tự được dùng làm mẫu. Lần sau mở trang, bấm **Dùng lại thư mục** là chạy tiếp.

Trình duyệt khác (Safari, Firefox, điện thoại) vẫn chọn từng file hoặc kéo nhiều file vào cùng lúc như bình thường, rồi bấm nút **Tải**.

## Đưa lên GitHub Pages

1. Tạo repo mới trên GitHub, tải `index.html` và `README.md` lên.
2. Vào **Settings → Pages**, phần *Build and deployment* chọn **Deploy from a branch**, branch `main`, thư mục `/ (root)`, bấm **Save**.
3. Sau 1-2 phút, link có dạng `https://<tên-tài-khoản>.github.io/<tên-repo>/`.

## Sửa danh sách nhân viên / kế hoạch

Mở `index.html`, tìm `CẤU HÌNH` (phần `const CFG = {`): sửa `SHOWROOM_EMPLOYEES`, `OFFICE_EMPLOYEES`, `FIXED_KE_HOACH` giống như trong file `.py`.

`index.html` đã gộp sẵn thư viện SheetJS 0.18.5 và ExcelJS 4.4.0, mở trực tiếp bằng Chrome/Edge là chạy, không cần mạng.
