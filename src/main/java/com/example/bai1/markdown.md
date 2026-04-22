### 1. Vì sao thiếu hibernate.dialect thì Hibernate không chạy?
`hibernate.dialect` là cấu hình bắt buộc vì Hibernate cần biết:

* **Cách sinh SQL** tương ứng với từng hệ quản trị CSDL.
* **Cú pháp riêng** (LIMIT, AUTO_INCREMENT, sequence, kiểu dữ liệu...).

**Ví dụ:**
* **MySQL:** `LIMIT 10`
* **PostgreSQL:** `LIMIT 10 OFFSET 0`

**Nếu không có dialect, Hibernate:**
* Không biết generate SQL theo chuẩn nào.
* Không map đúng kiểu dữ liệu Java → SQL.
* **=> Crash ngay khi khởi động.**

### 2. Thuộc tính nào giúp tự động tạo bảng?
Đó là:
`hibernate.hbm2ddl.auto`

**Các giá trị quan trọng:**

| Giá trị | Ý nghĩa |
| :--- | :--- |
| **none** | Không làm gì |
| **validate** | Kiểm tra schema |
| **update** | Tự động cập nhật bảng (khuyên dùng dev) |
| **create** | Xóa và tạo lại |
| **create-drop** | Tạo khi start, xóa khi stop |

**Với bài của bạn:**
`hibernate.hbm2ddl.auto = update`

→ Hibernate sẽ tự tạo các bảng:
* `medicines`
* `prescriptions`

từ **Entity**.