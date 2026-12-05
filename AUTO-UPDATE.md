# Cập nhật ADO Utils

Khi mở game, ADO Utils kiểm tra bản phát hành ổn định mới nhất tại
https://github.com/icecnguyen/ADO-Utils/releases/latest và tải gói mới trong nền.
Mod giữ gói đã tải tại `%LOCALAPPDATA%\ADOUtils\Updates`, kể cả khi đóng game.
Việc kiểm tra hoặc tải xuống không cài đặt và không khởi động lại game.

Trong menu ADO Utils, nhấn **Cập nhật và khởi động lại game** để cài đặt.
Mod lưu cấu hình, chuẩn bị file mới và bản sao khôi phục, rồi thoát game bình thường.
Một tiến trình Windows PowerShell ẩn chờ game thoát, thay `ADOUtils.dll` và `Info.json`,
sau đó mở lại game với các tham số khởi động cũ.
Các file cấu hình và profile không nằm trong danh sách thay thế.
Không cần phát hành thêm DLL hoặc chương trình updater.

Nếu chuẩn bị cài đặt thất bại, game tiếp tục chạy và menu hiển thị lỗi.
Nếu thay file thất bại sau khi game đã thoát, trình cập nhật khôi phục các file cũ
và mở lại game. Nhật ký và bản sao cũ nằm trong thư mục `install-*` dưới bộ nhớ đệm.
Thư mục mod phải cho phép ghi; trình cập nhật không tự yêu cầu quyền quản trị.
Cài đặt và khởi động lại tự động hiện hỗ trợ Windows.

## Phát hành bản mới

1. Tăng `Version` trong `Info.json`, ví dụ `0.1.1`.
2. Chạy `build.bat`. Gói phát hành được tạo tại `bin\Release\ADOUtils.zip`,
   chứa đúng `ADOUtils.dll` và `Info.json`.
3. Tạo GitHub Release trong repository `icecnguyen/ADO-Utils`.
   Dùng tag khớp phiên bản trong `Info.json`, ví dụ `v0.1.1`.
4. Đính kèm **ADOUtils.zip** và xuất bản dưới dạng bản phát hành ổn định.

Push commit hoặc tạo tag đơn thuần không đủ. Draft và prerelease không được cài tự động.
Gói thiếu file, có phiên bản không khớp, bị hỏng hoặc có nhiều DLL trùng tên sẽ bị từ chối.
Khi GitHub cung cấp SHA-256 cho asset, mod kiểm tra mã này trước khi giải nén.
Mod cũng kiểm tra lại nội dung đã tải trước khi cài đặt.

## Kiểm tra khi phát triển

Build `Tests\AutoUpdateTests.csproj` bằng MSBuild của Visual Studio, sau đó chạy:

```powershell
.\obj\UpdateTests\bin\ADOUtils.UpdateTests.exe .\bin\Release\ADOUtils.dll .\obj\UpdateTests\fixtures
```

Bài thử dùng file giả lập và chương trình giữ chỗ trong workspace, bao gồm chọn phiên bản,
kiểm tra ZIP, giữ bộ nhớ đệm, giữ cấu hình, hủy cài đặt, khôi phục khi lỗi và mở lại chương trình.
Các bài thử không mở hoặc đóng ADOFAI.
