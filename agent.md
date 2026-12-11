# Quy ước làm việc với agent (medusa workspace)

## Trả lời

- **Mọi nội dung trả lời đều ghi vào `answer.md`** ở gốc repo (`/workspaces/medusa/answer.md`), nối tiếp (append) vào cuối file, không ghi đè nội dung cũ.
- **Trong terminal chỉ trả "ok"** sau khi đã ghi xong câu trả lời.
- Yêu cầu của người dùng nằm trong `promt.md` — khi được chỉ tới file này, đọc nó, xử lý, rồi trả lời theo quy ước trên.

## Những file KHÔNG được sửa

- `AGENTS.md`, `CLAUDE.md` — hướng dẫn dự án Medusa gốc, không phải quy ước cá nhân.
- `.env` — chứa credentials (Neon DATABASE_URL), đã gitignore, không commit, không in nội dung ra terminal.
