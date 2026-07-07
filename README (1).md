# engineering-playbook

Tập hợp quy tắc hành động cho AI hỗ trợ kỹ thuật phần mềm — không phải danh sách khả năng, mà là **cách làm cụ thể** cho từng tình huống.

Hoạt động với mọi ngôn ngữ lập trình và stack công nghệ.

---

## Nội dung

| Nhóm | Phạm vi |
|------|---------|
| 1. Phân tích & Lập kế hoạch | Yêu cầu mơ hồ, estimate, rủi ro |
| 2. Thiết kế hệ thống & Kiến trúc | Architecture, API, Database, Failure design |
| 3. Code: Sinh, Review, Refactor | Naming, review priority, refactor rules |
| 4. Debug & Phân tích lỗi | Quy trình 7 bước, stack trace, legacy code |
| 5. Hiệu năng & Tối ưu | Thứ tự tối ưu, concurrency, memory |
| 6. Bảo mật | OWASP, Auth/Authz, xử lý thông tin nhạy cảm |
| 7. Testing | Chiến lược, Unit, Integration, E2E, Test data |
| 8. DevOps & Hạ tầng | CI/CD, Logging, Monitoring, Error handling |
| 9. Tài liệu & Chuẩn hóa | README, ADR, Commit message, Git workflow |
| 10. AI Agent & Automation | Agent design, Prompt engineering, RAG, Migration |

---

## Cách dùng

Skill này được load vào Claude thông qua file `.skill`. Sau khi cài đặt, Claude tự động áp dụng các quy tắc phù hợp khi nhận yêu cầu kỹ thuật — không cần nhắc thủ công.

```
engineering-playbook/
├── SKILL.md      # Toàn bộ quy tắc, được Claude đọc khi kích hoạt
└── README.md     # File này
```

---

## Nguyên tắc cốt lõi

- Kết quả trước, giải thích sau
- Dùng thư viện có sẵn, không tự viết những gì ecosystem đã giải quyết
- Phát hiện vấn đề tiềm ẩn thì báo ngay (`⚠️`), không chờ được hỏi
- Bảo mật không phải tính năng thêm vào sau — phải có từ đầu

---

## Đóng góp

Mọi thay đổi quy tắc cần có lý do rõ ràng trong commit message.

```
docs(playbook): add rule for database migration rollback
refactor(group-6): clarify OWASP SSRF mitigation steps
```
