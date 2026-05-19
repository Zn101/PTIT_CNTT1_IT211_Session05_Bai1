1. REST yêu cầu dùng danh từ (số nhiều) cho URL, không dùng động từ.

Đúng.

Ví dụ đúng:

* `/students`
* `/products/1`

Ví dụ sai:

* `/getStudents`
* `/createProduct`

---

2. Ví dụ API quản lý sinh viên

Ví dụ đúng:

* `GET /students`
* `POST /students`

Ví dụ sai:

* `GET /getAllStudents`
* `DELETE /deleteStudent/1`

---

3. Các phương thức HTTP

GET

* Dùng để lấy dữ liệu.
* Thường không có body.

POST

* Dùng để tạo mới dữ liệu.
* Thường có body.

PUT

* Dùng để cập nhật toàn bộ dữ liệu.
* Thường có body.

PATCH

* Dùng để cập nhật một phần dữ liệu.
* Thường có body.

DELETE

* Dùng để xóa dữ liệu.
* Thường không có body.

---

4. Phân biệt PUT và PATCH

Sản phẩm ban đầu:

```json id="7a2b0n"
{
  "id": 1,
  "name": "Bút bi",
  "price": 5000
}
```

Nếu dùng:

```http
PUT /products/1
```

Body:

```json id="84w2ed"
{
  "name": "Bút mực"
}
```

Kết quả:

* PUT cập nhật toàn bộ.
* `price` có thể bị mất hoặc thành `0`.

Ví dụ:

```json id="j8w0qx"
{
  "id": 1,
  "name": "Bút mực",
  "price": 0
}
```

---

Nếu dùng:

```http
PATCH /products/1
```

Body:

```json id="0wq9ax"
{
  "name": "Bút mực"
}
```

Kết quả:

* Chỉ cập nhật field `name`.
* `price` giữ nguyên.

Ví dụ:

```json id="m4z2qo"
{
  "id": 1,
  "name": "Bút mực",
  "price": 5000
}
```

Khác biệt:

* PUT thay toàn bộ dữ liệu.
* PATCH chỉ sửa một phần dữ liệu.

---

5. HTTP Status Codes

200

* Ý nghĩa: Thành công.
* Ví dụ: GET danh sách sinh viên thành công.

201

* Ý nghĩa: Tạo mới thành công.
* Ví dụ: POST tạo sinh viên mới.

204

* Ý nghĩa: Thành công nhưng không có dữ liệu trả về.
* Ví dụ: DELETE xóa sinh viên thành công.

400

* Ý nghĩa: Request sai dữ liệu.
* Ví dụ: Thiếu field bắt buộc trong JSON.

404

* Ý nghĩa: Không tìm thấy tài nguyên.
* Ví dụ: Không tồn tại sinh viên id = 10.

500

* Ý nghĩa: Lỗi phía server.
* Ví dụ: Server crash hoặc lỗi database.
