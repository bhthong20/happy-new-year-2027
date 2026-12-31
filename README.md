# Thiệp Chúc Mừng Năm Mới 2027 🎉

Web chúc mừng năm mới kiểu troll vui nhộn (100% file tĩnh — chạy miễn phí trên **GitHub Pages**), tối ưu mở từ **Zalo / Messenger trên điện thoại**.

## Tính năng chính
- **4 chế độ riêng biệt:**
  - `ban` — **Bạn bè** (tao / mày)
  - `em` — **Em** (anh / em)
  - `ny` — **Người yêu** (anh / em)
  - `mm` — **Mập mờ** (anh / em)
- **4 màn trải nghiệm (~30 giây):**
  1. Thiệp đỏ nhung ngụy trang + Chạm giữ quét vân tay (kẹt `99.9%` báo lỗi troll)
  2. Hợp đồng 2027 với nút **"Không"** chạy trốn (tối ưu cảm ứng mobile)
  3. Tuỳ chọn 1 trong 2 minigame: **Xé Túi Mù 2027** hoặc **Vòng Quay Lì Xì Bịp**
  4. Pháo hoa Canvas (chạm trời để bắn thêm) + **Hóa đơn tổng kết 2026** in từng dòng + **QR Troll** (quét thật được!) hoặc **QR Lì xì thật**
- **Trang tạo link ẩn (`?tao=1`):** Tự chọn đối tượng, minigame, tên người nhận/gửi, lời chúc riêng, chế độ QR và tuỳ chọn ẩn lời chúc trong link (`?d=...`).
- **Âm thanh nhẹ bằng Web Audio API** (không cần file mp3, có nút bật/tắt 🔊).

## Cách đưa lên GitHub Pages (2 phút)
1. Tạo repository mới trên GitHub (ví dụ: `happy-new-year-2027`), chế độ **Public**.
2. Upload 3 file: `index.html`, `og-preview.png`, `README.md` (và thêm `qr.png` nếu muốn dùng **QR lì xì thật**).
3. Vào **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **`main` / `(root)`** → bấm **Save**.
4. Chờ 1–2 phút sẽ có link:
   `https://<ten-github>.github.io/happy-new-year-2027/`

> **Mẹo để Zalo/Messenger hiện ảnh bìa đẹp 100%:** Sau khi có link GitHub Pages chính thức, mở `index.html` và thay `./og-preview.png` ở 2 dòng `og:image` / `twitter:image` thành link tuyệt đối `https://<ten-github>.github.io/happy-new-year-2027/og-preview.png`.

## Cách tạo link gửi từng người
Mở: `https://<ten-github>.github.io/happy-new-year-2027/?tao=1`

Hoặc dùng link ngắn trực tiếp:
- Bạn bè (Túi mù): `?mode=ban&game=tuimu&to=Minh`
- Em (Vòng quay): `?mode=em&game=vongquay&to=Bi`
- Người yêu (Túi mù): `?mode=ny&game=tuimu&to=Linh`
- Mập mờ (Vòng quay): `?mode=mm&game=vongquay&to=Trang`
- Dùng QR lì xì thật (file `qr.png` cùng thư mục): thêm `&qr=real`
- Tắt nút QR: thêm `&qr=off`

Chúc bạn và mọi người năm mới 2027 thật vui! 🎆
