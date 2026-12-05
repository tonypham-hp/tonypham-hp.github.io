# tonypham-hp.github.io

Portfolio cá nhân của Huy Phạm

## Cấu trúc

```
index.html        toàn bộ trang (HTML + CSS + JS + bản dịch VI/EN/JA)
avatar.jpg        ảnh đại diện
images/           ảnh dự án, thành tích, logo đối tác
.nojekyll         để GitHub Pages phục vụ file nguyên trạng
```

## Sửa nhanh

| Muốn đổi | Làm gì |
|---|---|
| Nội dung tiếng Việt | Sửa trực tiếp chữ trong `index.html` |
| Bản dịch EN/JA | Tìm khoá `data-i="..."` của đoạn đó, sửa trong `const I18N={...}` ở cuối file |
| Ảnh đại diện | Thay `avatar.jpg`, giữ nguyên tên file |
| Thêm dự án | Copy một khối `<article class="proj">`, ảnh để trong `images/` |

Sau mỗi lần sửa, upload lại file đã sửa lên repo, GitHub tự cập nhật trang sau khoảng 1 phút.
