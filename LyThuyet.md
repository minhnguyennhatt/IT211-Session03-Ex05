# Bài tập 5: Thiết kế API quản lý thư viện

## 1. Thiết kế endpoint API

### Bảng thiết kế API

| Chức năng                 | Method | URL                                 | Thành công       | Lỗi có thể xảy ra                                                                                  |
| ------------------------- | ------ | ----------------------------------- | ---------------- | -------------------------------------------------------------------------------------------------- |
| Lấy danh sách tất cả sách | GET    | `/books`                            | `200 OK`         | `500 Internal Server Error`: lỗi server; `503 Service Unavailable`: server tạm thời không sẵn sàng |
| Lấy chi tiết sách theo id | GET    | `/books/{id}`                       | `200 OK`         | `404 Not Found`: không tìm thấy sách; `400 Bad Request`: id không hợp lệ                           |
| Thêm sách mới             | POST   | `/books`                            | `201 Created`    | `400 Bad Request`: dữ liệu thiếu/sai; `409 Conflict`: sách đã tồn tại                              |
| Cập nhật toàn bộ sách     | PUT    | `/books/{id}`                       | `200 OK`         | `404 Not Found`: không tìm thấy sách; `400 Bad Request`: dữ liệu cập nhật không hợp lệ             |
| Xóa sách theo id          | DELETE | `/books/{id}`                       | `204 No Content` | `404 Not Found`: không tìm thấy sách; `400 Bad Request`: id không hợp lệ                           |
| Tìm sách theo tác giả     | GET    | `/books?author=Nguyen%20Nhat%20Anh` | `200 OK`         | `400 Bad Request`: thiếu author; `404 Not Found`: không có kết quả                                 |

---

# 2. Ví dụ request/response JSON

## 2.1. Thêm một sách mới thành công

### Request

```http
POST /books HTTP/1.1
Content-Type: application/json
Accept: application/json
```

### Body gửi lên

```json
{
  "title": "Cho toi xin mot ve di tuoi tho",
  "author": "Nguyen Nhat Anh",
  "year": 2008,
  "available": true
}
```

### Response

```http
HTTP/1.1 201 Created
Content-Type: application/json
```

```json
{
  "id": 1,
  "title": "Cho toi xin mot ve di tuoi tho",
  "author": "Nguyen Nhat Anh",
  "year": 2008,
  "available": true,
  "message": "Them sach thanh cong"
}
```

---

## 2.2. Tìm sách theo tác giả không có kết quả

### Request

```http
GET /books?author=TacGiaKhongTonTai HTTP/1.1
Accept: application/json
```

### Response

```http
HTTP/1.1 404 Not Found
Content-Type: application/json
```

```json
{
  "status": 404,
  "message": "Khong tim thay sach nao cua tac gia nay",
  "data": []
}
```

---

# 3. Dữ liệu mẫu cho Mock Server

## GET `/books`

```json
[
  {
    "id": 1,
    "title": "Cho toi xin mot ve di tuoi tho",
    "author": "Nguyen Nhat Anh",
    "year": 2008,
    "available": true
  },
  {
    "id": 2,
    "title": "De Men Phieu Luu Ky",
    "author": "To Hoai",
    "year": 1941,
    "available": true
  },
  {
    "id": 3,
    "title": "Tat Den",
    "author": "Ngo Tat To",
    "year": 1939,
    "available": false
  }
]
```

## GET `/books/1`

```json
{
  "id": 1,
  "title": "Cho toi xin mot ve di tuoi tho",
  "author": "Nguyen Nhat Anh",
  "year": 2008,
  "available": true
}
```

## POST `/books`

```json
{
  "id": 4,
  "title": "Mat Biec",
  "author": "Nguyen Nhat Anh",
  "year": 1990,
  "available": true,
  "message": "Them sach thanh cong"
}
```

## PUT `/books/1`

```json
{
  "id": 1,
  "title": "Cho toi xin mot ve di tuoi tho - Updated",
  "author": "Nguyen Nhat Anh",
  "year": 2008,
  "available": false,
  "message": "Cap nhat sach thanh cong"
}
```

## DELETE `/books/1`

Status:

```text
204 No Content
```

Không cần body trả về.

## GET `/books?author=Nguyen%20Nhat%20Anh`

```json
[
  {
    "id": 1,
    "title": "Cho toi xin mot ve di tuoi tho",
    "author": "Nguyen Nhat Anh",
    "year": 2008,
    "available": true
  },
  {
    "id": 4,
    "title": "Mat Biec",
    "author": "Nguyen Nhat Anh",
    "year": 1990,
    "available": true
  }
]
```
