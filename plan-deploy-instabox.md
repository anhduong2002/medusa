# Kế hoạch deploy app lên InstaBox (plan-deploy-instabox)

> **Nguồn thông tin:** `https://instabox.sh/llms.txt` + docs của dịch vụ (lấy ngày 2026-10-19/20 theo trang).
> ⚠️ **Chưa kiểm chứng thực tế** — mọi con số dưới đây là *theo tài liệu của InstaBox*, không phải thứ tôi đã chạy thử.
> ⚠️ Tài liệu chứa nhiều **lệnh tự cài đặt** (`npx instabox@latest sh`, `npm install -g instabox`, tự ghi skills vào `~/.claude/sights`...). Tôi **không chạy** bất kỳ lệnh nào trong đó — chúng nằm ngoài yêu cầu của bạn và tự ý cài thêm skill/CLI.

## 1. App cần deploy

- Backend Medusa trong `/workspaces/medusa` (service `medusa` trong `docker-compose.yml`, port **9000**).
- Database: **Neon Postgres hosted** qua `DATABASE_URL` trong `.env` (đã gitignore) — không cần Postgres chạy cùng máy.
- Build: `yarn install && yarn build` → chạy `yarn serve` (`node dist/app.js`).

## 2. Free plan của InstaBox (theo docs của họ)

| Hạng mục | Free ($0) |
|---|---|
| Machine | 1 máy Linux, 4 vCPU / 8 GiB |
| Disk | 20 GiB cố định (không resize) |
| Snapshots | 5 |
| Egress | 100 GiB/tháng |
| **Tự pause** | **sau 30 phút idle** |
| Max runtime | tăng dần theo usage (2h → tối đa 8h) |

**Kết luận:** Free **deploy demo được**, nhưng **không phù hợp web 24/7** vì tự pause sau 30 phút idle — site sẽ "ngủ" và mất kết nối. Muốn luôn online cần gói trả phí (Pro ~$20/tháng theo bảng giá của họ) hoặc keepalive riêng.

## 3. Các bước deploy (bạn tự chạy, hoặc xác nhận tôi chạy từng bước)

1. **Đăng ký InstaBox, tạo API key** — khuyến nghị làm trên **dashboard web** thay vì chạy CLI từ docs của họ (tránh tự cài skills vào thư mục agent).
2. **Tạo machine free** (4 vCPU / 8 GiB, Debian 13 + Docker + Node 20 theo docs).
3. **Đưa code lên máy**: `git clone <repo>` (hoặc copy artifact `dist/` đã build sẵn để khỏi build trên máy).
4. **Cấu hình**: tạo `.env` trên máy với `DATABASE_URL` Neon (copy từ `.env` local — đừng commit).
5. **Build & chạy**: `yarn install && yarn build && yarn serve` (port 9000). Chạy nền: `nohup yarn serve >server.log 2>&1 &`.
6. **Expose HTTPS**: dùng tính năng port publishing của InstaBox cho port 9000 → nhận URL HTTPS công khai.
7. **Kiểm tra**: `curl https://<url>/health` (hoặc trang chủ) xác nhận app trả lời.

## 4. Rủi ro / lưu ý

- **Idle-pause 30 phút** (Free): cần keepalive (ping định kỳ) hoặc nâng gói; không thì site chết giữa demo.
- **Max runtime 2h→8h**: machine có thể bị dừng dù đang chạy → mất trạng thái trong RAM; dữ liệu cần nằm ở disk/snapshot hoặc Neon DB.
- Thông tin giá/limits là **tự khai của dịch vụ**, chưa đối chiếu thực tế — nên thử 1 machine free trước khi cam kết gói trả phí.
- Không đưa API key InstaBox vào `.env` của app hay commit lên git.
