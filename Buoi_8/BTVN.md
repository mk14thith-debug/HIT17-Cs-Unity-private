# BTVN buổi 8 — Thu thập vật phẩm và về đích

**Thời gian gợi ý:** 45–60 phút.

**Mục tiêu:** Tổng hợp Input, di chuyển, MonoBehaviour, Rigidbody 2D, OnCollisionEnter2D và OnTriggerEnter2D.

## 1. Bối cảnh

Điều khiển Player di chuyển trong một mê cung nhỏ, thu thập đủ **3 vật phẩm** rồi đến đích. Tường cản đường. Đi vào vùng nguy hiểm sẽ đưa Player về vị trí xuất phát nhưng giữ nguyên số vật phẩm đã thu thập.

Chỉ cần dùng Sprite hình vuông, hình tròn có sẵn trong Unity; hiển thị thông tin qua Console, chưa cần UI. Có thể tự thiết kế bố cục mê cung miễn mọi vật phẩm và đích đều có đường đi tới.

## 2. Video minh họa

[Xem hoặc tải video demo](Demo/BTVN_Buoi8_Demo.mp4)

![Bố cục mê cung trong video demo](Demo/Preview.png)

Video được quay từ Unity với Scene đã chỉnh lại. Phần chạy demo dùng đầu vào tự động, cùng logic di chuyển và callback vật lý như khi chơi; chữ chú thích chỉ phục vụ minh họa, không phải yêu cầu làm UI.

## 3. Thiết lập Scene

Tạo Scene `BTVN_Buoi8`:

| Đối tượng | Hình ảnh gợi ý | Component và thiết lập |
| --- | --- | --- |
| Player | Hình vuông xanh | Rigidbody 2D Dynamic, Gravity Scale = 0, khóa xoay Z, Box Collider 2D |
| Các Wall | Hình chữ nhật xám | Box Collider 2D, Is Trigger tắt |
| Item_01, Item_02, Item_03 | Hình tròn vàng | Circle Collider 2D, Is Trigger bật |
| Hazard | Hình vuông đỏ | Box Collider 2D, Is Trigger bật |
| Finish | Hình vuông tím | Box Collider 2D, Is Trigger bật |

Tường tạo đường đi đơn giản; Player không được bắt đầu bên trong tường hoặc vùng Trigger.

## 4. Yêu cầu chức năng

### a. Khởi tạo và điều khiển

- Khi bắt đầu, lưu vị trí xuất phát và in `Bat dau thu thap vat pham!`.
- Di chuyển bằng WASD hoặc phím mũi tên; thả phím thì dừng.
- Tốc độ chỉnh trong Inspector qua field private có `[SerializeField]`.
- Player bị tường chặn khi di chuyển.

### b. Va chạm tường

Dùng `OnCollisionEnter2D()` để nhận biết bắt đầu chạm tường và in `Player cham tuong`. Kiểm tra đúng đối tượng trước khi in.

### c. Thu thập vật phẩm

Dùng `OnTriggerEnter2D()`:

- Số vật phẩm ban đầu bằng 0.
- Mỗi vật phẩm tăng số lượng thêm 1, chỉ được tính một lần.
- Sau khi thu thập, vật phẩm bị tắt hoặc biến mất.
- In số lượng hiện tại:

```text
Vat pham: 1/3
Vat pham: 2/3
Vat pham: 3/3
```

### d. Vùng nguy hiểm

Khi vào Hazard:

- Đưa Player về vị trí xuất phát và dừng chuyển động còn lại.
- Giữ nguyên số vật phẩm đã thu thập.
- In `Cham nguy hiem! Quay ve vi tri ban dau.`.

### e. Về đích

- Chưa đủ 3 vật phẩm: in `Chua du 3 vat pham!`, tiếp tục chơi.
- Đủ 3 vật phẩm: in `Hoan thanh man choi!`.
- Sau khi hoàn thành, Player dừng và không nhận thêm điều khiển di chuyển.

## 5. Gợi ý

- Dùng Start để lưu vị trí xuất phát, khởi tạo trạng thái.
- Đọc Input theo cách đã học; phân biệt phím đang giữ với phím vừa nhấn.
- Lấy Rigidbody 2D bằng `GetComponent<Rigidbody2D>()` và di chuyển bằng Rigidbody theo cách đã học để phối hợp với va chạm.
- Dùng biến int đếm vật phẩm và bool lưu trạng thái hoàn thành.
- Phân biệt đối tượng bằng Tag nếu đã học; có thể dùng tên trong bài đơn giản này.
- Có thể gọi `SetActive(false)` trên **đối tượng vật phẩm** để tắt sau khi thu thập.
- Collision cho tường; Trigger cho vật phẩm, vùng nguy hiểm và đích.

## 6. Tự kiểm tra

| Thao tác | Kết quả mong đợi |
| --- | --- |
| Giữ phím rồi thả | Player di chuyển rồi dừng |
| Đi vào tường | Bị chặn và có thông báo |
| Chạm vật phẩm | Tăng 1, vật phẩm biến mất |
| Đi lại qua vị trí đã lấy | Không tăng thêm |
| Vào Hazard khi có 2 vật phẩm | Về vị trí đầu, vẫn giữ 2 vật phẩm |
| Vào Finish khi chưa đủ | Chưa hoàn thành |
| Vào Finish khi đủ 3 vật phẩm | Hoàn thành và dừng điều khiển |

## 7. Nộp bài

- Đẩy Unity project lên GitHub, gồm Assets, Packages, ProjectSettings và .gitignore phù hợp.
- Không đưa Library, Temp, Logs, Obj lên Git.
- Kèm video ngắn thể hiện các chức năng và README ghi cách điều khiển, phần đã hoàn thành.

## Bài mẫu để đối chiếu sau khi làm

[Gói Unity gồm Scene và mã nguồn](Bai_mau/BTVN_Buoi8.unitypackage) · [Hướng dẫn mở bài mẫu](Bai_mau/README.md)

Gói có lời giải mẫu; nên tự hoàn thành bài trước khi mở. Bài mẫu dùng Unity 6, Rigidbody 2D và các callback vật lý thật; bộ quay demo được tách khỏi logic chơi.
