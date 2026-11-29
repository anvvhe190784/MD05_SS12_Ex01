# MD05_SS12_Ex01 — Xử lý sự cố sập Nginx (Syntax Error)

## 1. Phân tích nguyên nhân lỗi
Thông báo lỗi từ Nginx:
```text
nginx: [emerg] unexpected "proxy_set_header" in /etc/nginx/sites-enabled/app.conf:7
```

Đoạn cấu hình lỗi gốc:
```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:8080      # <-- Dòng 6: THIẾU DẤU CHẤM PHẨY (;)
        proxy_set_header Host $host;          # <-- Dòng 7: Nginx báo unexpected tại đây
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

- **Nguyên nhân gốc rễ:** Dòng `6` (`proxy_pass http://localhost:8080`) **thiếu dấu chấm phẩy `;`** ở cuối chỉ thị.
- Trong cú pháp Nginx, mỗi directive phải kết thúc bằng `;`. Vì thiếu `;`, trình phân tích cú pháp (*parser*) coi từ khóa `proxy_set_header` ở dòng `7` là tham số thứ hai của `proxy_pass` ở dòng `6` nên báo lỗi `unexpected "proxy_set_header" ... :7`.

## 2. Cách sửa cấu hình (`app.conf`)
Xem file đã sửa hoàn chỉnh tại [`app.conf`](./app.conf).

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 3. Lệnh kiểm tra cấu hình & khởi động lại dịch vụ
1. **Kiểm tra cú pháp trước khi nạp lại (bắt buộc):**
   ```bash
   sudo nginx -t
   ```
   Kết quả hợp lệ phải hiển thị:
   ```text
   nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
   nginx: configuration file /etc/nginx/nginx.conf test is successful
   ```
2. **Nạp lại / khởi động lại dịch vụ Nginx:**
   - Nếu Nginx **đang chạy** (muốn áp dụng không gián đoạn kết nối):
     ```bash
     sudo systemctl reload nginx
     ```
   - Nếu Nginx **đã bị dừng / sập trước đó**:
     ```bash
     sudo systemctl start nginx
     # hoặc: sudo systemctl restart nginx
     ```
   - Kiểm tra trạng thái hoạt động:
     ```bash
     sudo systemctl status nginx
     ```

## 4. Kiểm chứng cú pháp
File `app.conf` đã được kiểm tra bằng `nginx -t` trong container `nginx:alpine` cho kết quả `syntax is ok` và `test is successful`.
