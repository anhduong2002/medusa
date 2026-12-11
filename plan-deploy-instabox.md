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

Plan triển khai thử Medusa + Neon trên Instabox

Mình đề xuất làm theo hướng MVP – deploy nhanh nhất có thể, ít infrastructure nhất, chưa cần production architecture.

Mục tiêu:

- Chạy được Medusa Backend trên Instabox.
- Dùng Neon PostgreSQL làm database.
- Có API để test các chức năng cơ bản của Medusa.
- Có thể deploy lại khi cập nhật code.
- Giữ mọi thứ đơn giản, chưa cần Redis, worker riêng hay microservices nếu chưa thực sự cần.

1. Kiến trúc đề xuất

Instabox

Deploy Medusa Backend

Node.js application

Neon PostgreSQL

Managed database · Database persistence

Các thành phần:

Thành phần | Giải pháp
Backend | Medusa v2
Hosting | Instabox
Database | Neon PostgreSQL
Runtime | Node.js
Source code | GitHub
Deploy | Git-based hoặc deploy thủ công
Redis | Chưa dùng nếu cấu hình MVP không yêu cầu

2. Plan triển khai – 5 bước

1. Tạo Medusa project ở local
   - Tạo project Medusa v2.
   - Chạy thử local.
   - Kiểm tra Medusa Admin và Store API.
   - Push source code lên GitHub.
   bash
npx create-medusa-app@latest my-medusa
cd my-medusa
npm run dev
2. Setup Neon Database
   - Tạo project trên Neon.
   - Tạo database medusa.
   - Lấy PostgreSQL connection string.
   - Bật SSL.
   - Cấu hình DATABASE_URL cho Medusa.
   Nên dùng pooled connection string cho application và giữ direct connection string nếu cần chạy migration.
3. Chuẩn bị cấu hình Medusa
   Cấu hình các environment variables:
   env
NODE_ENV=production
DATABASE_URL=postgresql://...
JWT_SECRET=your-secret
COOKIE_SECRET=your-secret
PORT=9000

STORE_CORS=*
ADMIN_CORS=*
AUTH_CORS=*
   Lưu ý: * chỉ là placeholder để minh họa, cần thay bằng domain thực tế và không nên mở CORS wildcard khi chạy public.
   Redis: cần chuẩn bị thêm một Redis instance nếu sử dụng cấu hình deployment chuẩn của Medusa. Có thể dùng Upstash hoặc Redis Cloud.
4. Deploy lên Instabox
   - Connect GitHub repository.
   - Chọn Node.js runtime (hoặc Docker nếu Instabox yêu cầu).
   - Cấu hình environment variables.
   - Build command:
   bash
npm run build
   - Pre-deploy command:
   bash
npx medusa db:migrate
   - Start command:
   bash
npx medusa start
   - Expose port 9000 hoặc sử dụng port do Instabox cấp.
5. Smoke test sau deploy
   - Kiểm tra backend health endpoint: /health.
   - Truy cập /app để mở Medusa Admin.
   - Login Admin.
   - Tạo product thử nghiệm.
   - Kiểm tra dữ liệu được lưu trên Neon.
   - Test Store API.

3. Scope của lần thử nghiệm

Mình đề xuất giới hạn scope như sau:

Hạng mục | Phạm vi
Medusa Backend | 1 instance
Medusa Admin | Chạy chung backend
Database | 1 Neon database
Redis | 1 managed Redis
Worker | Shared mode
Storefront | Chưa triển khai
Custom module | Chưa cần
CI/CD | GitHub push → deploy
Domain | Dùng domain mặc định Instabox

Không làm ở giai đoạn này:

- Kubernetes.
- Microservices.
- Tách server và worker thành nhiều instance.
- Setup monitoring phức tạp.
- Setup staging/production riêng.

Lưu ý: Shared worker mode là phương án thử nghiệm, chưa phải kiến trúc production tối ưu. Medusa có hướng dẫn riêng về server và worker khi mở rộng.

Medusa Documentation

+1

4. Timeline dự kiến

Day 1

Setup Medusa local + GitHub

2–3 giờ

Day 2

Setup Neon + Redis + config

1–2 giờ

Day 3

Deploy Medusa lên Instabox

2–3 giờ

Day 4

Smoke test + fix issues

2–3 giờ

Tổng thời gian

2–4 ngày

5. Definition of Done

Kết thúc thử nghiệm khi đạt đủ 5 tiêu chí:

- [ ]Medusa chạy thành công trên Instabox.
- [ ]Backend kết nối thành công Neon.
- [ ]Medusa Admin truy cập được.
- [ ]Tạo và đọc được Product qua API.
- [ ]Restart/redeploy không mất dữ liệu database.

6. Tài liệu tham khảo

- Medusa – General Deployment Guide (https://docs.medusajs.com/learn/deployment/general?utm_source=chatgpt.com)
- Medusa – Deployment Overview (https://docs.medusajs.com/learn/deployment?utm_source=chatgpt.com)

Một điểm mình muốn xác nhận trước khi đi sâu vào technical implementation:

Bạn đang nói đến Instabox nào? Cho mình URL hoặc documentation của Instabox.

Mình có thể tiếp tục viết thành một deployment checklist cụ thể cho Instabox, bao gồm cấu hình runtime, build/start command, environment variables và cách kết nối Neon, để team dev chỉ cần làm theo từng bước.
