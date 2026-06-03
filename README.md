# iCool POS User Guide

Đây là static documentation site hướng dẫn vận hành IPOS/KPOS cho người mới.

## Cách mở local

Cách 1: mở trực tiếp file:

```text
docs/user-guide/index.html
```

Cách 2: chạy web server local để kiểm tra giống môi trường host:

```bash
cd docs/user-guide
python3 -m http.server 8088
```

Sau đó mở:

```text
http://localhost:8088
```

Hoặc chạy script:

```bash
./serve.sh
```

## Cách tách ra khỏi project

Copy nguyên thư mục này:

```text
docs/user-guide
```

Sang repo/server/thư mục riêng. Không cần copy `apps/` vì toàn bộ ảnh minh họa đã nằm trong:

```text
assets/screens/ipos
assets/screens/kpos
```

## Cách host nội bộ bằng Nginx

Ví dụ copy thư mục `user-guide` lên server tại:

```text
/var/www/icool-pos-user-guide
```

Nginx config tối giản:

```nginx
server {
    listen 80;
    server_name pos-guide.local;
    root /var/www/icool-pos-user-guide;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

## Cập nhật nội dung

- Sửa `index.html`.
- Nếu thêm ảnh mới, đặt vào `assets/screens/ipos` hoặc `assets/screens/kpos` và dùng đường dẫn tương đối.
- Không đưa credential, IP nội bộ nhạy cảm hoặc thông tin đăng nhập thật vào tài liệu.

## Tính năng trong tài liệu

- Sidebar/mục lục cố định.
- Phân section IPOS/KPOS rõ ràng.
- Ảnh click để phóng to.
- Nút In/PDF bằng trình duyệt.
- Có checklist, lỗi thường gặp và note ràng buộc vận hành.
# pos-guide
