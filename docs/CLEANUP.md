# Cleanup đề xuất sau khi hoàn thành STEP Shoes

Danh sách dựa trên việc đọc source hiện tại. Các checkbox là việc có thể làm sau, chưa phải những thay đổi đã thực hiện. Ba ứng dụng độc lập là cấu trúc phục vụ bài tập; không bắt buộc hợp nhất để cleanup.

## 1. Môi trường và khả năng build — ưu tiên trước

- [ ] Cài .NET 10 SDK trên máy cần chạy/build. `global.json` yêu cầu `10.0.100`, `rollForward=latestFeature`; máy chỉ có SDK 11 sẽ không chạy được lệnh build thông thường từ repository. Giữ target `net10.0` nếu tiếp tục dùng nền tảng hiện tại.
- [ ] Sau khi cài đúng SDK, kiểm tra restore/build theo README và chạy demo trên Windows/LocalDB, rồi cập nhật `docs/VALIDATION.md`. Tài liệu đã ghi build kiểm tra ngày 29/12/2026 bằng SDK 11 từ thư mục tạm; báo cáo chạy chức năng vẫn là kết quả lịch sử ngày 01/11/2026 trên Linux.

## 2. Component thử nghiệm và phần dư template — ưu tiên cao

| Vị trí | Quan sát | Cleanup đề xuất |
| --- | --- | --- |
| `Blazor/BlazorShoesShop/Components/Layout/PullBar.razor` | Chỉ có ví dụ comment và khối `@code` rỗng, chưa thấy nơi nhúng | Xóa sau khi xác nhận không cần giữ bài luyện; hoặc hoàn thiện thành `SearchBar.razor` rồi thay form tìm kiếm trong MainLayout |
| `Blazor/BlazorShoesShop/Components/Layout/NavMenu.razor` và `.razor.css` | Menu template còn link Counter/Weather, chưa thấy được nhúng trong layout hiện tại | Kiểm tra tham chiếu rồi xóa cả component và CSS nếu không dùng |
| `Blazor/BlazorShoesShop/Components/Layout/ReconnectModal.razor`, `.razor.css`, `.razor.js` | Bộ reconnect của template, chưa thấy được nhúng; ứng dụng hiện dùng static SSR | Kiểm tra tham chiếu và loại cả bộ nếu không có kế hoạch dùng interactive server |
| `Razor/RazorShoesShop/Pages/Privacy.cshtml` và `.cshtml.cs` | Trang Privacy còn từ template | Viết nội dung phù hợp hoặc gỡ cả trang/PageModel nếu không cần route này |
| `MVC/MVCShoesShop/Views/Home/Privacy.cshtml` | View template, HomeController hiện không có action Privacy | Kiểm tra route/return View khác rồi gỡ nếu không dùng |

Trước khi xóa, tìm tên component, tên file, đường dẫn script và route trên toàn project. Việc không xuất hiện trong tìm kiếm tên đơn giản chưa chứng minh chắc chắn một file không được dùng.

## 3. Static assets chưa dùng — ưu tiên cao

- [ ] Rà soát `wwwroot/lib/bootstrap` trong cả ba ứng dụng. Layout hiện liên kết `css/shop.css`; chưa thấy tải Bootstrap trong các layout đang dùng.
- [ ] Rà soát `wwwroot/css/site.css`, `wwwroot/js/site.js` của MVC và Razor. Nếu không còn tham chiếu, có thể bỏ các file template này.
- [ ] Kiểm tra `Views/Shared/_Layout.cshtml.css` và `Pages/Shared/_Layout.cshtml.css`: layout hiện chưa liên kết stylesheet scoped theo tên assembly. Quyết định giữ/cấu hình lại hoặc bỏ nếu giao diện dùng hoàn toàn `shop.css`.
- [ ] Kiểm tra `_ValidationScriptsPartial.cshtml` cùng các thư viện jQuery/validation. Partial có tham chiếu thư viện nhưng cần kiểm tra chính partial có được gọi không trước khi xóa chuỗi phụ thuộc.
- [ ] Nếu giữ thư viện bên thứ ba, giữ license đi kèm. Không xóa các bản minified/source map hàng loạt khi chưa kiểm tra nhu cầu debug và cách tải asset.

## 4. Định dạng và tách giao diện — ưu tiên vừa

- [ ] Định dạng lại Razor/CSHTML và C# đang nằm trên các dòng quá dài. Ví dụ `Components/Layout/MainLayout.razor`, `Components/Pages/Admin/ProductEdit.razor`, `Views/Shared/_Layout.cshtml` và các trang quản trị.
- [ ] Mở rộng `.editorconfig` cho `.razor`, `.cshtml`, JSON và CSS để thống nhất thụt lề, newline và khoảng trắng cuối dòng. Chọn một kiểu newline nhất quán khi làm việc trên Windows/Linux.
- [ ] Tách search bar, footer, product card hoặc pagination khi có nhu cầu tái sử dụng. Truyền dữ liệu bằng `[Parameter]`, không tạo thêm truy vấn DB trong từng product card chỉ để đọc dữ liệu đã có.
- [ ] Khi tách form Blazor, giữ `method`, `action`/handler, `@formname`, tên trường, ánh xạ dữ liệu và antiforgery token. Kiểm tra lại form POST trong static SSR; không thay bằng `@onclick` nếu chưa cấu hình interactive rendering.
- [ ] Bỏ `@inject NavigationManager Navigation` khỏi `MainLayout.razor` nếu tiếp tục không dùng thuộc tính đó.
- [ ] Cân nhắc tách `AdminLayout` nếu sidebar/admin shell phát triển thêm. Hiện MainLayout dùng đường dẫn `/Admin` để chọn bố cục; giữ nguyên cũng phù hợp với quy mô bài tập.

## 5. Model, service và code lặp — ưu tiên vừa

- [ ] Rà soát `Models/ShopState.cs`: lớp hiện gom trạng thái của nhiều màn hình. Có thể tách viewmodel theo danh mục, dashboard, giỏ hàng và tài khoản khi cần giảm phụ thuộc.
- [ ] Rà soát `Components/ShopComponent.cs`: lớp cha inject nhiều service cho mọi trang kế thừa. Có thể chuyển dependency về component thực sự cần dùng để dễ đọc và bảo trì.
- [ ] Đặt hằng số `PageSize` trong phần phân trang thay cho số `6` lặp ở phép tính tổng trang, `Skip` và `Take`. Thực hiện riêng trong mỗi project còn giữ độc lập.
- [ ] Xem xét gom mã nghiệp vụ lặp giữa ba thư mục `Services`, `Models`, `Data` nếu mục tiêu sau này là một sản phẩm chung. Đây là refactor kiến trúc, cần đánh giá migration, namespace và yêu cầu giữ ba bài độc lập trước khi làm.
- [ ] Rà soát PackageReference trực tiếp như `System.Security.Cryptography.Pkcs` bằng danh sách dependency và lý do phiên bản. Không gỡ chỉ vì không thấy `using`: package có thể đang được dùng để kiểm soát dependency bắc cầu.

Không cần bổ sung Repository chỉ để đổi tên cách truy cập dữ liệu. Hiện component/controller dùng DbContext và service; chỉ thêm lớp trừu tượng khi có nhu cầu cụ thể.

## 6. Tài liệu và vệ sinh repository

- [ ] Bổ sung ảnh chụp màn hình thật cho README nếu muốn giới thiệu project làm portfolio.
- [ ] Giữ `.vs`, `bin`, `obj`, database SQLite và log ngoài Git. `.gitignore` hiện đã có các mục chính; kiểm tra thêm trước mỗi commit.
- [ ] Cân nhắc bổ sung ignore cho `.env.*` có thông tin riêng và file database SQL Server (`*.mdf`, `*.ldf`) nếu phát sinh, đồng thời giữ file cấu hình mẫu cần thiết.
- [ ] Giữ lịch sử migration và `docs/database.sql`; không coi migration là file build có thể xóa. Nếu thay schema, tạo migration mới thay vì sửa/xóa lịch sử tùy tiện.
- [ ] Giữ tài khoản demo chỉ trong Development và mô tả đúng giới hạn ở README.
- [ ] Nếu muốn `master` là trang mở mặc định trên GitHub, đổi Default branch trong Settings của repository sau khi push. Tạo/push nhánh `master` không tự thay đổi Default branch đang là `main`.

## 7. Cách xác nhận sau mỗi đợt cleanup

1. Dùng đúng .NET SDK, restore rồi build solution:

   ```sh
   dotnet restore ShoesShop.slnx
   dotnet build ShoesShop.slnx --no-restore
   git diff --check
   ```

2. Chạy các project bị ảnh hưởng. Kiểm tra trang chủ, tìm kiếm/phân trang, đăng nhập và trang quản trị.
3. Nếu sửa form/service, thử thêm/sửa/xóa mềm sản phẩm và một luồng giỏ hàng/đặt hàng. Kiểm tra validation và quyền truy cập.
4. Nếu xóa asset/component, kiểm tra giao diện, liên kết và lỗi tải CSS/JS trên trình duyệt.
5. Ghi kết quả thật vào `docs/VALIDATION.md`; không dùng báo cáo cũ để khẳng định những thay đổi mới đã được kiểm tra.

Nên tách commit theo nhóm: template/asset, định dạng, component, rồi model/service. Những cải tiến như CI, bổ sung integration test hay thanh toán online là công việc mở rộng riêng, không phải điều kiện để hoàn tất cleanup tài liệu này.
