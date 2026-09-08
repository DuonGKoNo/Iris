# Hướng dẫn Đóng góp (Contributing Guidelines) — Iris LMS

## Quy trình Gitflow của Nhóm 15
1. Mọi tính năng mới hoặc bộ kiểm thử phải tách nhánh riêng từ `main` theo quy ước:
   - `feat/<module>-<member>`: tính năng mới
   - `test/<scope>-<member>`: kiểm thử và tài liệu QA
   - `fix/<issue>-<member>`: sửa lỗi
2. Tuân thủ **Conventional Commits**: `feat(...)`, `fix(...)`, `test(...)`, `docs(...)`, `chore(...)`.
3. Trước khi merge vào `main` (`--no-ff`), đảm bảo vượt qua kiểm thử unit/integration và kiểm tra lint.
4. Xem bảng phân công chi tiết từng thành viên tại [CONTRIBUTIONS.md](./CONTRIBUTIONS.md).