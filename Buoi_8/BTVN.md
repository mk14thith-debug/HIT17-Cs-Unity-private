# BTVN tổng hợp buổi 8–9 — Game đi map 2D

Hãy làm **một màn chơi platformer 2D trong Unity**. Người chơi điều khiển nhân vật chạy, nhảy qua các bệ, bắn quái, thu thập vật phẩm và đi đến đích.

**Ví dụ tham khảo — Hành trình vượt rừng.** Trong demo, Ninja Frog vượt qua các bệ và hố gai, nhặt 5 quả táo, hạ 3 quái nấm rồi chạm cúp để hoàn thành màn. Các bạn tự chọn nhân vật, chủ đề và bố cục map. Số lượng vật phẩm và quái trong demo là ví dụ. Khi làm bài, hãy tự đặt số lượng và ghi rõ điều kiện hoàn thành.

## Yêu cầu bắt buộc

| Hạng mục | Yêu cầu |
|---|---|
| **1. Tilemap và thiết kế màn** | Tự dựng ít nhất **một màn** bằng `Tilemap`, có điểm xuất phát, mặt đất, các bệ ở nhiều độ cao, ít nhất một hố hoặc bẫy và điểm đích. Địa hình có collider để nhân vật đứng, chạy và tiếp đất. Kéo nền đất kín mép dưới khung hình tại các khu vực có mặt đất. Có thể chừa khoảng trống ở nơi chủ ý làm hố. |
| **2. Điều khiển nhân vật** | Dùng `Rigidbody2D` để di chuyển trái, phải và nhảy. Nhân vật quay mặt theo hướng di chuyển và chỉ nhảy khi đang đứng trên mặt đất. Đọc input trong `Update` và xử lý chuyển động vật lý trong `FixedUpdate`. |
| **3. Animation nhân vật** | Dùng `Animator Controller` với ít nhất bốn trạng thái **Idle**, **Run**, **Jump** và **Fall**. Animation tự chuyển khi nhân vật đứng, chạy, bay lên hoặc rơi xuống. |
| **4. Bắn đạn** | Nhấn một phím để tạo đạn từ **Prefab** bằng `Instantiate`. Đạn xuất hiện phía trước nhân vật, bay theo hướng nhân vật đang nhìn và có khoảng nghỉ giữa hai lần bắn. Đạn biến mất khi trúng địa hình hoặc quái, hoặc tự hủy sau một khoảng thời gian. Mỗi viên chỉ gây sát thương một lần. |
| **5. Quái và sát thương** | Có ít nhất **một loại quái** được tạo từ Prefab. Quái có HP, mất HP khi trúng đạn và bị loại khỏi màn khi hết HP. Có thể để quái đứng yên như trong demo. |
| **6. Vật phẩm và hồi sinh** | Có vật phẩm để nhặt bằng `OnTriggerEnter2D`. Mỗi vật phẩm chỉ được tính một lần. Khi rơi khỏi map hoặc chạm vùng nguy hiểm do bạn thiết kế, nhân vật phải có cách quay về điểm xuất phát để chơi tiếp. |
| **7. Điều kiện hoàn thành** | Cổng, cờ hoặc cúp ở cuối màn chỉ cho hoàn thành khi người chơi thu đủ vật phẩm **và** hạ đủ số quái do bạn quy định. Khi hoàn thành, cần có dấu hiệu nhận biết, chẳng hạn đổi sprite đích hoặc ghi thông báo trong Console. |
| **8. Tạm dừng** | Có một phím để tạm dừng và tiếp tục bằng `Time.timeScale`. Trong lúc tạm dừng, nhân vật không thể di chuyển, nhảy hoặc tạo đạn. |

## Asset và phạm vi bài

- Sử dụng **asset hình ảnh từ itch.io**. Ghi tên tác giả và đường dẫn bộ asset trong `HuongDan.txt`. Có thể dùng bộ **Pixel Adventure** của Pixel Frog như demo hoặc chọn bộ khác phù hợp với platformer 2D. [Pixel Adventure trên itch.io](https://pixelfrog-assets.itch.io/pixel-adventure-1)
- **Không yêu cầu UI**, menu, thanh máu, âm thanh hay nhiều màn chơi. Có thể dùng Console để kiểm tra số vật phẩm, số quái đã hạ và trạng thái hoàn thành.
- Gợi ý chia việc theo thứ tự **dựng map → chạy và nhảy → animation → bắn và xử lý quái → vật phẩm, hồi sinh và đích**. Chơi thử một đoạn map ngắn để kiểm tra khoảng cách giữa các bệ trước khi vẽ cả màn.

## Cách nộp bài

Nộp **link thư mục Google Drive** có quyền **Bất kỳ ai có đường liên kết — Người xem**. Thư mục gồm:

- **`HoTen_BTVN_Buoi8_9.unitypackage`** gồm scene và các asset cần thiết để mở và chơi.
- **`Demo.mp4`** quay một lượt chơi của bài nộp, thể hiện nhân vật chạy, nhảy, bắn quái, nhặt vật phẩm và hoàn thành màn.
- **`HuongDan.txt`** ghi phiên bản Unity, tên scene, phím điều khiển, điều kiện hoàn thành và nguồn asset.
