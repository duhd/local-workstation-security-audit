<!-- ARD-DESIGN-SYSTEM:START -->
## Design system ARD (cá nhân, arealisticdreamer.com)
- Áp dụng CHỈ cho UI/PDF của ARD. Tài liệu và UI mang thương hiệu VNPAY không dùng mục này: giữ skill `vnpay-md-report-pdf` và nhận diện VNPAY.
- UI web ARD: cài `@ard/design-system` (repo private `duhd/ard-design-system`, ghim tag), đọc `node_modules/@ard/design-system/DESIGN.md`. Màu và cỡ chữ qua token, không viết hex thô.
- PDF ARD từ Markdown: skill `ard-md-report-pdf` (repo private `duhd/ard-md-report-pdf`), cần font Be Vietnam Pro.
- Sửa token: chỉ trong `src/tokens.css` của repo design system, rồi build, đánh tag.
<!-- ARD-DESIGN-SYSTEM:END -->

## Running inside Orca

Check, don't assume: `orca status` and `orca repo list` answer only inside an Orca
session; the workspace path tells you which repo you are in.

Learn the surface from Orca itself — never copy command lists into this file:
- `orca agent-context --json` — full CLI schema.
- `orca skills get orca-cli` and `orca skills get orchestration` — version-matched
  guides for worktrees, terminals, and agent-to-agent messages.

Before work that could collide, look for sibling sessions: `orca worktree ps` and
`orca bot work list`. Reuse or ask them instead of opening a second workspace for
the same job.

Message another session instead of editing its workspace:
`orca orchestration send --subject "<what you need>" --to dispatch:<id> --type question`
(valid types: question, handoff, status, worker_done, merge_ready, escalation,
decision_gate, dispatch); `orca orchestration reply --id <msg> --body "<answer>"`;
raw terminal: `orca terminal send|read|wait --terminal <id>`.
Cross-project coordination links by reference (PR, issue, board), never by copying
context. Bots additionally use `orca bot item`; that is their own rule file, not
this one.
