# HSK | Hệ thống quản lý thư viện

Ứng dụng desktop quản lý thư viện được xây dựng bằng **C# Windows Forms**, sử dụng **SQL Server** để lưu trữ dữ liệu và **Crystal Reports** để tạo báo cáo. Hệ thống có giao diện dành cho nhân viên thư viện và độc giả, hỗ trợ quản lý sách, thẻ thư viện, mượn trả và phiếu thu.

## Chức năng

| Phân hệ | Chức năng chính |
| --- | --- |
| Đăng nhập và tài khoản | Đăng nhập theo tài khoản nhân viên hoặc độc giả; cập nhật thông tin cá nhân; đổi mật khẩu từ giao diện nhân viên. |
| Quản lý sách | Thêm, sửa, xóa mềm và tìm kiếm sách theo mã, tên hoặc thể loại; quản lý số lượng, đơn giá, nhà xuất bản và ngày nhập. |
| Quản lý độc giả | Quản lý thông tin độc giả, loại độc giả, thời hạn thẻ; tìm kiếm và gia hạn thẻ thư viện. |
| Mượn và trả sách | Lập phiếu mượn nhiều đầu sách, kiểm tra số lượng sách, gia hạn ngày hẹn trả và ghi nhận tình trạng khi trả. |
| Phiếu thu | Lập phiếu thu theo độc giả; theo dõi tổng nợ, số tiền thu và số tiền còn lại; tìm kiếm và in phiếu thu. |
| Thống kê và báo cáo | Thống kê sách mượn theo thể loại, tháng và năm; thống kê hoạt động mượn của độc giả; xem lịch sử trả sách và báo cáo trả trễ hạn. |
| Giao diện độc giả | Tra cứu sách theo mã, tên, thể loại; xem thông tin thẻ, tổng nợ và cập nhật thông tin cá nhân. |

## Công nghệ

| Thành phần | Công nghệ trong mã nguồn |
| --- | --- |
| Ngôn ngữ | C# |
| Giao diện | Windows Forms |
| Nền tảng | .NET Framework 4.5 |
| Truy cập dữ liệu | ADO.NET, `System.Data.SqlClient`, `DataTable`, `DataSet` |
| Cơ sở dữ liệu | Microsoft SQL Server; script đặt compatibility level `160` |
| Báo cáo | Crystal Reports; các assembly `CrystalDecisions.*` được tham chiếu ở phiên bản `13.0.4000.0` |
| Solution | `QuanLyThuVien.sln` |

## Chuẩn bị môi trường

- Windows và Visual Studio có hỗ trợ phát triển Windows Forms với .NET Framework 4.5, kèm bộ targeting pack tương ứng. Solution hiện ghi nhận Visual Studio phiên bản 16.
- SQL Server 2022 và SQL Server Management Studio (SSMS) để chạy script `SQL.sql` với các tùy chọn hiện có.
- Bộ phát triển Crystal Reports tích hợp với Visual Studio và runtime tương thích với các tham chiếu của dự án. Kiến trúc ứng dụng khi chạy cần khớp với runtime đã cài.

### Các tệp cần bổ sung trước khi build

`QuanLyThuVien.csproj` đang tham chiếu các tệp chưa có trong repository:

```text
Properties/AssemblyInfo.cs
Properties/Resources.resx
Properties/Resources.Designer.cs
Properties/Settings.settings
Properties/Settings.Designer.cs
Resources/Logo.jpg
Resources/11431.png
```

Cần khôi phục các tệp này từ bản dự án đầy đủ, hoặc tái tạo chúng trong Visual Studio với các tài nguyên và thiết lập mà mã nguồn đang sử dụng. Bản clone hiện tại cần hoàn thiện phần này trước khi có thể build đầy đủ.

Dự án cũng có tham chiếu `AxShockwaveFlashObjects`. Nếu Visual Studio báo thiếu thư viện này, cần đối chiếu với môi trường gốc; chỉ loại bỏ tham chiếu sau khi xác nhận mã nguồn và các biểu mẫu không sử dụng nó.

## Cài đặt và chạy

### 1. Tải mã nguồn

```bash
git clone https://github.com/Monkey1709/HSK.git
cd HSK
```

Mở `QuanLyThuVien.sln` trong Visual Studio và bổ sung các tệp còn thiếu theo phần trên.

### 2. Khởi tạo cơ sở dữ liệu

1. Mở `SQL.sql` bằng SSMS và kết nối tới SQL Server 2022.
2. Điều chỉnh phần tạo database ở đầu script. Hai đường dẫn `FILENAME` của tệp `.mdf` và `.ldf` đang trỏ tới thư mục trên máy phát triển ban đầu; thay chúng bằng thư mục dữ liệu phù hợp trên máy chạy SQL Server.
3. Với một môi trường mới, cũng có thể thay toàn bộ khối `CREATE DATABASE ... WITH CATALOG_COLLATION = DATABASE_DEFAULT, LEDGER = OFF` bằng đoạn sau để dùng đường dẫn dữ liệu mặc định của SQL Server:

   ```sql
   CREATE DATABASE [QuanLyThuVien];
   GO
   ```

4. Giữ các phần tiếp theo của script để tạo bảng, view, stored procedure và nạp dữ liệu mẫu, rồi thực thi script trên môi trường mới.

Script đặt `COMPATIBILITY_LEVEL = 160` và sử dụng các tùy chọn của SQL Server 2022. Nếu dùng phiên bản SQL Server cũ hơn, cần rà soát và điều chỉnh script trước khi chạy.

### 3. Cấu hình kết nối

Mở `App.config` và sửa **cả hai** connection string cho đúng SQL Server instance của bạn. Ví dụ với instance `SQLEXPRESS` trên máy cục bộ và Windows Authentication:

```xml
<connectionStrings>
  <add name="qltv"
       connectionString="Data Source=.\SQLEXPRESS;Initial Catalog=QuanLyThuVien;Integrated Security=True"
       providerName="System.Data.SqlClient" />

  <add name="QuanLyThuVien.Properties.Settings.QuanLyThuVienConnectionString"
       connectionString="Data Source=.\SQLEXPRESS;Initial Catalog=QuanLyThuVien;Integrated Security=True"
       providerName="System.Data.SqlClient" />
</connectionStrings>
```

Thay `.\SQLEXPRESS` bằng tên server/instance thực tế. Tài khoản Windows chạy ứng dụng cần có quyền truy cập database `QuanLyThuVien`. Khóa `qltv` được `Library.cs` và các biểu mẫu dùng để kết nối dữ liệu.

### 4. Build và mở ứng dụng

1. Kiểm tra mục **References**, bảo đảm các thư viện Crystal Reports được nhận diện.
2. Chọn cấu hình build và kiến trúc phù hợp với Crystal Reports runtime.
3. Chọn **Build > Build Solution**.
4. Nhấn **F5** để chạy. Điểm khởi động trong `Program.cs` mở biểu mẫu `FormLogin`.

Nếu build thành công với cấu hình Debug, chương trình được tạo tại `bin/Debug/QuanLyThuVien.exe`. Các báo cáo được nạp từ đường dẫn tệp cần có bản `.rpt` tương ứng trong cùng thư mục với chương trình.

### 5. Đăng nhập và sử dụng

- Sử dụng tài khoản đang hoạt động trong bảng `tblTaiKhoan` sau khi nạp dữ liệu mẫu (`isDeleted = 0`).
- Tài khoản có `sManv` được đưa tới giao diện nhân viên; tài khoản không có `sManv` nhưng có `sMadocgia` được đưa tới giao diện độc giả.
- Biểu mẫu đăng nhập hiện kiểm tra mật khẩu dài **6–8 ký tự**, gồm ít nhất một chữ hoa, một chữ số và một ký tự trong `@$!%*?&`; chỉ chấp nhận chữ Latin, chữ số và các ký tự đặc biệt này.

Luồng sử dụng dành cho nhân viên: quản lý sách và độc giả → lập phiếu mượn → ghi nhận trả sách → lập phiếu thu khi cần → xem thống kê và in báo cáo.

## Cấu trúc mã nguồn

```text
HSK/
├── QuanLyThuVien.sln          # Solution Visual Studio
├── QuanLyThuVien.csproj       # Cấu hình dự án và các thư viện tham chiếu
├── Program.cs                # Điểm khởi động ứng dụng
├── App.config                # Cấu hình runtime và kết nối SQL Server
├── Library.cs                # Hàm dùng chung để truy vấn và nạp dữ liệu
├── FormLogin.cs              # Đăng nhập
├── FormIndex.cs              # Giao diện chính dành cho nhân viên
├── FormQLSach.cs             # Quản lý sách
├── FormQLDocGia.cs           # Quản lý độc giả và thẻ thư viện
├── FormMT.cs                 # Quản lý phiếu mượn và trả
├── FormCTmuontra.cs          # Chi tiết phiếu và xử lý trả sách
├── FormReceipt.cs            # Quản lý phiếu thu
├── FormUser.cs               # Giao diện dành cho độc giả
├── Form*Report.cs            # Các biểu mẫu thống kê và lịch sử
├── FormBaoCao*.cs            # Báo cáo danh sách sách, độc giả
├── FormInBaoCao.cs           # Nạp và hiển thị báo cáo Crystal Reports
├── CR_*.rpt                  # Mẫu báo cáo
├── DataSet*.xsd              # Định nghĩa DataSet cho báo cáo
└── SQL.sql                   # Tạo database, đối tượng SQL và dữ liệu mẫu
```

Các biểu mẫu có tệp `.Designer.cs` và `.resx` đi kèm để định nghĩa giao diện và tài nguyên.

## Dữ liệu chính

| Nhóm nghiệp vụ | Bảng |
| --- | --- |
| Sách và thể loại | `tblSach`, `tblTheloai` |
| Độc giả và loại độc giả | `tblDocGia`, `tblLoaidocgia` |
| Phiếu mượn và chi tiết mượn trả | `tblPhieumuon`, `tblCTmuontra` |
| Thu tiền | `tblPhieuThu` |
| Nhân viên và tài khoản | `tblNhanVien`, `tblTaiKhoan` |

`SQL.sql` còn định nghĩa các view phục vụ danh sách, tra cứu và các stored procedure như `sp_GetAllDocGia`, `sp_GetBooksByCategory`, `sp_ThongKeSachMuon`.

## Xử lý lỗi thường gặp

| Hiện tượng | Cách kiểm tra |
| --- | --- |
| Thiếu tệp trong `Properties/` hoặc `Resources/` | Bổ sung các tệp được liệt kê ở phần chuẩn bị, rồi kiểm tra lại các tham chiếu trong `.csproj`. |
| Không tìm thấy .NET Framework 4.5 | Kiểm tra targeting pack và khả năng hỗ trợ framework của Visual Studio đang dùng. |
| Không kết nối được SQL Server | Kiểm tra tên instance trong cả hai connection string, trạng thái dịch vụ SQL Server, tên database và quyền của tài khoản Windows. |
| Script SQL lỗi đường dẫn hoặc compatibility level | Điều chỉnh khối tạo database và dùng phiên bản SQL Server phù hợp với script. |
| Thiếu `CrystalDecisions.*` hoặc không mở được báo cáo | Kiểm tra bộ phát triển/runtime Crystal Reports, phiên bản assembly, kiến trúc ứng dụng và các tệp `.rpt` trong thư mục chạy. |
| Đăng nhập thất bại | Kiểm tra thông tin trong `tblTaiKhoan`, cờ `isDeleted`, liên kết nhân viên/độc giả và quy tắc mật khẩu của biểu mẫu. |

## Đóng góp

Bạn có thể [tạo issue](https://github.com/Monkey1709/HSK/issues) để báo lỗi hoặc đề xuất tính năng. Khi gửi pull request, mô tả thay đổi, môi trường chạy và các bước kiểm tra; nếu sửa cấu trúc dữ liệu, cập nhật script SQL tương ứng.
