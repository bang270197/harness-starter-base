# Gangline — Hướng dẫn cấu trúc file và luồng làm việc

Tài liệu này gồm hai phần:

1. **Bản đồ file**: mỗi file/thư mục trong template dùng để làm gì, file nào sửa tay, file nào do máy sinh ra.
2. **Luồng làm việc**: các bước khi bắt đầu một project hoàn toàn mới bằng template này.

---

## Phần 1 — Bản đồ file

### 1.1 Tổng quan

```
harness-starter-base/
├── README.md              Giới thiệu dự án
├── LICENSE                Giấy phép MIT
├── gangline.png           Ảnh hero dùng trong README
├── .gitignore             Bỏ qua file hệ thống, secrets (.env), cấu hình local, node_modules, build
├── docs/                  Landing page GitHub Pages + tài liệu này
├── management/            HUB: nơi PM agent làm việc (mở coding agent ở đây)
└── projects/              Code thật của từng bề mặt (api / app / android / ios)
```

Quy tắc nhớ nhanh:
- **`management/`** là bộ não: luật chơi, board công việc, định nghĩa agent.
- **`projects/`** là tay chân: code sản phẩm, mỗi thư mục do đúng một sub-agent phụ trách.

### 1.2 Thư mục gốc

| File | Dùng để làm gì |
|---|---|
| `README.md` | Giới thiệu Gangline, cách dùng template và hướng nâng cấp lên Musher. |
| `LICENSE` | Giấy phép MIT. Đổi tên tác giả nếu bạn dùng template làm sản phẩm riêng. |
| `gangline.png` | Ảnh hero hiển thị trong README. |
| `.gitignore` | Bỏ qua `.DS_Store`, `.env*` (trừ `.env.example`), `settings.local.json`, `config.local.toml`, `node_modules/`, `dist/`, `build/`. |

### 1.3 `docs/` — landing page và tài liệu

| File | Dùng để làm gì |
|---|---|
| `docs/index.html` | Landing page tiếng Anh (GitHub Pages). |
| `docs/vi/index.html` | Landing page tiếng Việt. |
| `docs/gangline.png` | Ảnh dùng cho landing page. |
| `docs/.nojekyll` | Báo GitHub Pages không xử lý bằng Jekyll, phục vụ HTML nguyên bản. |
| `docs/GUIDE.vi.md` | Tài liệu này. |

Đây là phần quảng bá, **không ảnh hưởng đến cách vận hành**. Workspace của bạn có thể xoá `docs/` mà không sao.

### 1.4 `management/` — hub vận hành

#### a) File luật (file nguồn, sửa tay)

| File | Dùng để làm gì |
|---|---|
| `management/AGENTS.md` | **Hợp đồng vận hành**, trung lập với mọi harness: PM không bao giờ code, board là file, vai trò, cách sinh config, các luật cần nhớ. Codex và Antigravity đọc file này trực tiếp. |
| `management/CLAUDE.md` | Một dòng `@AGENTS.md` để Claude Code import nội dung trên (Claude Code không tự đọc `AGENTS.md`). Ghi chú riêng cho Claude đặt bên dưới dòng đó. |
| `management/pm-playbook.md` | **Sách luật chi tiết của PM**: luồng chuẩn, thang tự chủ (autonomy rubric), cách viết brief giao việc, chuẩn bằng chứng (evidence bar), harness delta, cách gom epic, khi nào nâng cấp lên board nhóm. |

#### b) `management/agents/` — định nghĩa role (nguồn, sửa tay)

| File | Dùng để làm gì |
|---|---|
| `agents/manifest.json` | **Sổ đăng ký** agent và skill. Mỗi agent có `name`, `description` (các harness dùng mô tả này để định tuyến việc) và cấu hình riêng như `codex.sandbox_mode`. Mục `skills` liệt kê skill nào được sinh ra. |
| `agents/api.md` | Prompt của agent backend: sở hữu `../projects/api`, đọc `documents/` trước, ngưỡng verify (build, test có số lượng, quan sát thực tế), không đụng bề mặt khác. |
| `agents/app.md` | Tương tự, cho web client (`../projects/app`). |
| `agents/android.md` | Tương tự, cho Android (`../projects/android`). |
| `agents/ios.md` | Tương tự, cho iOS (`../projects/ios`). |
| `agents/ops.md` | Agent duy nhất chạm vào "rìa công khai": deploy production, DNS, publish package, đổi repo sang public, migration phá huỷ. Mọi hành động không đảo ngược được phải có **lệnh "go" rõ ràng của Owner cho từng hành động**. Không viết code tính năng. |

Body của agent **không có YAML frontmatter**. Metadata nằm trong `manifest.json`, để một nguồn sinh ra được nhiều định dạng.

#### c) `management/skills/` — quy trình đóng gói (nguồn, sửa tay)

Skill là checklist để agent *thực thi*, không phải tài liệu để đọc. Mỗi skill bảo vệ một luật trong playbook mà người ta hay bỏ qua khi làm vội.

| Skill | Khi nào dùng | Luật nó bảo vệ |
|---|---|---|
| `ticket-new` | Mở ticket mới | Tìm trước khi mở; lấy ID từ thư mục chứ không từ STATUS; chạy 4 tín hiệu autonomy; ghi file từ template; cập nhật STATUS. |
| `ticket-close` | Đóng ticket | Bắt buộc có bằng chứng (test có số lượng, quan sát thực tế); điền Outcome; viết *harness delta*; chuyển lane. Không đủ bằng chứng thì từ chối đóng. |
| `board-doctor` | Khi STATUS có vẻ lệch | Phát hiện trùng ID, ticket mồ côi, lệch lane, mục Awaiting Owner bị bỏ quên; dựng lại `STATUS.md` từ thư mục. |
| `ingest` | Đã có sẵn đống tài liệu cũ | Phân loại, đề xuất mapping, **chờ Owner duyệt**, rồi mới ghi. Không import mù. |
| `skills/README.md` | — | Giải thích triết lý "một skill chỉ có chỗ nếu nó bảo vệ một luật hay bị làm sai". Đây là tài liệu, không được sinh ra. |

#### d) `management/backlog/`, `bugs/`, `decisions/` — board

| File | Dùng để làm gì |
|---|---|
| `backlog/NNNN-slug.md` | Một việc cần làm = một file. |
| `backlog/STATUS.md` | Bảng board với bốn lane: **Open** (làm được ngay), **Awaiting Owner** (đã xong/đã quyết, chờ Owner commit/deploy/review/quyết định), **Epics** (sáng kiến nhiều ticket), **Closed**. |
| `backlog/0001-example-settings-screen.md` | Ticket mẫu. **Xoá khi bắt đầu thật.** |
| `bugs/NNNN-slug.md` | Một bug = một file, cùng hình dạng với backlog. |
| `bugs/STATUS.md` | Board cho bug, cùng cấu trúc. |
| `decisions/NNNN-slug.md` | ADR: ghi lại *vì sao* chọn A thay vì B. |
| `decisions/README.md` | Template ADR, quy tắc đánh số, bảng chỉ mục. Khi đảo ngược quyết định thì đánh dấu `Superseded by NNNN`, không xoá. |
| `decisions/CANDIDATES.md` | Các quyết định **đang cân nhắc, chưa chốt**. Chốt xong thì nâng lên thành ADR. |
| `decisions/0000-baseline-operating-principles.md` | ADR gốc: PM không code, board là file, quyết định phải được ghi lại, `documents/` là luật, quy ước đặt tên. |
| `decisions/0001-multi-harness-agent-definitions.md` | ADR: vì sao một định nghĩa sinh ra ba harness. |

#### e) `management/templates/` — khuôn mẫu (sửa tay)

| File | Dùng để làm gì |
|---|---|
| `templates/ticket.md` | Hai khuôn ticket: **light** (việc nhỏ) và **PRD-style** (việc lớn, nhiều phase, có mục Contract). |
| `templates/adr.md` | Khuôn ADR. |
| `templates/agent.md` | Hướng dẫn thêm/đổi tên/xoá agent và khuôn viết body. |

#### f) `management/scripts/`

| File | Dùng để làm gì |
|---|---|
| `scripts/sync-agents.mjs` | **Bộ sinh config.** Đọc `agents/` + `skills/` rồi ghi ra `.claude/`, `.codex/`, `.agents/`. Chạy `node scripts/sync-agents.mjs`. Thêm `--check` để kiểm tra lệch (thoát mã 1 nếu cũ), phù hợp cho CI hoặc pre-commit. Từ chối ghi file Antigravity quá 12.000 ký tự và tự xoá file mồ côi khi đổi tên agent. |

#### g) File được sinh ra (không sửa tay, nhưng phải commit)

| Thư mục | Harness | Nội dung |
|---|---|---|
| `management/.claude/agents/*.md` | Claude Code | Subagent. |
| `management/.claude/skills/*/SKILL.md` | Claude Code | Skill. |
| `management/.claude/settings.json` | Claude Code | Cài đặt dự án (hiện gần như trống, chỉ có `$schema`). Đây là file duy nhất ở đây bạn có thể sửa tay. |
| `management/.codex/agents/*.toml` | Codex | Custom agent. |
| `management/.codex/skills/*/SKILL.md` | Codex | Skill. |
| `management/.agents/skills/*/SKILL.md` | Antigravity | Role *và* skill đều được xuất thành skill vì Antigravity không có primitive subagent dạng file. |

Mỗi file sinh ra có banner `GENERATED`. Sửa tay sẽ bị ghi đè ở lần sync sau.

### 1.5 `projects/` — code thật

Bốn thư mục là **stub mẫu**. Mỗi thư mục cùng một khuôn:

| File | Dùng để làm gì |
|---|---|
| `projects/<name>/README.md` | Tóm tắt: stack, agent phụ trách, trỏ tới `documents/`. |
| `projects/<name>/documents/architecture/01-overview.md` | Kiến trúc thực tế của bề mặt này (shape, data, auth, config). Agent đọc trước khi động vào data model. |
| `projects/<name>/documents/coding-conventions.md` | Quy ước code (đặt tên, xử lý lỗi, test, comment, contract). Agent coi đây là luật. |
| `projects/<name>/documents/response-format.md` | Khuôn báo cáo agent phải trả về: `Ticket / Status / Changed / Verified / Evidence / Notes / Harness delta`. Đây là *dữ liệu cho PM*, không phải văn xuôi cho người. |

| Thư mục | Stack mẫu | Agent |
|---|---|---|
| `projects/api` | Node · Express · Postgres | `api` |
| `projects/app` | React · Vite · Tailwind | `app` |
| `projects/android` | Kotlin · Compose · MVVM | `android` |
| `projects/ios` | Swift · SwiftUI · async/await | `ios` |

Các thư mục này chỉ chứa tài liệu mẫu. Bạn thay bằng code thật (có thể mỗi cái là một repo riêng) hoặc xoá bề mặt không dùng.

### 1.6 Ai sửa file nào?

| Loại | Ví dụ | Ai sửa |
|---|---|---|
| Nguồn luật | `AGENTS.md`, `pm-playbook.md`, `agents/*`, `skills/*`, `templates/*` | Owner (có chủ đích, đây là thay đổi chính sách) |
| Board | `backlog/`, `bugs/`, `decisions/` | PM agent (Owner duyệt các quyết định) |
| Code | `projects/*/` | Chỉ sub-agent của bề mặt đó |
| Sinh ra | `.claude/`, `.codex/`, `.agents/` | Chỉ `sync-agents.mjs` |

---

## Phần 2 — Luồng làm việc với một project mới tinh

Giả sử bạn muốn làm sản phẩm "Todo" gồm backend và web, chưa có mobile.

### Bước 0 — Tạo workspace

```bash
# Dùng "Use this template" trên GitHub, hoặc clone rồi xoá .git cũ
git clone <repo-template> my-todo-workspace
cd my-todo-workspace
rm -rf .git && git init          # nếu clone thẳng, để có lịch sử sạch
```

Nhớ đổi `LICENSE` và tên tác giả nếu cần. Nếu không dùng landing page thì xoá `docs/`.

### Bước 1 — Dọn template cho khớp sản phẩm

1. **Xoá bề mặt không dùng.** Không làm mobile thì xoá `projects/android`, `projects/ios`, `agents/android.md`, `agents/ios.md` và hai mục tương ứng trong `agents/manifest.json`.
2. **Xoá ticket mẫu** `management/backlog/0001-example-settings-screen.md` và dòng của nó trong `backlog/STATUS.md`.
3. **Xoá ví dụ trong** `decisions/CANDIDATES.md`.
4. **Đổi tên Owner** trong các ADR (`<the Owner>`) thành tên bạn.

### Bước 2 — Thay stub bằng thực tế

Với mỗi bề mặt còn lại (ví dụ `api`, `app`):

1. Đặt code thật vào `projects/<name>/`, hoặc để trống nếu mới bắt đầu.
2. Viết lại `documents/architecture/01-overview.md` và `documents/coding-conventions.md` cho đúng stack bạn chọn. Đây là **luật** mà sub-agent sẽ tuân theo, nên càng cụ thể càng tốt.
3. Giữ hoặc chỉnh `documents/response-format.md`.
4. Sửa `agents/<name>.md`: đổi dòng *Stack (example — swap for your real one)* và các lệnh verify (`tsc`, `npm run build`, ...) cho khớp.
5. Cập nhật `description` của agent trong `manifest.json` nếu stack đổi.

Nếu đã có tài liệu cũ, dùng skill **`ingest`** để đưa vào board. Skill sẽ đề xuất mapping và chờ bạn duyệt.

### Bước 3 — Sinh config cho các harness

```bash
node management/scripts/sync-agents.mjs          # sinh .claude/ .codex/ .agents/
node management/scripts/sync-agents.mjs --check  # phải thoát mã 0
git add -A && git commit -m "Initial workspace setup"
```

Từ giờ, **mỗi lần sửa `agents/` hoặc `skills/` đều phải chạy lại sync và commit cả nguồn lẫn kết quả sinh ra.** Có thể gắn `--check` vào pre-commit hoặc CI.

### Bước 4 — Mở agent đúng chỗ

```bash
cd management
claude        # hoặc codex, hoặc Antigravity
```

**Luôn mở agent ở `management/`.** Đó là nơi PM agent đọc `AGENTS.md`/`CLAUDE.md` và thấy sub-agent. Đừng mở ở thư mục gốc hoặc trong `projects/*`.

Nếu chạy hai harness cùng lúc, mỗi cái nên làm một project riêng hoặc một `git worktree` riêng để không xung đột.

### Bước 5 — Chu trình làm việc hằng ngày

Đây là vòng lặp cốt lõi, lấy từ `pm-playbook.md`:

```
1. Bạn nói ý định          "Tôi muốn người dùng tạo được todo và xem danh sách."
        ↓
2. PM thảo luận, tìm hiểu   Hỏi lại, đề xuất, chốt hướng.
        ↓
3. Search board             PM đọc STATUS.md: đã có ticket liên quan chưa? Có thì mở rộng, không mở ticket anh em.
        ↓
4. Chạy autonomy rubric     4 tín hiệu: blast radius, change type, product decision, contract.
        │
        ├── cả 4 đều "Auto" → PM tự ghi ticket và giao việc, báo "đã bắt đầu"
        └── có "Ask"        → PM trình kế hoạch, chờ bạn duyệt
        ↓
5. Ghi ticket               management/backlog/NNNN-slug.md + thêm dòng vào STATUS.md (skill ticket-new)
        ↓
6. Giao cho sub-agent       Brief = đường dẫn ticket + nội dung + ràng buộc + phạm vi thư mục + ngưỡng verify
        ↓
7. Sub-agent thực thi       Báo cáo theo response-format.md (dữ liệu, không phải văn xuôi)
        ↓
8. PM kiểm tra              Tự chạy thử những thứ rẻ để kiểm, không tin lời báo cáo một cách mù quáng
        ↓
9. Đóng ticket              skill ticket-close: điền Outcome, viết harness delta, chuyển lane
        ↓
10. Báo lại ngắn gọn        Bạn đọc file ticket để xem chi tiết
```

**Thang tự chủ, tóm tắt:** PM chỉ tự làm khi cả bốn đều thuộc cột Auto.

| Tín hiệu | Auto | Hỏi bạn |
|---|---|---|
| Blast radius | 1 bề mặt | Nhiều bề mặt |
| Loại thay đổi | Sửa lỗi, typo, revert | Thêm mới (tính năng, endpoint, màn hình) |
| Quyết định sản phẩm | Không có | Có bất kỳ lựa chọn "A hay B?" |
| Contract | Chỉ nội bộ | Thứ consumer phụ thuộc: response shape, quyền, CLI flag, DB schema, URL công khai |

Mọi thứ chạm vào deploy công khai, DNS hay registry **không bao giờ** tự động: phải qua `ops` với lệnh "go" của bạn.

### Bước 6 — Ví dụ: tính năng đầu tiên

Bạn nói: *"Thêm tính năng tạo todo: API `POST /todos` và form trên web."*

1. **PM nhận ra** việc này vượt qua 2 bề mặt (`api` + `app`), là tính năng mới, và có contract (response shape). Cả ba đều thuộc cột Ask, nên PM **không tự làm**.
2. **PM trình kế hoạch**: ticket PRD-style, Phase 1 `api`, Phase 2 `app`, và **ghim sẵn Contract** (shape của `POST /todos`) *trước* khi làm song song. Bạn duyệt.
3. **PM ghi** `backlog/0001-create-todo.md` (ID lấy từ thư mục, bắt đầu từ `0001`), thêm dòng vào `STATUS.md` lane Open.
4. **Giao `api`** trước: build xanh, test có số lượng, một request thật vào server. Sub-agent trả về báo cáo dạng dữ liệu.
5. **PM tự kiểm** bằng cách chạy lại request. Khớp thì ghi Outcome Phase 1.
6. **Giao `app`** với contract đã được api xác nhận. Làm tương tự.
7. **Đóng ticket** bằng `ticket-close`: đủ bằng chứng, viết *harness delta* (ví dụ "spec thiếu trường `createdAt`, đã bổ sung vào conventions"), rồi chuyển sang **Awaiting Owner** nếu cần bạn commit/deploy, hoặc **Closed** nếu không cần gì thêm.
8. **Bạn commit** code trong `projects/` và các file board.

### Bước 7 — Ra mắt (deploy)

Khi sẵn sàng, bạn bảo PM: *"Deploy bản này lên production."* PM tạo ticket giao `ops`. `ops` chuẩn bị kế hoạch và **dừng chờ bạn nói "go" cho từng hành động** (deploy, đổi DNS, publish...). Không có lệnh rõ ràng thì không có hành động.

### Bước 8 — Ghi nhớ quyết định

Gặp lựa chọn lớn (chọn Postgres hay SQLite, chọn Clerk hay tự làm auth), đừng để chúng chỉ nằm trong chat:

- Chưa chốt: ghi một dòng vào `decisions/CANDIDATES.md`.
- Đã chốt: tạo `decisions/NNNN-slug.md` từ template ADR, thêm vào bảng chỉ mục trong `decisions/README.md`. Đảo ngược sau này thì đánh dấu bản cũ `Superseded by NNNN`.

### Bước 9 — Bảo trì định kỳ

| Việc | Khi nào |
|---|---|
| Chạy `board-doctor` | `STATUS.md` có vẻ lệch với thư mục ticket; trước khi mở nhiều ticket liên tiếp. |
| Dọn lane **Awaiting Owner** | Mục nào chờ bạn quá lâu. Chỉ bạn mới dọn được lane này. |
| `sync-agents.mjs --check` | Sau mỗi lần sửa agent/skill, và trong CI. |
| Cập nhật `documents/` | Khi kiến trúc hoặc quy ước đổi. Sửa luôn dấu thời gian `Last updated`. |
| Áp dụng *harness delta* | Mỗi ticket đóng xong, bài học phải được đưa vào playbook, ADR hoặc ticket kế tiếp. |

### Bước 10 — Khi nào nâng cấp

File board phù hợp cho **một người, một máy**. Hãy cân nhắc chuyển sang **Musher** (board lưu trong database, web app cho người, CLI cho agent) khi:

- Có người thứ hai tham gia, nhất là người không rành git.
- Nhiều agent chạy song song và cùng sửa `STATUS.md`.
- Cần phân quyền hoặc audit trail ghi rõ ai làm gì.

Khi đó hãy ghi một ADR. Playbook, rubric, template và sub-agent vẫn giữ nguyên, chỉ nơi board nằm thay đổi.

---

## Phụ lục — Bảng tra nhanh

**Các điều không được làm**

- Không sửa tay `.claude/`, `.codex/`, `.agents/`.
- PM không viết code triển khai. Mọi thay đổi code đi qua sub-agent.
- Không lấy ID ticket từ `STATUS.md`. Lấy từ thư mục: `ls backlog/ | grep -E '^[0-9]{4}' | sort | tail -1`.
- Không mở ticket anh em khi đã có ticket liên quan. Mở rộng hoặc thêm phase.
- Không nhét thêm việc vào ticket đang chạy. Việc phát sinh đi vào ticket mới.
- Không lưu kiến thức lâu dài vào `~/.claude`, `~/.codex`, `~/.gemini`. Chỉ board mới được version và chia sẻ giữa các harness.
- Không sửa nội dung ticket đã **Done**. Việc liên quan đi vào ticket mới.

**Lệnh hay dùng**

```bash
node management/scripts/sync-agents.mjs            # sinh lại config cho 3 harness
node management/scripts/sync-agents.mjs --check    # kiểm tra lệch (CI)
ls backlog/ | grep -E '^[0-9]{4}' | sort | tail -1 # ID ticket gần nhất (chạy trong management/)
grep -ril <từ-khoá> backlog/ bugs/                 # tìm ticket liên quan trước khi mở mới
```
