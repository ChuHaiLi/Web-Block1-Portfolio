# Kiểm thử responsive, lỗi đã sửa và ghi nhận dùng agent

Ảnh chụp bằng Chromium (Playwright) khi chạy site qua Caddy local (`caddy run` → `http://localhost:8080/`), ngày 14/12/2026, trên branch `improve/review-warnings`. Trước khi chụp, trang được cuộn hết từ trên xuống để ảnh lazy và hiệu ứng `reveal` đều đã hiện.

## 1. Ảnh viewport hẹp và rộng

| Viewport | Ảnh | Điểm cần thấy |
|---|---|---|
| 375 × 812 (điện thoại) | [narrow-375-top.png](narrow-375-top.png) | Nav thu thành nút menu 44×44px; tiêu đề hero co theo `clamp()` |
| 375 × 812, menu đang mở | [narrow-375-menu-open.png](narrow-375-menu-open.png) | Menu xổ dọc, mỗi link một dòng, nút đổi thành dấu × |
| 375, toàn trang | [narrow-375-full.png](narrow-375-full.png) | Mọi lưới (about, members, projects, technology, contact) về 1 cột |
| 1440 × 900 (desktop) | [wide-1440-top.png](wide-1440-top.png) | Nav ngang đủ 6 mục, hero 2 cột |
| 1440, toàn trang | [wide-1440-full.png](wide-1440-full.png) | Members 3 cột, technology 2 cột |

Đã đo thêm ở 320, 375, 768, 1024 và 1440px: trang **không bị tràn ngang** (`scrollWidth` = chiều rộng viewport), không phần tử nào lòi ra ngoài màn hình, và không có vùng nào phải kéo trái/phải mới xem được.

## 2. Một lỗi đã phát hiện và sửa

**Lỗi:** cấu hình Caddy ban đầu dùng `root * .` và `file_server` không ẩn gì, nên cả thư mục dự án được phục vụ ra ngoài, kể cả thư mục `.git`. Ai biết địa chỉ đều tải được `http://localhost:8080/.git/config`, `/.git/HEAD`, `/.git/index` và `/Caddyfile` (HTTP 200), tức là có thể dựng lại lịch sử commit của repo.

**Cách phát hiện:** khi review Block 2, gửi request tới `/.git/config` và `/Caddyfile` rồi xem status code trong DevTools → Network.

**Cách sửa:** thêm `hide .git Caddyfile *.md .gitkeep evidence` vào `file_server`. Bây giờ các đường dẫn đó trả `404` kèm trang `404.html`. Cùng đợt đó còn thêm access log, trang 404 riêng và security header (CSP, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`).

**Kiểm tra lại:** `GET /.git/config` → `404`; `GET /` và mọi CSS/JS/ảnh → `200`; console trình duyệt không có lỗi.

Một lỗi nhỏ hơn cũng được sửa trong đợt review: khi menu mobile đóng, các link vẫn nhận focus bằng phím Tab dù không nhìn thấy. Sửa bằng `visibility: hidden` khi đóng menu, và cho phím Escape đóng menu.

## 3. Ghi nhận cách dùng agent

| Việc | Agent | Người kiểm tra |
|---|---|---|
| Đọc đề Block 1–2, viết bộ test tự động (Playwright + Caddy), chạy test và liệt kê lỗi | Claude Code | Nhóm đọc lại kết quả test và các đề xuất |
| Sửa các lỗi FAIL (Caddyfile, focus trong modal và menu, nội dung khi tắt JS, README run/stop) | Claude Code | Nhóm review diff trước khi merge |
| Sửa các mục WARN (favicon, security header, cỡ chữ ≥ 12px, escape dữ liệu khi render, hiện phần Technology) và chụp ảnh ở trên | Claude Code | Nhóm review diff trước khi merge |

Nguyên tắc nhóm áp dụng khi dùng agent:
- Agent chỉ làm trên branch riêng.
- Mọi thay đổi phải qua pull request và có người trong nhóm đọc lại.
- Không đưa mật khẩu hay file `.env` cho agent.

<!-- Nhóm bổ sung: agent đã dùng khi làm Block 1 ban đầu (nếu có), prompt chính và phần nào phải sửa lại bằng tay. -->
