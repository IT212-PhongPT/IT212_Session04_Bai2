# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

* **Họ và tên:** Phạm Thanh Phong
* **Mã sinh viên:** N24DTCN120
* **Lớp:** IT212 - AI Application in Action

---

## 1. Nội dung Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một chuyên gia gỡ lỗi Java (Java Debugger) giàu kinh nghiệm. Nhiệm vụ của bạn là phân tích đoạn mã nguồn và dấu vết lỗi (Stack Trace) dưới đây để hỗ trợ tôi sửa lỗi.

Mã nguồn gặp lỗi:
import java.util.List;

public class UserManager {
    private List<String> users; 
   
    public void addUser(String user) {
        users.add(user); 
    }
}

Stack Trace lỗi xuất hiện ở Console:
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
    at UserManager.addUser(UserManager.java:7)
    at Main.main(Main.java:6)

Yêu cầu đầu ra:
1. Giải thích nguyên nhân gốc rễ (Root Cause) gây ra lỗi NullPointerException dựa trên mã nguồn và dòng lỗi được chỉ ra trong Stack Trace.
2. Đề xuất phương án sửa lỗi an toàn nhất (khởi tạo danh sách bằng ArrayList) mà vẫn đảm bảo giữ vững tính bao đóng (Encapsulation) của lập trình hướng đối tượng (OOP).
3. Cung cấp mã nguồn Java của lớp `UserManager` hoàn chỉnh và an toàn sau khi đã gỡ lỗi.
```

---

## 2. Đoạn mã nguồn Java hoàn chỉnh và an toàn do AI sinh ra

### Phản hồi từ AI:

> ### 1. Phân tích nguyên nhân gốc rễ (Root Cause)
> Dựa trên Stack Trace và mã nguồn cung cấp:
> - Dòng gây lỗi là `users.add(user);` tại `UserManager.addUser(UserManager.java:7)`.
> - Nguyên nhân là do thuộc tính `private List<String> users;` mới chỉ được khai báo kiểu dữ liệu tham chiếu chứ **chưa được khởi tạo** bộ nhớ (giá trị mặc định ban đầu là `null`).
> - Khi chương trình gọi phương thức `addUser()`, hàm thực hiện hành động thêm phần tử vào danh sách `users` đang bị `null`, dẫn đến hệ thống ném ra ngoại lệ `java.lang.NullPointerException`.

> ### 2. Giải pháp khắc phục đảm bảo tính bao đóng (Encapsulation)
> Để sửa lỗi này một cách an toàn mà không phá vỡ tính bao đóng:
> - Ta khởi tạo danh sách `users` trực tiếp dưới dạng `new ArrayList<>()` ngay khi khai báo hoặc trong hàm khởi tạo (Constructor) của lớp `UserManager`. Điều này đảm bảo danh sách không bao giờ bị `null` khi các phương thức khác gọi tới nó.
> - Thuộc tính `users` vẫn được giữ phạm vi truy cập `private` để ngăn các lớp bên ngoài tự ý thay đổi đối tượng danh sách này trực tiếp, bảo vệ cấu trúc bên trong của lớp `UserManager`.

### Mã nguồn Java hoàn chỉnh sau khi gỡ lỗi:

```java
import java.util.ArrayList;
import java.util.List;

public class UserManager {
    // Khởi tạo danh sách bằng ArrayList ngay tại thời điểm khai báo
    // Sử dụng 'final' để đảm bảo tham chiếu danh sách không bị gán lại sang null/đối tượng khác
    private final List<String> users = new ArrayList<>();

    /**
     * Thêm người dùng mới vào danh sách.
     * @param user Tên người dùng cần thêm
     */
    public void addUser(String user) {
        // Kiểm tra điều kiện biên để tránh thêm giá trị null vào danh sách
        if (user == null || user.trim().isEmpty()) {
            throw new IllegalArgumentException("Tên người dùng không được phép null hoặc rỗng.");
        }
        users.add(user);
    }

    /**
     * Lấy danh sách người dùng (Getter an toàn).
     * @return List<String> Bản sao danh sách người dùng để bảo toàn tính bao đóng
     */
    public List<String> getUsers() {
        // Trả về một bản sao danh sách mới để ngăn chặn việc chỉnh sửa trực tiếp danh sách nội bộ từ bên ngoài
        return new ArrayList<>(this.users);
    }
}
```
