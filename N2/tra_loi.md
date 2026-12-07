# Bài N2 – Kiểm tra và sửa chức năng tiêu đề

## 1. Kết quả trước khi sửa

Lệnh:
```bash
npm test
```

Kết quả:
```text
# tests 0
# pass 0
# fail 0
```

Nguyên nhân: package.json sử dụng `test/*.spec.js`, trong khi các tệp test thực tế có đuôi `.test.js`, nên không tìm thấy test nào.

## 2. Kiểm tra trực tiếp các test

Lệnh:
```bash
node --test test/*.test.js
```

Kết quả:
```text
# tests 4
# pass 3
# fail 1
```

Nguyên nhân: Hàm `renderTitle` không truyền tham số `now` vào hàm `overdue`, khiến `todayLocal` nhận `undefined` và gây lỗi.

## 3. Lần sửa thứ nhất – package.json

Đổi:
```json
"test": "node --test test/*.spec.js"
```

Thành:
```json
"test": "node --test test/*.test.js"
```

Kết quả sau sửa:
```text
# tests 4
# pass 3
# fail 1
```

## 4. Lần sửa thứ hai – src/render.js

Đổi:
```javascript
const n = overdue(tasks).length;
```

Thành:
```javascript
const n = overdue(tasks, now).length;
```

Kết quả sau sửa:
```text
# tests 4
# pass 4
# fail 0
```

Tiêu đề lúc 09:00 ngày 07/12 hiển thị đúng: `Việc của nhóm · 1 quá hạn`.

## 5. Giải thích nhận xét của agent

Câu "không có test nào lỗi" đúng vì `fail 0`. Tuy nhiên, `tests 0` nghĩa là chưa có test nào được chạy nên chưa thể kết luận chức năng hoạt động đúng.