# Kiểm tra sau khi đơn giản hóa dự án

## Kiểm tra bàn giao ngày 29/12/2026

- Môi trường: Windows, SDK cài đặt `11.0.101`; có reference pack .NET 10.
- Build solution với target `net10.0` của cả ba ứng dụng thành công: **0 lỗi, 0 cảnh báo**.
- Lệnh kiểm tra được chạy từ thư mục tạm ngoài repository để CLI chọn SDK 11, giữ nguyên `global.json` của project:

  ```powershell
  # Working directory khi kiểm tra: thư mục TEMP của Windows
  dotnet build 'D:\Homework\DotNet\Submit\.NET-Submission\ShoesShop.slnx' --no-restore --nologo
  ```

- Lệnh `dotnet build` thông thường chạy từ repository vẫn bị chặn trên máy này vì `global.json` yêu cầu dòng SDK 10.0 nhưng máy chỉ có SDK 11. Cần cài SDK 10 để dùng đúng quy trình hướng dẫn trong README.
- Lần kiểm tra này dùng dependency đã restore sẵn; chưa xác nhận restore trên máy mới, chạy demo trên trình duyệt hoặc kết nối SQL Server LocalDB. Kết quả chạy chức năng dưới đây là báo cáo lịch sử, không phải kết quả mới.

## Báo cáo lịch sử ngày 01/11/2026

Ngày kiểm tra: 01/11/2026.

- Solution chỉ còn ba web project Razor Pages, Blazor và MVC; mỗi bài tự chứa Models, Data, Services và migrations, không tham chiếu project khác.
- Build solution thành công: 0 lỗi, 0 cảnh báo.
- Đã chạy riêng từng ứng dụng với database SQLite riêng: danh mục/lọc/phân trang, đăng ký/đăng nhập, thêm giỏ hàng, đặt hàng, xem đơn hàng, sửa hồ sơ và đăng nhập/truy cập các trang quản trị đều hoạt động.
- Đã kiểm tra migrations của từng project: model khớp migration; SQL tạo ra giống cấu trúc trước khi tách. Giữ nguyên ID migration ban đầu để dùng tiếp các database đã tạo.

Project kiểm thử, các script kiểm thử và phụ thuộc test runner đã được gỡ theo scope. Các bước chạy thử cơ bản nằm trong README. Script `scripts/run-dev.sh` chỉ dùng khởi động ứng dụng tùy chọn trên Linux.

Môi trường hiện tại là Linux nên chưa trực tiếp chạy Visual Studio/MSSQLLocalDB trên Windows. LocalDB vẫn là cấu hình mặc định khi mở từng bài trong Visual Studio; không thay đổi tên database hay dữ liệu cũ.
