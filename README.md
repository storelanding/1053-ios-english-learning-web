# AI English: Speak & Learn

Site tĩnh tiếng Anh cho iOS. Đưa các file đã theo dõi trong Git lên hosting, không tải thư mục làm việc chứa local.properties hay .code12. Không cần lệnh build.

- Cloudflare Pages — Workers & Pages → Create → Pages → Connect to Git. Chọn repo, preset None, output directory `/`. Thêm tên miền trong Custom domains.
- Vercel — Add New → Project → import repo. Chọn Other, output directory `.`. Thêm tên miền trong Settings → Domains.

Tên miền cần trùng website nhà phát triển trên App Store. Kiểm tra sau khi cấu hình bằng các đường dẫn sau.

- `https://<tên miền>/app-ads.txt` hiện chỉ có dòng chú thích theo cấu hình.
- `https://<tên miền>/policies.html` để khai Privacy Policy URL.
- `https://<tên miền>/policies.html#delete-data` để hướng dẫn yêu cầu xoá dữ liệu.

Khi có URL App Store và tên miền, cập nhật metadata và tạo lại site để thêm nút tải và sitemap. HTML tĩnh không tự đọc site.json.
