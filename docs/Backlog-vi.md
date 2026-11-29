# Backlog

### [Cao] `WaitImageResult` dispose ảnh chụp gốc khi tên ảnh không có crop

- Vấn đề: `using Image<TColor, TDepth> image_capture_crop = crop.HasValue ? image_capture.Copy(crop.Value) : image_capture;` khi không có crop thì `image_capture_crop` CHÍNH LÀ `image_capture`, và bị dispose ở cuối mỗi vòng `i`. Vòng `i` kế tiếp (tên ảnh thứ hai trở đi) dùng lại `image_capture` đã dispose (Copy hoặc so khớp trên ảnh đã giải phóng), gây exception hoặc kết quả sai.
- Vị trí: `TqkLibrary.Automation.Images/WaitImageHelpers/WaitImageResult.cs:63`, `TqkLibrary.Automation.Images/WaitImageHelpers/WaitImageResult.cs:71`.
- Vì sao nên làm: chờ nhiều ảnh cùng lúc (trường hợp dùng phổ biến, kể cả `GlobalNameFindFirst/Last`) mà không cấu hình `WithCrop` là vỡ. Chỉ dispose khi thật sự `Copy`.
- Ngày ghi: 2026-11-30.

### [Vừa] Bitmap template do người dùng cung cấp bị thư viện dispose

- Vấn đề: kết quả của `Template(name, index)` được bọc `using`, nên với `WithImageTemplate(Func<string,int,Bitmap>)` / `WithTemplateSource(...)` mà hàm của người dùng trả về bitmap cache sẵn thì bitmap đó bị dispose sau lần tìm đầu tiên; lần sau dùng lại sẽ lỗi. Hợp đồng sở hữu (mỗi lần phải trả bản mới) không được ghi ở đâu; chỉ `ImageTemplateHelper` tình cờ đúng vì trả `new Bitmap(...)`.
- Vị trí: `TqkLibrary.Automation.Images/WaitImageHelpers/WaitImageResult.cs:76`, `TqkLibrary.Automation.Images/WaitImageHelpers/WaitImageHelper.cs:135-139`, `TqkLibrary.Automation.Images/WaitImageHelpers/WaitImageBuilder.cs:213`.
- Vì sao nên làm: ghi rõ trong XML doc là thư viện nhận quyền sở hữu, hoặc không dispose và để người gọi quản lý.
- Ngày ghi: 2026-11-30.

### [Vừa] `ImageTemplateHelper` đọc `Dictionary` ngoài lock

- Vấn đề: `ContainsKey` (dòng ngoài) và `dictionary[fileName]` đọc ngoài `lock` trong khi thread khác có thể đang ghi trong lock; `Dictionary` không an toàn khi đọc/ghi đồng thời (có thể ném hoặc lặp vô hạn). `Bitmap.FromFile` cũng giữ khoá file ảnh tới khi dispose.
- Vị trí: `TqkLibrary.Automation.Images/ImageTemplateHelper.cs:77-86`.
- Vì sao nên làm: `WaitImageHelper` có `FindInThreadPool` và thường chạy nhiều luồng chung một helper. Dùng `ConcurrentDictionary` hoặc lock cả hàm; nạp ảnh qua `MemoryStream` để không khoá file.
- Ngày ghi: 2026-11-30.

### [Vừa] Các hàm resize/crop sửa DPI của bitmap nguồn

- Vấn đề: `Resize(...)` và `CropImage(...)` gọi `source.SetResolution(...)` trên bitmap của người gọi, tức là hàm "chỉ đọc" lại thay đổi ảnh nguồn; gọi đồng thời trên cùng một bitmap từ nhiều thread thì GDI+ ném `InvalidOperationException` ("Object is currently in use elsewhere").
- Vị trí: `TqkLibrary.Automation.Images/ImageUtil.cs:28`, `:55`, `:102`.
- Vì sao nên làm: `FindTemplate(..., crop)` dùng `CropImage` nên ảnh chụp bị chia sẻ giữa nhiều luồng dò ảnh sẽ dính lỗi này.
- Ngày ghi: 2026-11-30.

### [Thấp] Rò tài nguyên GDI trong `ImageUtil`

- Vấn đề: `Threshold` không dispose `Graphics` và `ImageAttributes` (và vẽ `bmp` lên chính nó); `Graphics.DrawText` tạo `SolidBrush` không dispose; `CropImage` tạo bitmap `Format24bppRgb` rồi `MakeTransparent()` (vô nghĩa với ảnh không có alpha).
- Vị trí: `TqkLibrary.Automation.Images/ImageUtil.cs:246-253`, `:212`, `:98-99`.
- Vì sao nên làm: hàm được gọi trong vòng lặp dò ảnh, rò handle GDI tích luỹ tới giới hạn 10000 handle của process.
- Ngày ghi: 2026-11-30.

### [Thấp] `FindTemplates(findAll: true)` không có giới hạn số vòng

- Vấn đề: vòng `do/while (findAll)` chỉ dừng khi điểm khớp tốt nhất tụt dưới ngưỡng; vùng đã tìm được tô bằng `new TColor()` (màu đen). Template tối/đồng màu với vùng đã tô vẫn có thể khớp trên ngưỡng nên vòng lặp không có điểm dừng chắc chắn.
- Vị trí: `TqkLibrary.Automation.Images/OpenCvHelper.cs:139-164`.
- Vì sao nên làm: thêm giới hạn số kết quả/số vòng, hoặc che vùng bằng cách đặt giá trị trong ma trận `match` thay vì vẽ lên ảnh.
- Ngày ghi: 2026-11-30.

### [Thấp] `ImageTemplateHelper` dispose `Bitmap` managed trong finalizer

- Vấn đề: `~ImageTemplateHelper()` gọi `Clean()` để dispose các `Bitmap` trong dictionary; finalizer không nên chạm object managed khác (chúng có finalizer riêng, thứ tự không bảo đảm). `Clean` cũng không `Clear()` dictionary nên dùng tiếp sau `Dispose` sẽ trả bitmap đã dispose.
- Vị trí: `TqkLibrary.Automation.Images/ImageTemplateHelper.cs:35-56`.
- Vì sao nên làm: theo đúng mẫu Dispose; bỏ finalizer.
- Ngày ghi: 2026-11-30.

### [Thấp] Thiếu test cho các trường hợp nhiều ảnh không crop và template tự cấp

- Vấn đề: `TqkLibrary.Automation.Images.Test` có test cho `WaitImageHelper`/`ImageMvcHelper` nhưng chưa có ca chờ nhiều tên ảnh không cấu hình crop (lỗi [Cao] ở trên) và ca template do người dùng cache.
- Vị trí: `TqkLibrary.Automation.Images.Test/WaitImageHelperTest.cs`.
- Vì sao nên làm: chặn hồi quy cho hai lỗi sở hữu/dispose ở trên.
- Ngày ghi: 2026-11-30.
