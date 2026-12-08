# Zumi Lorekeeper — Novel Translation & Lorebook Management Skill

[English](#english) | [Tiếng Việt](#tiếng-việt)

---

## English

An Agent Skill for translating serialized novels into **any target language** naturally while **autonomously building, maintaining, and enforcing a series Lorebook** (Glossary, Character Profiles & 2-Way Pronoun Matrix, Worldbuilding, Style Guide, and Rolling Recap) across hundreds of chapters.

For translation, the agent uses the skill instructions and the chapter’s relevant lore. Templates are opened when creating files.

### Key Features

- **Autonomous Lorebook System**:
  - `style-guide.md`: Records the target language and series-specific translation choices.
  - `glossary.md`: Standardizes proper nouns (setting-aware: Western → English/Western names, Eastern → culturally fitting renderings), skills, items, and preserves original currency units (both real-world and fictional).
  - `characters/<slug>.md`: One file per character tracks their voice, relationships, and a 2-way pronoun/register matrix (`A → B` and `B → A`) with chapter milestones for relationship shifts.
  - `worldbuilding.md`: Records geography, factions, power tiers, economy, and confirmed timeline.
  - `recap.md`: Rolling ≤15-line checkpoint auto-updated after every chapter for seamless session handoff.
- **Autonomous Context & Overflow Protection**:
  - **Selective loading**: Loads the current style guide and recap at session start. Each chapter scan identifies missing lore to look up together. Verified entries are reused while current.
  - **Lore updates & checkpointing**. Saves new lore from the raw chapter before drafting its translation, then advances `recap.md` after saving the translated chapter. Archives exited minor characters in `lore/archive/` and supports fresh subagents for multi-chapter batches.
- **Clean Literary Translation**: Faithful to authorial style and meaning without adding or dropping details, adapts humor naturally when scenes call for it, removes meaningless filler repetitions, avoids AI em-dash/en-dash (`—`/`–`) clause chaining, and returns clean translation output by default.
- **Extra Modes**:
  - **Lorebook Extraction Mode**: Extract or update Lorebook files from raw chapters without translating yet.
  - **Edit / Proofread Mode**: Polish rough, MT, or QuickTranslator (QT) drafts against the Lorebook.
  - **Consistency Audit Mode**: Audit translated chapters for name drift, term drift, currency errors, and pronoun breaks.

### Skill Structure

```text
zumi-lorekeeper/
├── SKILL.md                              # Core instructions & workflow for the Agent
├── README.md                             # Bilingual documentation (EN / VI)
├── references/
│   ├── glossary-guide.md                 # Creating & normalizing Glossary entries
│   ├── character-profile-guide.md        # Building character voice cards & 2-way pronoun matrices
│   ├── worldbuilding-guide.md            # Structuring geography, factions, power tiers & timeline
│   ├── lorebook-operations.md            # Autonomous loading, auto-sync, subagents & overflow handling
│   └── qa-checklist.md                   # Final literary & consistency QA checklist
└── assets/
    ├── style-guide-template.md           # Series style guide template
    ├── glossary-template.md              # Glossary & currency template
    ├── character-profile-template.md     # Character profile & pronoun matrix template
    ├── worldbuilding-template.md         # Worldbuilding template
    └── recap-template.md                 # Rolling ≤15-line checkpoint template
```

### Installation

This skill follows the open **Agent Skills** (`SKILL.md`) standard and works across Antigravity, Claude Code, OpenAI Codex, Cursor, Gemini CLI, Windsurf, OpenCode, as well as web chat tools (Claude.ai, ChatGPT, Gemini).

#### Option 1: Universal CLI (Recommended)
```bash
npx skills add tmajh25/zumi-lorekeeper
```

#### Option 2: Manual Install by Agent

| Agent | Global Path | Workspace / Project Path |
| :--- | :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/zumi-lorekeeper` | `.agents/skills/zumi-lorekeeper` |
| **Claude Code** | `~/.claude/skills/zumi-lorekeeper` | `.claude/skills/zumi-lorekeeper` |
| **OpenAI Codex** | `~/.codex/skills/zumi-lorekeeper` | `.agents/skills/zumi-lorekeeper` |
| **Cursor / Windsurf / Gemini CLI / OpenCode** | `~/.agents/skills/zumi-lorekeeper` | `.agents/skills/zumi-lorekeeper` |

Example (git clone):
```bash
# Replace <target-skills-dir> with the path from the table above
git clone https://github.com/tmajh25/zumi-lorekeeper.git <target-skills-dir>
```

#### Option 3: Web Chat (Claude.ai Projects / ChatGPT Custom GPTs / Gemini Gems)
1. Upload `SKILL.md` and `references/*.md` into your **Project Knowledge / Custom GPT Files / Gem Instructions**.
2. Upload your series' `lore/` files (`style-guide.md`, `glossary.md`, `characters/*.md`, `worldbuilding.md`, `recap.md`) into the same project so the model references them across chats.

### How It Works Automatically

Just place your raw chapters in `raw/` — the Agent initializes and maintains the workspace automatically:

```text
my-novel/
├── lore/
│   ├── style-guide.md
│   ├── recap.md
│   ├── glossary.md
│   ├── characters/
│   │   ├── _minor.md       # One-off / minor NPCs
│   │   └── <slug>.md       # Recurring characters only
│   ├── worldbuilding.md
│   └── archive/
├── raw/            # Or existing chapters/ folder
└── translated/     # ch001.md, ch002.md...
```

### Example Prompts

- *"Initialize `lore/` for this novel (target language: English), scan `raw/ch001.txt` to populate initial entries, then translate it to `translated/ch001.md`."*
- *"Continue translating `raw/ch002.txt` using `lore/` and sync any new terms or pronoun shifts."*
- *"Audit `translated/ch001.md` through `translated/ch010.md` for consistency against `lore/`."*

---

## Tiếng Việt

Agent Skill chuyên dụng để dịch tiểu thuyết dài kỳ sang **bất kỳ ngôn ngữ đích nào** (tiếng Việt, tiếng Anh, tiếng Nhật, tiếng Trung, tiếng Hàn...) một cách tự nhiên, đồng thời **tự động xây dựng, quản lý và vận hành hệ thống Lorebook** (Glossary, Hồ sơ nhân vật & Ma trận xưng hô 2 chiều, Thiết lập thế giới, Style Guide và Recap) xuyên suốt hàng trăm chương.

Khi dịch, agent dùng hướng dẫn của skill và phần lore liên quan đến chương. Template được mở khi tạo file.

### Tính năng chính

- **Hệ thống Lorebook tự động**:
  - `style-guide.md`: Ghi ngôn ngữ đích và các lựa chọn dịch riêng của bộ truyện.
  - `glossary.md`: Chuẩn hóa tên riêng theo bối cảnh (phương Tây → tiếng Anh/gốc Tây, phương Đông → Hán-Việt hoặc chuẩn ngôn ngữ đích), kỹ năng, vật phẩm và giữ nguyên đơn vị tiền tệ gốc (cả tiền thật lẫn tiền hư cấu).
  - `characters/<slug>.md`: Mỗi nhân vật có một file riêng lưu giọng nói, các mối quan hệ và bảng xưng hô 2 chiều (`A → B` và `B → A`) kèm mốc chương thay đổi quan hệ.
  - `worldbuilding.md`: Ghi chép địa lý, thế lực, thứ bậc cảnh giới/sức mạnh, kinh tế và dòng thời gian đã xác nhận.
  - `recap.md`: File checkpoint ≤15 dòng tự động cập nhật sau mỗi chương để tiếp tục ở phiên mới không mất mạch.
- **Tự động quản lý ngữ cảnh & chống đầy context**:
  - **Tự nạp chọn lọc**: Đầu phiên, đọc style guide và recap hiện hành. Đầu mỗi chương, quét bản gốc rồi tra gộp những mục còn thiếu. Trong lúc dịch và soát, dùng lại mục đã tra nếu vẫn còn đúng với cảnh.
  - **Tự cập nhật lore và lưu tiến độ**. Ghi lore mới từ chương gốc trước khi soạn bản dịch, rồi cập nhật `recap.md` sau khi lưu bản dịch. Chuyển nhân vật arc cũ sang `lore/archive/` và hỗ trợ giao từng chương cho subagent khi dịch hàng loạt.
- **Dịch văn học tự nhiên & sạch**: Giữ nguyên ý và phong cách tác giả, không thêm bớt thông tin, linh hoạt chất hài hước tùy hoàn cảnh, loại bỏ lặp từ vô nghĩa, hạn chế dùng em-dash/en-dash (`—`/`–`) nối câu và mặc định chỉ trả về bản dịch sạch.
- **Chế độ bổ trợ**:
  - **Lorebook Extraction Mode**: Quét chương gốc để trích xuất/cập nhật Lorebook trước khi dịch.
  - **Edit / Proofread Mode**: Biên tập lại bản dịch thô, MT hoặc Convert (QT) chuẩn theo Lorebook.
  - **Consistency Audit Mode**: Rà soát lỗi lệch tên riêng, lệch thuật ngữ, đổi sai tiền tệ và nhảy xưng hô trên các chương đã dịch.

### Cài đặt

Skill tuân theo chuẩn mở **Agent Skills** (`SKILL.md`), dùng được cho Antigravity, Claude Code, OpenAI Codex, Cursor, Gemini CLI, Windsurf, OpenCode cũng như bản web (Claude.ai, ChatGPT, Gemini).

#### Cách 1: Cài nhanh đa nền tảng (Khuyên dùng)
```bash
npx skills add tmajh25/zumi-lorekeeper
```

#### Cách 2: Cài thủ công theo từng Agent

| Agent | Thư mục Toàn cục (Global) | Thư mục Theo dự án (Workspace) |
| :--- | :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/zumi-lorekeeper` | `.agents/skills/zumi-lorekeeper` |
| **Claude Code** | `~/.claude/skills/zumi-lorekeeper` | `.claude/skills/zumi-lorekeeper` |
| **OpenAI Codex** | `~/.codex/skills/zumi-lorekeeper` | `.agents/skills/zumi-lorekeeper` |
| **Cursor / Windsurf / Gemini CLI / OpenCode** | `~/.agents/skills/zumi-lorekeeper` | `.agents/skills/zumi-lorekeeper` |

Ví dụ clone bằng git:
```bash
# Thay <target-skills-dir> bằng đường dẫn trong bảng trên
git clone https://github.com/tmajh25/zumi-lorekeeper.git <target-skills-dir>
```

#### Cách 3: Dùng trên Web (Claude.ai Projects / ChatGPT Custom GPTs / Gemini Gems)
1. Tải lên `SKILL.md` và các file trong `references/` vào **Project Knowledge / Custom GPT Files / Gem**.
2. Tải thêm thư mục `lore/` của bộ truyện (`style-guide.md`, `glossary.md`, `characters/*.md`, `worldbuilding.md`, `recap.md`) vào cùng Project để AI tự tra cứu xuyên suốt các cuộc trò chuyện.

### Cách hoạt động tự động

Chỉ cần đặt file chương gốc vào `raw/`. Agent sẽ khởi tạo `lore/` nếu cần, đọc các mục liên quan, rồi trích và ghi lore mới từ chương gốc trước khi bắt đầu dịch. Sau khi lưu chương đã dịch, Agent cập nhật `recap.md` để đánh dấu tiến độ.

### Ví dụ sử dụng nhanh

- *"Khởi tạo `lore/` cho bộ truyện này (dịch sang tiếng Việt), quét `raw/ch001.txt` để điền thông tin ban đầu rồi dịch ra `translated/ch001.md`."*
- *"Đọc `lore/` rồi tiếp tục dịch `raw/ch002.txt` sang `translated/ch002.md` và cập nhật các mục mới vào Lorebook."*
- *"Dịch đoạn này sang tiếng Anh giúp tôi."*
- *"Kiểm tra nhất quán tên riêng, tiền tệ và xưng hô từ chương 1 đến chương 10 theo `lore/`."*

## License

MIT
