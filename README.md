# Marketing Skills - Claude Code

Bộ kỹ năng (SKILL) Marketing được xây dựng trên Claude Code bởi một Marketing professional.

## Bộ Kỹ Năng

### SKILL 1: Content Creator (`/content-creator`)
Tạo nội dung Marketing chuyên nghiệp cho mạng xã hội, email và chiến dịch.

**Tính năng:**
- Tạo caption Facebook, Instagram, TikTok
- Soạn campaign brief đầy đủ
- Viết email marketing theo template
- Lưu kết quả vào thư mục `outputs/`

**Cách dùng:** Gõ `/content-creator` trong Claude Code

**Cấu trúc:**
```
skills/content-creator/
├── SKILL.md                  ← Hướng dẫn chính
├── templates/
│   ├── social-post.md        ← Template mạng xã hội
│   ├── campaign-brief.md     ← Template chiến dịch
│   └── email-template.md     ← Template email
└── examples/
    └── sample-output.md      ← Ví dụ kết quả
```

---

### SKILL 2: Drive Saver (`/drive-saver`)
Lưu nội dung marketing lên Google Drive tự động qua MCP.

**Kết nối nền tảng ngoài:** Google Drive API (qua MCP Plugin)

**Tính năng:**
- Kết nối trực tiếp với Google Drive
- Tạo file Google Docs từ nội dung đã soạn
- Tìm kiếm file/folder trên Drive
- Liệt kê files gần đây

**Cách dùng:** Gõ `/drive-saver` trong Claude Code

**Cấu trúc:**
```
skills/drive-saver/
└── SKILL.md                  ← Hướng dẫn + MCP instructions
```

---

## Cấu Trúc Thư Mục Đầy Đủ

```
marketing-skills-claude/
├── README.md
├── .claude/
│   └── skills/
│       ├── content-creator.md    ← File kích hoạt SKILL 1
│       └── drive-saver.md        ← File kích hoạt SKILL 2
├── skills/
│   ├── content-creator/          ← SKILL 1 (files & folder)
│   │   ├── SKILL.md
│   │   ├── templates/
│   │   └── examples/
│   └── drive-saver/              ← SKILL 2 (MCP external)
│       └── SKILL.md
└── outputs/                      ← Kết quả từ chạy SKILL
```

## Outputs

- `outputs/` — Chứa nội dung marketing được tạo ra từ SKILL 1
- `outputs/conversation-export.txt` — Lịch sử hội thoại với Claude Code

## Thông tin

- **Tác giả:** Marketing Professional
- **Công cụ:** Claude Code (Anthropic)
- **Ngày tạo:** 11/05/2026
