# Buổi 8 — Vòng đời MonoBehaviour, Input và tương tác trong game 2D

[← Lý thuyết buổi 7](../Buoi_7/Ly_thuyet.md)

Buổi này giúp các bạn hiểu **Unity gọi code vào lúc nào**, cách xử lý di chuyển theo thời gian và cách phát hiện đối tượng bằng va chạm, Trigger hoặc các phép kiểm tra vật lý.

Các ví dụ sử dụng **Unity 6 và game 2D**. Mỗi script được lưu thành file trùng tên class, sau đó gắn lên GameObject theo hướng dẫn. Các ví dụ là những bài chạy riêng; không gắn nhiều script cùng điều khiển vị trí hoặc vận tốc lên một đối tượng.

**Mục tiêu sau buổi học:**

- Biết dùng Awake, OnEnable, Start, Update, FixedUpdate, LateUpdate, OnDisable, OnDestroy.
- Hiểu Time.deltaTime và Time.timeScale.
- Phân biệt các cách đọc Input cơ bản.
- Kết hợp Input với Rigidbody 2D.
- Sử dụng đúng callback Collision và Trigger.
- Làm quen Raycast, OverlapCircle và cách tính hướng xoay 2D.
- Tạo, chỉnh sửa Prefab, Prefab Variant và hiểu thao tác Unpack.
- Tạo đối tượng bằng Instantiate và hủy đối tượng bằng Destroy.

## 1. Vòng đời của MonoBehaviour

### Lý thuyết

Unity tự gọi một số phương thức của `MonoBehaviour` tại những thời điểm nhất định. Ta viết code vào phương thức phù hợp với công việc cần thực hiện.

| Phương thức | Khi nào được gọi? | Công việc thường dùng |
| --- | --- | --- |
| `Awake()` | Khi instance được khởi tạo theo vòng đời Unity | Lấy Component, chuẩn bị dữ liệu nội bộ |
| `OnEnable()` | Khi Component được bật và GameObject đang hoạt động | Đăng ký event |
| `Start()` | Một lần trước lần Update đầu tiên khi script bắt đầu hoạt động | Thiết lập ban đầu, bắt đầu logic |
| `Update()` | Mỗi frame khi script đang hoạt động | Đọc Input, xử lý logic theo frame |
| `FixedUpdate()` | Theo bước thời gian vật lý | Điều khiển Rigidbody |
| `LateUpdate()` | Sau Update | Camera theo nhân vật |
| `OnDisable()` | Khi Component hoặc GameObject bị tắt | Hủy đăng ký event |
| `OnDestroy()` | Khi đối tượng đủ điều kiện nhận callback bị hủy | Dọn dẹp tài nguyên liên quan |
| `OnApplicationQuit()` | Khi ứng dụng thoát, hoặc dừng Play trong Editor | Xử lý lúc kết thúc ứng dụng |

Trong trường hợp thông thường, trên cùng một script:

```text
Awake → OnEnable → Start
```

Sau đó các phương thức cập nhật được gọi trong quá trình chạy.

**Không nên hiểu rằng mỗi frame luôn có đúng một FixedUpdate.** Một frame có thể có không lần, một lần hoặc nhiều lần cập nhật vật lý. Cũng không nên dựa vào thứ tự gọi Awake giữa hai GameObject khác nhau nếu chưa có cách điều phối rõ ràng. [Unity — Thứ tự thực thi](https://docs.unity.cn/6000.0/Documentation/Manual/execution-order.html)

### Mục đích sử dụng

Đặt code đúng thời điểm: khởi tạo một lần, cập nhật liên tục hoặc xử lý mỗi lần bật/tắt.

### Code mẫu — LifecycleExample.cs

```csharp
using UnityEngine;

public class LifecycleExample : MonoBehaviour
{
    private void Awake()
    {
        Debug.Log("Awake: Chuan bi doi tuong");
    }

    private void OnEnable()
    {
        Debug.Log("OnEnable: Doi tuong duoc bat");
    }

    private void Start()
    {
        Debug.Log("Start: Bat dau hoat dong");
    }

    private void OnDisable()
    {
        Debug.Log("OnDisable: Doi tuong bi tat");
    }

    private void OnDestroy()
    {
        Debug.Log("OnDestroy: Doi tuong bi huy");
    }
}
```

### Ví dụ và kết quả

Gắn script lên một GameObject đang bật rồi nhấn Play:

```text
Awake: Chuan bi doi tuong
OnEnable: Doi tuong duoc bat
Start: Bat dau hoat dong
```

Trong Play Mode, tắt rồi bật lại GameObject:

```text
OnDisable: Doi tuong bi tat
OnEnable: Doi tuong duoc bat
```

Start không chạy lại chỉ vì tắt rồi bật cùng đối tượng. OnEnable có thể chạy nhiều lần. [Unity — OnEnable](https://docs.unity.com/en-us/engine/6000.0/script-reference/unityengine/monobehaviour/onenable)

### Khi nào dùng?

- Lấy Rigidbody: thường đặt trong Awake.
- Đăng ký event: thường đặt trong OnEnable.
- Hủy đăng ký tương ứng: đặt trong OnDisable.
- Đọc phím: đặt trong Update.

**Kiểm tra nhanh:** Muốn in thông báo mỗi lần bật lại đối tượng, nên dùng Start hay OnEnable?

## 2. Update, FixedUpdate và LateUpdate

### Lý thuyết

| Phương thức | Đặc điểm |
| --- | --- |
| `Update()` | Chạy theo frame hiển thị |
| `FixedUpdate()` | Chạy theo bước thời gian vật lý |
| `LateUpdate()` | Chạy sau Update |

Không đưa mọi công việc vào Update. Hãy chọn nơi chạy theo ý nghĩa của công việc.

### Mục đích sử dụng

Tách việc đọc điều khiển, xử lý vật lý và cập nhật camera để dễ kiểm soát.

### Cú pháp

```csharp
private void Update()
{
    // Đọc Input.
}

private void FixedUpdate()
{
    // Điều khiển Rigidbody.
}

private void LateUpdate()
{
    // Cập nhật camera sau khi nhân vật đã được xử lý.
}
```

### Ví dụ — Camera theo nhân vật

Tạo file SimpleCameraFollow.cs, gắn lên Main Camera:

```csharp
using UnityEngine;

public class SimpleCameraFollow : MonoBehaviour
{
    [SerializeField] private Transform target;

    private void LateUpdate()
    {
        if (target == null)
        {
            return;
        }

        Vector3 position = target.position;
        position.z = transform.position.z;

        transform.position = position;
    }
}
```

Trong Inspector, kéo Player vào ô Target.

### Kết quả

Camera lấy X, Y của Player và giữ nguyên Z của camera.

### Khi nào dùng?

Dùng LateUpdate cho trường hợp camera cần lấy vị trí mới của đối tượng sau phần xử lý trong Update. Với chuyển động vật lý cần mượt hơn, có thể kết hợp thêm Rigidbody interpolation ở giai đoạn sau.

## 3. Time.deltaTime — Di chuyển theo thời gian

### Lý thuyết

Time.deltaTime biểu diễn khoảng thời gian của một frame, tính bằng giây và chịu ảnh hưởng của Time.timeScale.

Nếu mỗi frame đều dịch chuyển một khoảng cố định:

```csharp
transform.Translate(Vector3.right);
```

thì máy chạy nhiều frame hơn sẽ dịch chuyển nhiều lần hơn trong một giây.

Công thức thường dùng:

```text
Quãng đường = tốc độ × thời gian
```

### Mục đích sử dụng

Cho chuyển động được mô tả theo **đơn vị mỗi giây**, thay vì đơn vị mỗi frame.

### Cú pháp

```csharp
transform.Translate(direction * speed * Time.deltaTime);
```

### Code mẫu — MoveOverTime.cs

Gắn lên một GameObject **không tham gia điều khiển bằng Rigidbody**:

```csharp
using UnityEngine;

public class MoveOverTime : MonoBehaviour
{
    [SerializeField] private float speed = 3f;

    private void Update()
    {
        Vector3 movement =
            Vector3.right * speed * Time.deltaTime;

        transform.Translate(movement, Space.World);
    }
}
```

### Kết quả

Với speed = 3, đối tượng di chuyển khoảng 3 đơn vị trong một giây thời gian game.

| Tốc độ khung hình | Quãng đường mỗi frame |
| --- | --- |
| 30 FPS | Khoảng `3 × 1/30 = 0,1` |
| 60 FPS | Khoảng `3 × 1/60 = 0,05` |

Sau một giây, tổng quãng đường gần bằng nhau.

### Khi nào dùng?

Khi tính quãng đường hoặc bộ đếm thời gian theo frame.

**Không nhân deltaTime một cách máy móc.** Nếu đang gán vận tốc cho Rigidbody, vận tốc đã có đơn vị quãng đường/giây:

```csharp
body.linearVelocity = direction * speed;
```

Không nhân thêm Time.deltaTime vào phép gán vận tốc này.

## 4. Input — Giữ phím, nhấn phím và chuột

### Lý thuyết

| Hàm Input cũ | Ý nghĩa | Ví dụ áp dụng |
| --- | --- | --- |
| `Input.GetKey()` | Đang giữ phím | Di chuyển |
| `Input.GetKeyDown()` | Frame vừa nhấn phím | Tương tác, bật/tắt |
| `Input.GetKeyUp()` | Frame vừa thả phím | Kết thúc thao tác |
| `Input.GetAxis()` | Giá trị trục đã cấu hình | Di chuyển ngang/dọc |
| `Input.GetMouseButtonDown()` | Frame vừa nhấn nút chuột | Bắn một lần |

Các ví dụ phần này dùng **Input Manager cũ**. Project cần cho phép Input Manager hoặc Both trong Active Input Handling. Nếu lớp đang dùng Input System mới, cần dùng API tương ứng; không trộn cú pháp của hai hệ thống.

GetKeyDown nên được đọc trong Update vì trạng thái nhấn chỉ tồn tại trong frame tương ứng. [Unity — Input.GetKeyDown](https://docs.unity3d.com/ja/current/ScriptReference/Input.GetKeyDown.html)

### Mục đích sử dụng

Đảm bảo thao tác liên tục và thao tác một lần hoạt động đúng.

### Code mẫu — InputExample.cs

```csharp
using UnityEngine;

public class InputExample : MonoBehaviour
{
    private void Update()
    {
        if (Input.GetKeyDown(KeyCode.Space))
        {
            Debug.Log("Vua nhan Space");
        }

        if (Input.GetKeyUp(KeyCode.Space))
        {
            Debug.Log("Vua tha Space");
        }

        if (Input.GetMouseButtonDown(0))
        {
            Debug.Log("Vua nhan chuot trai");
        }
    }
}
```

### Kết quả

Nhấn giữ Space:

- Khi vừa nhấn: in một lần Vua nhan Space.
- Trong lúc tiếp tục giữ: không in lại dòng đó.
- Khi thả: in Vua tha Space.

### Khi nào dùng?

- Di chuyển: GetKey hoặc đọc trục.
- Bấm tương tác một lần: GetKeyDown.
- Bắn mỗi lần click: GetMouseButtonDown(0).

## 5. Kết hợp Input với Rigidbody 2D

### Lý thuyết

Một cách tổ chức đơn giản:

```text
Update: Đọc hướng điều khiển
FixedUpdate: Gán vận tốc cho Rigidbody
```

Hướng chéo cần được giới hạn độ dài để tránh di chuyển nhanh hơn hướng ngang hoặc dọc.

### Mục đích sử dụng

Điều khiển nhân vật nhìn từ trên xuống và để nhân vật tương tác với tường bằng vật lý.

### Chuẩn bị

Player cần:

- Rigidbody 2D: Dynamic.
- Gravity Scale: 0.
- Freeze Rotation Z.
- Collider 2D không bật Is Trigger.

### Code mẫu — TopDownMovement.cs

```csharp
using UnityEngine;

[RequireComponent(typeof(Rigidbody2D))]
public class TopDownMovement : MonoBehaviour
{
    [SerializeField] private float speed = 4f;

    private Rigidbody2D body;
    private Vector2 moveInput;

    private void Awake()
    {
        body = GetComponent<Rigidbody2D>();
    }

    private void Update()
    {
        moveInput = Vector2.zero;

        if (Input.GetKey(KeyCode.A))
        {
            moveInput.x -= 1f;
        }

        if (Input.GetKey(KeyCode.D))
        {
            moveInput.x += 1f;
        }

        if (Input.GetKey(KeyCode.S))
        {
            moveInput.y -= 1f;
        }

        if (Input.GetKey(KeyCode.W))
        {
            moveInput.y += 1f;
        }

        moveInput = Vector2.ClampMagnitude(moveInput, 1f);
    }

    private void FixedUpdate()
    {
        body.linearVelocity = moveInput * speed;
    }
}
```

### Kết quả

- Giữ D: đi sang phải.
- Giữ W: đi lên.
- Giữ W + D: đi chéo với tốc độ tối đa vẫn là speed.
- Thả hết phím: vận tốc về 0.

linearVelocity là tên thuộc tính dùng trong Unity 6; một số phiên bản Unity cũ sử dụng velocity.

### Khi nào dùng?

Nhân vật game mê cung hoặc game nhìn từ trên xuống.

Cách này chủ động gán lại vận tốc mỗi bước vật lý, nên nếu muốn thêm cơ chế đẩy lùi bằng lực, cần thiết kế để hai phần không ghi đè lẫn nhau.

## 6. Time.timeScale — Tạm dừng trò chơi

### Lý thuyết

Time.timeScale điều chỉnh tốc độ thời gian game.

| Giá trị | Ý nghĩa |
| --- | --- |
| 1 | Tốc độ bình thường |
| 0,5 | Thời gian game chạy chậm hơn |
| 0 | Dừng thời gian game theo timeScale |

Khi timeScale bằng 0:

- Update vẫn có thể chạy.
- Time.deltaTime bằng 0.
- FixedUpdate không tiếp tục chạy trong cấu hình thông thường.

Vì thế, ta vẫn có thể đọc phím trong Update để bỏ tạm dừng. [Unity — Time.timeScale](https://docs.unity.com/en-us/engine/6000.0/script-reference/unityengine/time/timescale)

### Mục đích sử dụng

Tạm dừng hoặc tạo hiệu ứng thời gian chậm.

### Code mẫu — PauseExample.cs

```csharp
using UnityEngine;

public class PauseExample : MonoBehaviour
{
    private bool paused;

    private void Update()
    {
        if (Input.GetKeyDown(KeyCode.P))
        {
            paused = !paused;

            Time.timeScale = paused ? 0f : 1f;

            Debug.Log(paused ? "Tam dung" : "Tiep tuc");
        }
    }

    private void OnDisable()
    {
        Time.timeScale = 1f;
    }
}
```

### Kết quả

Nhấn P để tạm dừng; nhấn lại để tiếp tục.

### Khi nào dùng?

Menu Pause hoặc dừng màn chơi.

**Lưu ý:** timeScale không tự khóa mọi thao tác. Code chạy trong Update và không phụ thuộc thời gian vẫn có thể hoạt động. Nếu đang Pause mà không muốn người chơi bắn hoặc tương tác, cần kiểm tra trạng thái Pause trong phần xử lý đó.

## 7. OnCollisionEnter2D và OnTriggerEnter2D

### Lý thuyết

| Callback | Tham số | Dùng cho |
| --- | --- | --- |
| `OnCollisionEnter2D` | `Collision2D` | Bắt đầu tiếp xúc va chạm rắn |
| `OnTriggerEnter2D` | `Collider2D` | Bắt đầu chồng lấn vùng Trigger |

Một thiết lập cơ bản để thử:

- Player có Dynamic Rigidbody 2D và Collider 2D.
- Wall có Collider 2D, Is Trigger tắt.
- Item có Collider 2D, Is Trigger bật.
- Các Layer cho phép tương tác.

### Mục đích sử dụng

Phân biệt việc bị tường chặn với đi qua vùng phát hiện.

### Code mẫu — ContactExample.cs

Gắn lên Player. Tạo và gán Tag Wall, Item cho các đối tượng tương ứng.

```csharp
using UnityEngine;

public class ContactExample : MonoBehaviour
{
    private int itemCount;

    private void OnCollisionEnter2D(Collision2D collision)
    {
        if (collision.gameObject.CompareTag("Wall"))
        {
            Debug.Log("Player cham tuong");
        }
    }

    private void OnTriggerEnter2D(Collider2D other)
    {
        if (!other.CompareTag("Item"))
        {
            return;
        }

        // Tắt ngay để vật phẩm không tiếp tục được sử dụng.
        other.gameObject.SetActive(false);

        itemCount++;

        Debug.Log($"Vat pham: {itemCount}");
    }
}
```

### Kết quả

- Chạm tường: Player bị chặn và in thông báo.
- Đi vào Item: Item bị tắt, số lượng tăng.

Ví dụ giả định mỗi vật phẩm có một Collider nhận tương tác.

### Khi nào dùng?

- Collision: Tường, nền, vật cản.
- Trigger: Vật phẩm, vùng nguy hiểm, đích.

**Kiểm tra nhanh:** Tham số của OnTriggerEnter2D là Collision2D hay Collider2D?

## 8. Physics2D.Raycast — Kiểm tra theo một hướng

### Lý thuyết

Raycast kiểm tra một tia từ điểm bắt đầu theo hướng và khoảng cách xác định.

```text
Điểm bắt đầu + hướng + khoảng cách + nhóm Layer cần kiểm tra
```

Kết quả RaycastHit2D chứa thông tin như Collider trúng, điểm trúng và khoảng cách. [Unity — Physics2D.Raycast](https://docs.unity.com/en-us/engine/6000.0/script-reference/unityengine/physics2d/raycast)

### Mục đích sử dụng

Phát hiện tường phía trước, kiểm tra mặt đất hoặc xác định mục tiêu theo một hướng.

### Cú pháp

```csharp
RaycastHit2D hit = Physics2D.Raycast(
    origin,
    direction,
    distance,
    layerMask
);
```

### Code mẫu — WallSensor.cs

Tạo Layer Wall, gán cho tường. Gắn script lên Player và chọn Wall trong ô Wall Layer.

```csharp
using UnityEngine;

public class WallSensor : MonoBehaviour
{
    [SerializeField] private float distance = 2f;
    [SerializeField] private LayerMask wallLayer;

    private void Update()
    {
        if (!Input.GetKeyDown(KeyCode.E))
        {
            return;
        }

        Vector2 origin = transform.position;

        RaycastHit2D hit = Physics2D.Raycast(
            origin,
            Vector2.right,
            distance,
            wallLayer
        );

        Debug.DrawRay(
            transform.position,
            Vector3.right * distance,
            Color.yellow,
            1f
        );

        if (hit.collider != null)
        {
            Debug.Log("Phat hien: " + hit.collider.name);
        }
        else
        {
            Debug.Log("Khong co tuong trong tam");
        }
    }
}
```

### Kết quả

Nhấn E:

- Có tường bên phải trong phạm vi: in tên tường.
- Không có: in thông báo không thấy.

Debug.DrawRay giúp quan sát tia trong Scene view khi bật Gizmos; nó không tạo đường đạn hiển thị trong game.

### Khi nào dùng?

Khi cần kiểm tra dọc một đường thẳng.

**Lưu ý:** Ví dụ chỉ kiểm tra Layer Wall để tránh tia tự trúng Collider của Player.

## 9. Physics2D.OverlapCircleAll — Tìm đối tượng trong vùng tròn

### Lý thuyết

OverlapCircleAll trả về các Collider 2D đang chồng lấn một vùng tròn.

| Raycast | OverlapCircleAll |
| --- | --- |
| Kiểm tra theo một hướng | Kiểm tra một vùng |
| Phù hợp dò phía trước | Phù hợp tìm quanh một điểm |

Hàm trả về **Collider**, không trực tiếp trả về danh sách nhân vật. Một đối tượng có nhiều Collider có thể xuất hiện qua nhiều kết quả. [Unity — Physics2D](https://docs.unity.com/en-us/engine/6000.0/script-reference/unityengine/physics2d)

### Mục đích sử dụng

Tìm kẻ địch gần Player hoặc xác định đối tượng trong phạm vi vụ nổ.

### Cú pháp

```csharp
Collider2D[] results = Physics2D.OverlapCircleAll(
    center,
    radius,
    layerMask
);
```

### Code mẫu — NearbyEnemyScanner.cs

Tạo Layer Enemy, gán cho các đối tượng kẻ địch có Collider 2D.

```csharp
using UnityEngine;

public class NearbyEnemyScanner : MonoBehaviour
{
    [SerializeField] private float radius = 3f;
    [SerializeField] private LayerMask enemyLayer;

    private void Update()
    {
        if (!Input.GetKeyDown(KeyCode.Q))
        {
            return;
        }

        Collider2D[] results = Physics2D.OverlapCircleAll(
            transform.position,
            radius,
            enemyLayer
        );

        Debug.Log($"So Collider tim thay: {results.Length}");

        foreach (Collider2D result in results)
        {
            Debug.Log(result.gameObject.name);
        }
    }
}
```

### Kết quả

Nếu vùng tròn chồng lấn Collider của Enemy_01 và Enemy_02:

```text
So Collider tim thay: 2
Enemy_01
Enemy_02
```

Thứ tự hai tên trong kết quả không cần giống ví dụ.

### Khi nào dùng?

Khi cần tìm nhiều đối tượng quanh một vị trí.

Vùng kiểm tra này không tự xét vật cản che giữa Player và Enemy. Nếu cần kiểm tra có nhìn thấy mục tiêu hay không, có thể kết hợp thêm Raycast.

## 10. Quaternion.Euler, Mathf.Atan2 và hướng xoay 2D

### Lý thuyết

Trong game 2D, ta thường cần xoay nhân vật hoặc nòng súng về phía mục tiêu.

```text
Lấy vị trí mục tiêu → Tính vector hướng → Tính góc
→ Gán góc xoay quanh Z
```

| Thành phần | Vai trò |
| --- | --- |
| `target.position - transform.position` | Hướng từ đối tượng đến mục tiêu |
| `Mathf.Atan2(y, x)` | Tính góc của hướng so với trục X dương, kết quả bằng radian |
| `Mathf.Rad2Deg` | Đổi radian sang độ |
| `Quaternion.Euler(0, 0, angle)` | Tạo góc xoay quanh Z |

### Mục đích sử dụng

Cho nòng súng hoặc hình ảnh nhân vật hướng về mục tiêu.

### Code mẫu — AimAtTarget.cs

Gắn lên hình ảnh nòng súng hoặc GameObject không bị Rigidbody vật lý điều khiển góc xoay.

```csharp
using UnityEngine;

public class AimAtTarget : MonoBehaviour
{
    [SerializeField] private Transform target;
    [SerializeField] private float angleOffset;

    private void Update()
    {
        if (target == null)
        {
            return;
        }

        Vector2 direction =
            target.position - transform.position;

        if (direction.sqrMagnitude < 0.0001f)
        {
            return;
        }

        float angle =
            Mathf.Atan2(direction.y, direction.x)
            * Mathf.Rad2Deg;

        transform.rotation = Quaternion.Euler(
            0f,
            0f,
            angle + angleOffset
        );
    }
}
```

### Ví dụ và kết quả

Giả sử hình gốc hướng sang phải và angleOffset = 0:

| Mục tiêu nằm ở | Góc gần đúng |
| --- | --- |
| Bên phải | 0° |
| Phía trên | 90° |
| Bên trái | 180° hoặc góc tương đương |
| Phía dưới | -90° hoặc góc tương đương |

Nếu hình gốc hướng lên trên, có thể đặt angleOffset = -90 để điều chỉnh.

### Khi nào dùng?

Khi xoay nòng súng về kẻ địch hoặc cho một đối tượng nhìn về mục tiêu.

Nếu chính đối tượng có Rigidbody 2D đang được mô phỏng, cần chọn cách điều khiển xoay qua Rigidbody thay vì đồng thời ghi đè Transform.

## 11. Prefab — Tạo mẫu đối tượng dùng lại

### Lý thuyết

**Prefab là một Asset lưu cấu hình của GameObject**, gồm các Component, giá trị thuộc tính và các GameObject con. Từ một Prefab, ta có thể tạo nhiều đối tượng trong Scene mà không phải cấu hình lại từ đầu. [Unity — Prefab](https://docs.unity.com/en-us/engine/6000.0/manual/working-with-gameobjects/prefabs)

Phân biệt:

| Khái niệm | Nằm ở đâu? | Vai trò |
| --- | --- | --- |
| Prefab Asset | Project | Mẫu dùng để tạo đối tượng |
| Prefab Instance | Hierarchy/Scene | Một đối tượng được tạo từ mẫu |
| Prefab Variant | Project | Biến thể kế thừa cấu hình từ một Prefab gốc |

Ví dụ: Enemy là Prefab gốc; Enemy_Red là một Variant đổi màu đỏ. Trong Scene có thể có nhiều instance của mỗi loại.

### Mục đích sử dụng

Tạo nhiều kẻ địch, viên đạn, vật phẩm hoặc bức tường có cùng cấu hình. Khi cần chỉnh mẫu chung, sửa Prefab thay vì sửa từng đối tượng.

### 11.1. Tạo Prefab

**Thao tác**

1. Tạo hình vuông tên Enemy trong Scene.
2. Thêm Sprite Renderer và Box Collider 2D; chọn màu mong muốn.
3. Tạo thư mục `Assets/Prefabs` trong Project.
4. Kéo Enemy từ Hierarchy vào thư mục Prefabs.

**Kết quả:** Trong Project xuất hiện `Enemy.prefab`; đối tượng trong Scene trở thành instance liên kết với Prefab đó.

Kéo Enemy.prefab từ Project vào Scene hai lần để tạo thêm hai instance. [Unity — Tạo Prefab](https://docs.unity.com/en-us/engine/6000.0/manual/working-with-gameobjects/prefabs/creating)

### 11.2. Chỉnh sửa Prefab và Override

**Lý thuyết**

- Sửa Prefab Asset là thay đổi mẫu chung.
- Sửa một instance trong Scene có thể tạo **override**: giá trị riêng của instance đó.
- Instance nhận cập nhật từ Prefab đối với những thuộc tính chưa bị override.

**Thao tác sửa mẫu**

1. Nhấp đúp Enemy.prefab trong Project để mở Prefab Mode.
2. Chỉnh màu Sprite Renderer hoặc thông số Component.
3. Lưu Prefab; nếu Auto Save đang bật thì thay đổi được lưu tự động.
4. Quay lại Scene và quan sát các instance.

**Ví dụ:** Prefab Enemy có màu xanh. Đổi màu riêng một instance thành đỏ. Sau đó đổi màu Prefab gốc thành vàng.

**Kết quả:** Instance có override màu đỏ vẫn đỏ; các instance chưa override màu chuyển sang vàng.

Trong mục Overrides của instance:

| Thao tác | Ý nghĩa |
| --- | --- |
| Apply | Đưa thay đổi được chọn từ instance về Prefab Asset |
| Revert | Bỏ thay đổi riêng được chọn, lấy lại giá trị từ Prefab |

Chỉ Apply những thay đổi muốn dùng chung. Vị trí và cách hiển thị các nút có thể khác theo phiên bản Unity. [Unity — Override Prefab](https://docs.unity.com/en-us/engine/6000.0/manual/working-with-gameobjects/prefabs/override/prefab-instance-overrides)

### 11.3. Prefab Variant

**Lý thuyết**

Prefab Variant kế thừa cấu hình của Prefab gốc và lưu những thay đổi riêng. Đây là quan hệ giữa các Asset, không phải khai báo kế thừa class C#.

**Mục đích sử dụng:** Tạo nhiều loại kẻ địch có cấu trúc chung nhưng khác màu, kích thước hoặc thông số.

**Thao tác**

1. Kéo Enemy.prefab vào Scene.
2. Chọn instance đó, đổi màu thành đỏ.
3. Kéo instance vào một vị trí trống trong thư mục Prefabs.
4. Khi Unity hỏi, chọn **Prefab Variant** và đặt tên Enemy_Red.

**Ví dụ và kết quả:** Enemy_Red có màu đỏ, vẫn kế thừa cấu hình chung từ Enemy. Khi thêm Component mới vào Prefab gốc, Variant kế thừa Component đó; thuộc tính màu đã override vẫn giữ màu đỏ. [Unity — Prefab Variant](https://docs.unity.cn/6000.3/Documentation/Manual/PrefabVariants.html)

### 11.4. Unpack và Unpack Completely

**Lý thuyết**

Unpack tháo liên kết Prefab của instance được chọn, giữ các GameObject và cấu hình hiện tại trong Scene. Prefab Asset trong Project vẫn còn.

**Thao tác**

```text
Nhấp chuột phải instance trong Hierarchy
→ Prefab → Unpack
```

Với Prefab thường không chứa Prefab lồng nhau, kết quả là một GameObject thông thường.

**Phân biệt:**

- Unpack có thể giữ lại các Prefab lồng bên trong. Nếu instance là Variant, thao tác này có thể còn giữ liên kết với Prefab gốc.
- **Unpack Completely** tháo toàn bộ các liên kết Prefab trong cấu trúc được chọn.

**Ví dụ:** Unpack Completely một instance Enemy, sau đó đổi màu Enemy.prefab trong Project. Đối tượng đã tháo liên kết không nhận cập nhật đó. [Unity — Unpack](https://docs.unity.com/en-us/engine/6000.3/manual/working-with-gameobjects/prefabs/unpacking-prefab-instances)

### Khi nào dùng?

- Prefab: nhiều đối tượng dùng chung cấu hình.
- Variant: tạo một mẫu biến thể vẫn liên hệ với mẫu gốc.
- Unpack: cần chỉnh đối tượng độc lập với mẫu.

**Kiểm tra nhanh:** Sửa màu riêng một instance có tự đổi màu tất cả instance khác không? Muốn sửa màu chung thì nên sửa ở đâu?

## 12. Instantiate — Tạo đối tượng khi game đang chạy

### Lý thuyết

Instantiate tạo một bản sao từ đối tượng được truyền vào. Với Prefab GameObject, bản sao có các Component và đối tượng con của mẫu. Hàm trả về đối tượng vừa tạo để ta tiếp tục sử dụng. [Unity — Instantiate](https://docs.unity.com/en-us/engine/6000.0/script-reference/unityengine/object/instantiate)

Trong ví dụ dưới, biến enemyPrefab tham chiếu tới **Prefab Asset trong Project**, còn enemy là **đối tượng vừa tạo trong Scene**.

### Mục đích sử dụng

Sinh kẻ địch, tạo đạn khi bắn hoặc tạo vật phẩm trong lúc chơi.

### Cú pháp

```csharp
GameObject instance = Instantiate(prefab, position, rotation);
```

| Tham số | Ý nghĩa |
| --- | --- |
| prefab | Đối tượng mẫu cần sao chép |
| position | Vị trí thế giới của đối tượng mới |
| rotation | Góc xoay của đối tượng mới |

`Quaternion.identity` biểu diễn góc xoay đơn vị, tương ứng không xoay so với các trục thế giới.

### Chuẩn bị

1. Tạo Enemy.prefab theo mục 11.
2. Tạo Empty GameObject tên SpawnPoint, đặt tại vị trí muốn sinh Enemy.
3. Tạo Empty GameObject tên Spawner, gắn script bên dưới.
4. Kéo Enemy.prefab từ Project vào ô Enemy Prefab.
5. Kéo SpawnPoint từ Hierarchy vào ô Spawn Point.

### Code mẫu — EnemySpawner.cs

```csharp
using UnityEngine;

public class EnemySpawner : MonoBehaviour
{
    [SerializeField] private GameObject enemyPrefab;
    [SerializeField] private Transform spawnPoint;

    private void Update()
    {
        if (!Input.GetKeyDown(KeyCode.Space))
        {
            return;
        }

        if (enemyPrefab == null || spawnPoint == null)
        {
            Debug.LogWarning("Chua gan Prefab hoac SpawnPoint.");
            return;
        }

        GameObject enemy = Instantiate(
            enemyPrefab,
            spawnPoint.position,
            spawnPoint.rotation
        );

        Debug.Log("Da tao: " + enemy.name);
    }
}
```

### Kết quả

Mỗi lần nhấn Space tạo một Enemy tại SpawnPoint. Giữ phím không tạo liên tục vì dùng GetKeyDown.

Nếu không có phần di chuyển, các Enemy có thể chồng lên nhau tại cùng vị trí; quan sát Hierarchy để thấy số đối tượng tăng. Ví dụ này chỉ minh họa tạo đối tượng, chưa cần thêm Rigidbody hay cơ chế chiến đấu.

Prefab gốc trong Project vẫn được giữ nguyên. Các Component của bản sao hoạt động theo vòng đời Unity; nếu mẫu đang tắt thì bản sao cũng được tạo ở trạng thái tắt.

### Khi nào dùng?

Khi đối tượng chỉ cần xuất hiện sau một hành động hoặc một thời điểm trong game. Nếu cần tạo nhiều đối tượng liên tục với tần suất cao, sẽ học thêm Object Pooling ở buổi sau.

**Kiểm tra nhanh:** Nếu spawnPoint.position là `(2, 1, 0)`, đối tượng mới xuất hiện ở đâu? Vì sao nhấn Space nhiều lần nhưng có thể chỉ nhìn thấy một hình?

## 13. Destroy — Hủy đối tượng

### Lý thuyết

Destroy yêu cầu Unity hủy một đối tượng. Có thể hủy GameObject hoặc một Component riêng lẻ, ngay ở cuối chu kỳ xử lý phù hợp hoặc sau một khoảng trễ.

```csharp
Destroy(gameObject);
Destroy(gameObject, 3f);
Destroy(this);
```

| Lệnh | Ý nghĩa |
| --- | --- |
| `Destroy(gameObject)` | Hủy GameObject chứa script, gồm Component và đối tượng con |
| `Destroy(gameObject, 3f)` | Lên lịch hủy GameObject sau 3 giây thời gian game |
| `Destroy(this)` | Chỉ hủy Component script hiện tại |

Destroy không hủy tức thì ngay tại dòng gọi. Không dùng nó như một câu lệnh return; các lệnh phía sau trong phương thức vẫn có thể tiếp tục chạy.

Khoảng trễ chịu ảnh hưởng của Time.timeScale. Khi tạm dừng bằng timeScale = 0, thời gian chờ hủy chưa tiếp tục trôi. [Unity — Destroy](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityengine/object/destroy)

### Mục đích sử dụng

Xóa đạn đã hết thời gian tồn tại, kẻ địch bị tiêu diệt hoặc hiệu ứng đã kết thúc.

### Code mẫu — AutoDestroy.cs

Gắn script này lên Enemy.prefab trong Prefab Mode và lưu lại:

```csharp
using UnityEngine;

public class AutoDestroy : MonoBehaviour
{
    [SerializeField] private float lifetime = 3f;

    private void Start()
    {
        Destroy(gameObject, lifetime);
    }
}
```

### Ví dụ và kết quả

Dùng EnemySpawner ở mục 12, nhấn Space tạo Enemy:

```text
Nhấn Space → Enemy được tạo
→ Start của AutoDestroy chạy
→ Sau khoảng 3 giây thời gian game, Enemy bị hủy
```

Mỗi Enemy có thời gian chờ riêng tính từ khi Start của nó chạy. Việc hủy instance trong lúc chơi không xóa Enemy.prefab trong Project.

### Phân biệt Destroy và SetActive(false)

| Thao tác | Kết quả |
| --- | --- |
| `Destroy(gameObject)` | Đối tượng bị hủy, không thể bật lại chính instance đó |
| `gameObject.SetActive(false)` | Đối tượng còn tồn tại nhưng bị tắt; có thể bật lại bằng SetActive(true) |

Nếu chỉ muốn ẩn tạm hoặc dùng lại đối tượng, cân nhắc tắt thay vì hủy.

### Khi nào dùng?

- Đạn bay quá lâu hoặc ra khỏi vùng chơi.
- Kẻ địch đã bị tiêu diệt.
- Hiệu ứng chỉ tồn tại trong thời gian ngắn.

**Kiểm tra nhanh:** Muốn chỉ xóa script AutoDestroy mà giữ hình ảnh Enemy thì dùng Destroy(this) hay Destroy(gameObject)?

## Thực hành cuối buổi — Player có cảm biến

**Thời gian gợi ý: 20–30 phút.**

### Yêu cầu

1. Tạo Player di chuyển bằng WASD, có Rigidbody 2D và Collider 2D.
2. Tạo một tường phía bên phải và hai Enemy có Collider 2D.
3. Nhấn E để kiểm tra có tường trong phạm vi 2 đơn vị bên phải.
4. Nhấn Q để tìm các Collider Enemy trong bán kính 3 đơn vị.
5. Nhấn P để tạm dừng và tiếp tục.
6. Tạo một hình chữ nhật làm nòng súng, cho nó xoay về một Enemy được gán trong Inspector.

### Gợi ý

- Đọc Input trong Update, điều khiển Rigidbody trong FixedUpdate.
- Tạo riêng Layer Wall, Enemy và gán đúng LayerMask.
- Gắn script xoay lên nòng súng con, không gắn lên cùng Rigidbody đang khóa xoay Z của Player.
- Kiểm tra tham chiếu trước khi dùng.
- Không gắn đồng thời nhiều script cùng ghi vận tốc cho Player.

### Tự kiểm tra

- Thả phím thì Player có dừng không?
- Nhấn E khi tường ở ngoài phạm vi có báo không tìm thấy không?
- Đưa một Enemy ra xa thì kết quả Q có thay đổi không?
- Đang Pause có nhấn P để tiếp tục được không?
- Mục tiêu nằm phía trên thì nòng súng có hướng lên không?
