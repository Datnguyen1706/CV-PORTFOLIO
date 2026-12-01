# Portfolio & CV — Nguyễn Chí Đạt (LHU 25CT111)

Dự án đã được tách thành **từng trang HTML độc lập** để dễ dàng nhúng vào từng trang trên **Google Sites** (Trang chủ, Giới thiệu, Kỹ năng, Dự án, Kinh nghiệm, Triết lý sống, Liên hệ), đồng thời vẫn giữ nguyên bản đầy đủ `index.html`.

## Danh sách các file trang đã tách

| File | Trang tương ứng trên Google Sites | Nội dung chính |
| :--- | :--- | :--- |
| `trang-chu.html` | **Trang chủ** | Giới thiệu tổng quan, nút CTA, liên kết nhanh, Thẻ sinh viên 3D lật/kéo thả, CV Studio (A4 PDF) |
| `gioi-thieu.html` | **Giới thiệu** | Thông tin cá nhân, Ảnh chân dung soi kính lúp (Spotlight), 4 định hướng chuyên môn & mục **Học vấn** (kèm ảnh Lễ Trưởng Thành & Tri Ân) |
| `ky-nang.html` | **Kỹ năng & Chứng chỉ** | 4 nhóm kỹ năng (UI/UX, Video, Fullstack, IoT), kỹ năng mềm, xem minh chứng chứng chỉ |
| `du-an.html` | **Dự án của tôi** | Bộ lọc dự án, mô hình 3D Three.js xoay tương tác, thẻ dự án & modal xem mã nguồn |
| `kinh-nghiem.html` | **Kinh nghiệm** | Kinh nghiệm thực hành Lab IoT/AI và phát triển Website Fullstack & Media |
| `triet-ly-song.html` | **Triết lý sống** | Khung Quan điểm công việc & Quan điểm cuộc sống (dễ chỉnh sửa hoặc thay bằng chữ trên Google Sites) |
| `lien-he.html` | **Liên hệ** | Thẻ sao chép nhanh SĐT/Email/GitHub, soạn tin nhắn (Zalo/Messenger/Email), Google Maps LHU, Guestbook |
| `index.html` | **Bản gộp đầy đủ** | Toàn bộ các phần trong 1 trang duy nhất |
| `assets/avatar.jpg` | **Ảnh đại diện** | Ảnh dùng chung (có thể thay thế trực tiếp bằng ảnh cùng tên) |
| `assets/graduation.jpg` | **Ảnh Học vấn** | Ảnh Lễ Trưởng Thành & Tri Ân (TH-THCS-THPT Lê Quý Đôn - Quyết Thắng) |

---

## Cách nhúng từng trang lên Google Sites

### Cách 1: Nhúng theo URL bằng GitHub Pages (Khuyên dùng)
Cách này giúp mã nhúng siêu nhẹ, tải nhanh và sau này bạn muốn sửa chữ/ảnh trên GitHub thì Google Sites tự cập nhật theo, đồng thời bạn vẫn chỉnh sửa thêm ảnh/chữ/nút của Google Sites ở trên hoặc dưới khung nhúng bình thường:

1. Vào GitHub repo `CV-PORTFOLIO` -> **Settings** -> **Pages**.
2. Ở mục **Build and deployment** -> chọn **Deploy from a branch** -> chọn nhánh `main` và thư mục `/ (root)` -> bấm **Save**.
3. Đợi 1–2 phút, GitHub Pages sẽ tạo đường dẫn dạng:
   - `https://datnguyen1706.github.io/CV-PORTFOLIO/trang-chu.html`
   - `https://datnguyen1706.github.io/CV-PORTFOLIO/gioi-thieu.html`
   - `https://datnguyen1706.github.io/CV-PORTFOLIO/ky-nang.html`
   - `https://datnguyen1706.github.io/CV-PORTFOLIO/du-an.html`
   - `https://datnguyen1706.github.io/CV-PORTFOLIO/kinh-nghiem.html`
   - `https://datnguyen1706.github.io/CV-PORTFOLIO/triet-ly-song.html`
   - `https://datnguyen1706.github.io/CV-PORTFOLIO/lien-he.html`
4. Vào **Google Sites** -> chọn trang tương ứng (ví dụ trang *Giới thiệu*) -> chọn **Chèn (Insert) -> Nhúng (Embed) -> Theo URL** -> dán link của trang đó vào và kéo giãn khung hiển thị cho vừa ý.

### Cách 2: Copy mã nguồn dán trực tiếp (Nhúng mã / Embed code)
1. Mở từng file `.html` (ví dụ `gioi-thieu.html`), nhấn `Ctrl+A` rồi `Ctrl+C` để copy toàn bộ mã nguồn của trang đó.
2. Vào **Google Sites** -> chọn trang tương ứng -> **Chèn -> Nhúng -> Nhúng mã (Embed code)** -> dán code vào và bấm **Tiếp theo -> Chèn**.
3. Ảnh đại diện đã được cấu hình tự động tải từ GitHub Raw khi chạy bên trong Google Sites Embed.
