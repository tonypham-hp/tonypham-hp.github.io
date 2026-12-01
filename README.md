# tonypham-hp.github.io

Portfolio cá nhân của Huy Phạm (Phạm Quang Huy · Tony). Trang tĩnh, không cần build.

## Cấu trúc

```
index.html        toàn bộ trang (HTML + CSS + JS + bản dịch VI/EN/JA)
avatar.jpg        ảnh đại diện
images/           ảnh dự án, thành tích, logo đối tác
.nojekyll         để GitHub Pages phục vụ file nguyên trạng
```

## Đưa lên GitHub Pages

1. Trên GitHub, tạo repo **Public** tên đúng là `tonypham-hp.github.io`.
2. Giải nén file zip, vào repo chọn **Add file → Upload files**, kéo **toàn bộ nội dung bên trong** thư mục (không kéo cả thư mục ngoài) rồi **Commit changes**.
   - File `.nojekyll` bị ẩn trên một số máy. Nếu không thấy thì bỏ qua, trang vẫn chạy.
3. Vào **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main` / `(root)` → **Save**.
4. Đợi 1–2 phút rồi mở https://tonypham-hp.github.io

## Sửa nhanh

| Muốn đổi | Làm gì |
|---|---|
| Nội dung tiếng Việt | Sửa trực tiếp chữ trong `index.html` |
| Bản dịch EN/JA | Tìm khoá `data-i="..."` của đoạn đó, sửa trong `const I18N={...}` ở cuối file |
| Ảnh đại diện | Thay `avatar.jpg`, giữ nguyên tên file |
| Thêm dự án | Copy một khối `<article class="proj">`, ảnh để trong `images/` |

Sau mỗi lần sửa, upload lại file đã sửa lên repo, GitHub tự cập nhật trang sau khoảng 1 phút.
