# BTVN buổi 8 — Thu thập vật phẩm và về đích (bố cục mê cung)

## Mở và chơi

1. Mở Scene `Assets/Buoi8Demo/BTVN_Buoi8.unity`.
2. Nhấn Play, click vào Game view để nhận điều khiển.
3. Dùng WASD hoặc phím mũi tên để di chuyển. Thả phím để dừng.
4. Nhặt đủ ba hình tròn vàng rồi đi vào ô đích tím.
5. Ô đỏ đưa người chơi về vị trí xuất phát nhưng giữ số vật phẩm.
6. Khi thắng, điều khiển bị khóa. Dừng rồi chạy lại Play để chơi lại.

## Các file chính

- `Scripts/CollectionPlayer.cs`: đọc Input, di chuyển bằng Rigidbody2D.linearVelocity trong FixedUpdate, xử lý Collision và Trigger.
- `Scripts/CollectZone.cs`: phân loại vật phẩm, vùng nguy hiểm và đích; bảo đảm mỗi vật phẩm chỉ được tính một lần.
- `Scripts/CollectionDemo.cs`: lộ trình demo theo mê cung mới; tự gắn bộ quay và chú thích tạm khi được yêu cầu, không lưu chúng vào Scene.
- `Editor/Buoi8SceneBuilder.cs`: menu quay demo F6. Không chọn Tao Scene khi muốn giữ bố cục mê cung đã chỉnh, vì mục đó dựng lại bố cục ban đầu.
- `Editor/Buoi8PackageExport.cs`: gán Layer và xuất gói Unity.

Mã chạy trong namespace `Hit17.Buoi8`, không sửa script `Player.cs` hoặc `SampleScene` của lớp.

## Thiết lập

- Player: Rigidbody 2D Dynamic, Gravity Scale 0, Freeze Rotation, Continuous, Box Collider 2D không Trigger.
- Wall: Box Collider 2D không Trigger, vật liệu không ma sát.
- Item: Circle Collider 2D Trigger; Hazard và Finish: Box Collider 2D Trigger.
- Player dùng Layer Player; các tường dùng Layer Ground có sẵn trong project.
- Input hỗ trợ Input System và Input Manager bằng conditional compilation; project hiện tại bật Both.
- Dùng API Unity 6 `linearVelocity`.

## Video demo

Video ở `DemoOutput/Buoi8/BTVN_Buoi8_Demo.mp4` bên ngoài thư mục Assets. Bản Scene hiện tại là mê cung do người dạy chỉnh, không có nền ô lưới hoặc HUD cố định.
Video quay Game view bằng camera Unity, không có âm thanh. Nhân vật được điều khiển bằng lộ trình đầu vào tự động, dùng cùng logic di chuyển và callback vật lý như khi chơi bằng bàn phím.

Các tình huống trong demo: dừng khi thả input; tường chặn; lấy đồ một lần; chạm nguy hiểm khi có hai đồ; thử đích khi thiếu đồ; lấy đồ cuối và thắng; thử di chuyển sau khi thắng.

Kết quả kiểm chứng được ghi vào `DemoOutput/Buoi8/verification.txt`.
Muốn quay lại, chọn `HIT17 > Buoi 8 > Quay demo` hoặc F6 khi chưa Play. Tác vụ sẽ chạy tự động và tự dừng Play; sau đó ghép các PNG ở thư mục frames thành video 30 FPS. Nhấn Play thông thường để chơi bằng bàn phím, không tự quay.

Nhấn F7 khi chưa Play để xuất lại gói .unitypackage từ Scene và script hiện tại.

## Import sang project khác

Dùng Unity 6 có package 2D Sprite và Unity UI (uGUI). Import gói bằng Assets > Import Package > Custom Package. Mở Scene đã import. Kiểm tra Layer Player (index 8), Ground (index 9) và ma trận va chạm nếu project đích đã dùng các index này cho nhóm khác. Bài dùng material Sprites-Default, không cần nhập project mẫu 3D hoặc tài nguyên ngoài.

Phần giao diện và quay video phục vụ giảng dạy; bài tập chính chỉ cần CollectionPlayer và CollectZone.
