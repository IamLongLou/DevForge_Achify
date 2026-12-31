# DevForge Agent Skills: bản đồ workflow {#skills-atlas}

Tài liệu này chọn lọc **20 workflow hướng dẫn agent làm việc với con người**. Đây là guide phương pháp, không phải inventory toàn bộ Skills. Inventory hiện tại của DevForge có **114 file SKILL.md**: 25 Skills dùng chung, 22 ARTEX, 32 MultiAiChat DEV và 35 MultiAiChat RELEASE (bao gồm các bản .agents/.junie). Xem [Skills catalog đầy đủ](https://iamlonglou.github.io/DevForge_Achify/workspaces/skills/index.html).

- Nhóm thành kỹ thuật lõi, Archify, thiết kế, engineering, productivity và security review.
- Chọn tool theo repository; skill không áp đặt React, Python, database hoặc cloud lên project.
- Bảng dưới nêu cách làm và artifact, không phát hành nguyên prompt nội bộ.

@answer scope="20 workflow được chọn lọc · inventory tổng thể 114 file SKILL.md" span=12
@meta locale=en style=swiss

## Cấu trúc và cách đọc {#overview}

Skill chỉ dẫn agent thực hiện một quy trình. Source of truth vẫn là code, docs và test của project.

Một workflow có thể yêu cầu hỏi rõ mục tiêu, đọc hướng dẫn gần nhất và kiểm tra trạng thái trước khi sửa. Sau đó agent chạy xác minh tương xứng.

@tree id=skills-map title="Hai mươi workflow trong workspace"
| root | Agent Skills · 20 | - |
| foundation | Nguyên tắc · 1 | root |
| archify | Archify · 1 | root |
| design | Thiết kế · 2 | root |
| engineering | Engineering · 10 | root |
| productivity | Productivity · 5 | root |
| security | Security · 1 | root |

**Công nghệ của Skills:** Markdown/SKILL.md và tài liệu tham chiếu mô tả workflow. Artifact có thể là diff, test, spec, ticket, diagram hoặc report. Một số skill gọi CLI/script có sẵn; chúng không cài package hay chạy app riêng.

## Nguyên tắc, Archify và thiết kế {#foundation-design}

| Skill | Phương pháp | Công cụ / đầu ra thường gặp |
| --- | --- | --- |
| `karpathy-guidelines` | Làm rõ giả định; chọn giải pháp đơn giản nhất; giữ thay đổi hẹp; kiểm chứng hành vi. | Đọc source hiện có, diff nhỏ, test/command phù hợp; không yêu cầu framework mới. |
| `archify` | Chọn sơ đồ theo hình dạng thông tin; nối node với nguồn; phân biệt code, thiết kế và suy luận. | JSON native, Markdown Explainer, schemas, citations, CLI validate/deliver/check/browser-check; HTML/SVG offline. |
| `design-taste-frontend` | Đánh giá mục tiêu, bố cục, typography, màu, trạng thái và tính truy cập; xác định điểm làm giao diện thành bản sắc riêng. | Trình duyệt và source UI; checklist quan sát, HTML/CSS/JS của project; không ép framework. |
| `taste-copywriting` | Đánh giá giọng điệu, thông điệp, nhãn, hướng dẫn và microcopy theo người đọc/ngữ cảnh. | Nội dung UI/docs hiện có, quy ước thương hiệu nếu được cung cấp; đề xuất sửa văn bản có căn cứ. |

Archify có toolchain riêng để tạo artifact. Spec JSON/Markdown được kiểm tra rồi kết xuất thành HTML tự chứa. Trang có thể đóng gói SVG, diagram native, citation và viewer.

Browser-check là gate riêng; file đầu ra không tự fetch thêm resource ngoài.

## Engineering: từ chẩn đoán đến thay đổi {#engineering}

| Skill | Phương pháp | Công cụ / đầu ra thường gặp |
| --- | --- | --- |
| `code-review` | Đọc diff trong ngữ cảnh caller/callee; ưu tiên lỗi có thể tái hiện, regression và thiếu test. | Git diff, tìm tham chiếu, test/lint sẵn có; finding có mức độ và vị trí file. |
| `codebase-design` | Khảo sát boundary/module/dependency trước khi đề xuất cấu trúc; giữ sự khác biệt giữa thực trạng và đích đến. | Search symbol, cây module, sơ đồ architecture, note quyết định. |
| `diagnosing-bugs` | Tái hiện triệu chứng; thu bằng chứng; lần theo luồng dữ liệu đến nguyên nhân; xác nhận fix bằng reproducer. | Test tối thiểu, log/trace hiện có, debugger phù hợp repo; root cause và kiểm tra hồi quy. |
| `domain-modeling` | Làm rõ ngôn ngữ nghiệp vụ, actor, entity, invariant và quan hệ trước khi biến chúng thành model. | Glossary, sơ đồ entity/ERD, ví dụ/ngoại lệ và rule; không nhảy thẳng vào schema. |
| `implement` | Đọc hướng dẫn dự án, xác định acceptance criteria, sửa phạm vi tối thiểu rồi kiểm thử. | Source code, test runner/build hiện có, diff và kết quả kiểm tra. |
| `improve-codebase-architecture` | Tìm coupling, boundary mờ và cơ hội đơn giản hóa; cải thiện theo lát cắt có thể xác minh. | Dependency/source search, sơ đồ trước-sau, refactor và test hiện hữu. |
| `retro` | Đối chiếu mục tiêu với kết quả; ghi điều hữu ích, vấn đề, giả định và hành động cụ thể cho lần sau. | Review diff, test outcome, ghi chú ngắn/action items; thường không sửa runtime. |
| `tdd` | Viết kiểm tra thể hiện hành vi trước; xác nhận đỏ; thay đổi tối thiểu cho xanh; refactor và chạy lại. | Test framework của project, lệnh hẹp trước suite rộng; assertion không bị làm yếu để ép pass. |
| `to-spec` | Biến yêu cầu thành phạm vi, hành vi, tiêu chí chấp nhận, trường hợp lỗi và điều chưa quyết. | Markdown specification, examples, acceptance criteria và trace về yêu cầu. |
| `to-tickets` | Chia spec thành task nhỏ, có thể review/hoàn thành độc lập; chỉ rõ phụ thuộc và thứ tự. | Ticket/checklist Markdown, dependencies, acceptance criteria; không tạo ticket ngoài yêu cầu. |

Những skill này không thay thế toolchain của repository. Test chạy bằng package manager/runner vốn có; git dùng để xem thay đổi; debugger/log chỉ dùng khi project có sẵn và cần thiết.

## Productivity: làm rõ trước khi giao việc {#productivity}

| Skill | Phương pháp | Công cụ / đầu ra thường gặp |
| --- | --- | --- |
| `ask-matt` | Chọn workflow theo loại yêu cầu và mức độ sẵn sàng; tránh mở quy trình lớn khi tác vụ nhỏ đã đủ. | Bộ chọn skill và câu hỏi scope; đầu ra là workflow đề xuất/được chọn. |
| `grill-me` | Phỏng vấn từng câu để tìm giả định, quyết định và ràng buộc còn thiếu trước khi lập kế hoạch. | Câu hỏi ngắn, lựa chọn độc lập, câu trả lời của người yêu cầu; không tự đoán. |
| `grill-with-docs` | Phỏng vấn dựa trên tài liệu đã có để xác định gap, mâu thuẫn và quyết định cần chốt. | README/spec/ADR liên quan; note quyết định hoặc yêu cầu đã làm rõ. |
| `grilling` | Thử thách đề xuất qua các trường hợp biên, đánh đổi và bằng chứng; hỏi tiếp cho đến khi đủ rõ. | Lập luận có cấu trúc, giả định/điểm chưa biết, tiêu chí chốt. |
| `handoff` | Tạo bàn giao để người khác tiếp tục mà không cần đoán lịch sử hoặc trạng thái. | Markdown tóm tắt mục tiêu, việc đã làm, file liên quan, kiểm tra, blocker và bước kế tiếp. |

Các workflow phỏng vấn giúp người dùng giữ quyền quyết định. Một câu hỏi nên tập trung một lựa chọn; kết quả cần thể hiện phần đã biết, phần chưa biết và người chịu trách nhiệm chốt.

## Security review có kiểm soát {#security}

| Skill | Phương pháp | Công cụ / đầu ra thường gặp |
| --- | --- | --- |
| `security-audit` | Rà soát phòng thủ trong source được cho phép; ghi điều kiện, ảnh hưởng, bằng chứng và cách giảm thiểu. Không khẳng định đã chạy kiểm thử nếu chỉ đọc code. | Source, cấu hình/dependency liên quan và report có vị trí; không quét target ngoài phạm vi hay tự khai thác hệ thống. |

Đây là quy trình đánh giá mã và cấu hình được phép, không phải hướng dẫn tấn công target. Kết quả phải phân biệt quan sát được với giả thuyết, chỉ ra giới hạn, không công khai credential hoặc thông tin riêng.

## Ranh giới vận hành {#boundaries}

- Nội dung skill chỉ dẫn cách làm; không chứng minh mọi project đã dùng skill hoặc có cùng toolchain.
- Chạy test, browser, linter hay script phải phục vụ yêu cầu hiện tại; không tự động thực thi mọi bước trong mọi project.
- Code, secret, cấu hình local và prompt riêng không được sao chép vào catalog public.
- Dự án quyết định ngôn ngữ, framework, test runner và deploy; agent tuân theo quy ước đã có.

Quay lại [Workspace atlas](https://iamlonglou.github.io/DevForge_Achify/) · đọc [giải thích kỹ thuật và thuật toán](https://iamlonglou.github.io/DevForge_Achify/technical-details.html) · xem [IRAS](https://iamlonglou.github.io/DevForge_Achify/iras-architecture.html), [WorldMonitor](https://iamlonglou.github.io/DevForge_Achify/worldmonitor-architecture.html) và [Software Factory](https://iamlonglou.github.io/DevForge_Achify/software-factory-architecture.html).