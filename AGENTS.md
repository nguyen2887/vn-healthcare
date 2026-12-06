# vn-healthcare — luật cho agent

Nguồn luật (đọc trước khi sửa):

1. `CONTRIBUTING.md` — ranh giới contributor vs chủ repo, không push `main`.
2. `skills/vn-healthcare/references/maintenance.md` — cập nhật luật: nguồn chính thống, `check_ids`, nhãn `(suy luận)`.
3. `scripts/session-role.sh` — máy có `.owner` = chủ repo; không có = contributor.

Mọi thay đổi đi qua PR. **Không** push thẳng `main`.

## Khi máy có `.owner` (chủ repo)

Được tự review thật rồi merge, kể cả PR sửa luật (`references/domains/`, `supersession.md`, `timeline.md`, `SKILL.md`):

1. Đối chiếu diff với nguồn chính thống, chạy `python3 skills/vn-healthcare/scripts/check_ids.py`, suy luận gắn `(suy luận)`.
2. Comment PR: `🤖 [agent] tự review`.
3. Merge: `gh pr merge --squash --admin` (PR của chính mình không tự approve được).

Vẫn hỏi nguyen khi: đổi scope, publish thông tin nội bộ, hoặc thiếu nguồn chính thống.

## Khi không có `.owner` (contributor)

Đọc `CONTRIBUTING.md`. Nhánh `field/<tên>-<chủ đề>`, chỉ sửa vùng contributor, kết thúc bằng PR, không merge.
