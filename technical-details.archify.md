# DevForge: thuật toán và công nghệ {#engineering-atlas}

Trang này giải thích luồng xử lý và công nghệ có thể đối chiếu trong các dự án. IRAS là thiết kế mục tiêu; WorldMonitor và Software Factory dựa trên tài liệu; X01 chỉ công bố kỹ thuật đã lọc.

- Không đồng nhất ý tưởng với tính năng đã triển khai.
- Code trong trang là pseudocode giải thích, không phải bản sao source.
- Ảnh, video, nội dung, tên riêng, cấu hình máy và code có dữ liệu cá nhân không thuộc phạm vi công khai.

@answer scope="IRAS · WorldMonitor · Software Factory · X01 kỹ thuật đã lọc" span=12
@meta locale=en style=editorial
@source iras title="IRAS architecture atlas" url="https://iamlonglou.github.io/DevForge_Achify/iras-architecture.html"
@source worldmonitor title="WorldMonitor runtime atlas" url="https://iamlonglou.github.io/DevForge_Achify/worldmonitor-architecture.html"
@source factory title="Software Factory atlas" url="https://iamlonglou.github.io/DevForge_Achify/software-factory-architecture.html"

## Đọc trạng thái trước khi đọc stack {#status}

**Thiết kế** nghĩa là mục tiêu chưa xác minh triển khai; **đã đối chiếu** nghĩa là tài liệu/code mô tả thành phần cụ thể; **pseudocode** chỉ minh họa cơ chế. Repo được khảo sát không mặc định là dependency đã chọn.

| Phần | Trạng thái | Căn cứ |
| --- | --- | --- |
| IRAS | Thiết kế mục tiêu | README mô tả yêu cầu, chưa chốt implementation. [Atlas IRAS](source:iras) |
| WorldMonitor | Ứng dụng và kiến trúc được ghi nhận | SPA TypeScript, dữ liệu qua bootstrap/API/cache tới bản đồ và panel. [Atlas WorldMonitor](source:worldmonitor) |
| Software Factory | Workbench và PoC riêng | MultiAIChat không đồng nghĩa Junie MCP Broker. [Atlas Software Factory](source:factory) |
| X01 | Tóm tắt kỹ thuật đã lọc | Thuật toán được rà trong source local; không công khai asset/nội dung riêng. |

## IRAS: nghiên cứu theo bằng chứng {#iras}

IRAS hướng tới khảo sát câu hỏi đa nguồn để người dùng tự quyết định kết luận. Thiết kế đặt truy nguyên, bất định, phản chứng và quyền truy cập hợp lệ làm ranh giới; README chưa xác nhận crawler, kho dữ liệu hay framework agent đã triển khai. [Xem kiến trúc IRAS](source:iras).

@workflow id=iras-research title="Chu trình nghiên cứu có thể truy nguyên"
| lane scope | Xác định câu hỏi |
| lane evidence | Thu thập căn cứ |
| lane review | Kiểm tra & báo cáo |
| question | Câu hỏi & phạm vi | external | scope |
| plan | Lập kế hoạch nguồn | backend | scope |
| access | Kiểm tra quyền truy cập | security | evidence |
| collect | Thu thập nguồn được phép | cloud | evidence |
| record | Ghi claim và trích dẫn | database | evidence |
| verify | Đối chiếu, giữ bất đồng | backend | review |
| report | Báo cáo giới hạn & căn cứ | external | review |
| question > plan | phạm vi | |
| plan > access | nguồn phù hợp | |
| access > collect | được phép | emphasis |
| collect > record | nội dung + metadata | |
| record > verify | chứng cứ có nguồn | emphasis |
| verify > report | kết quả / khoảng trống | |

Phương pháp dự kiến: phân rã câu hỏi; ưu tiên bối cảnh Việt Nam rồi đối chiếu quốc tế; chuẩn hóa và loại bản trùng; lưu claim cùng URL, trích đoạn, thời điểm; phân biệt dữ kiện, nhận định, suy luận và giả thuyết. Giữ cả phản chứng và khoảng trống thay vì gộp thành điểm số không có phương pháp kiểm chứng.

Scrapy, Playwright, Crawlee, Browsertrix, Auto Archiver, Aleph và FollowTheMoney là các hướng khảo sát trong tài liệu, chưa phải lựa chọn/tích hợp. Nếu nguồn yêu cầu đăng nhập, bị giới hạn hoặc chặn, ghi nhận giới hạn, tìm nguồn/API được phép hoặc xin quyền; không vượt paywall, CAPTCHA hay kiểm soát truy cập.

Pseudocode: `scope = decompose(question); docs = collectOnlyPermittedSources(scope); evidence = normalizeDeduplicateAndAttachProvenance(docs); report = presentClaimsContradictionsAndGaps(evidence);` — người dùng quyết định kết luận.

## WorldMonitor: dữ liệu thành bản đồ trực tiếp {#worldmonitor}

WorldMonitor hợp nhất nhiều miền dữ liệu trong SPA TypeScript. Seed jobs cập nhật dữ liệu; cache/API phục vụ bootstrap và domain calls; client nạp panel/layer rồi render bản đồ, globe và phân tích nền. Không phải mọi request đều đi qua cùng dịch vụ. [Xem runtime atlas](source:worldmonitor).

@sequence id=worldmonitor-data title="Đường đi chính của dữ liệu"
| actor jobs | ETL | backend |
| actor redis | KV | database |
| actor api | API | cloud |
| actor app | UI | frontend |
| actor worker | ML | backend |
| jobs | redis | Seed |
| redis | api | Read | return |
| api | app | Data | return |
| app | worker | Inference | default |
| worker | app | Output | return |

Stack được ghi nhận: TypeScript/Vite; deck.gl và MapLibre cho layer địa lý; globe.gl cho địa cầu; Web Workers cho tính toán nền; IndexedDB cho một số dữ liệu client; Redis cho snapshot/freshness; Tauri 2 cho vỏ desktop.

Một số luồng phân tích dùng ONNX/Transformers.js. Layer registry chọn renderer; điểm, đường, polygon, heatmap và H3 thành primitive GPU.

Supercluster gom marker gần nhau tùy mức zoom để giảm số đối tượng vẽ; đây là gom cụm hiển thị, không chứng minh quan hệ nhân quả.

Bootstrap ưu tiên tier nhanh rồi đầy đủ; panel đang thấy được nạp trước; refresh phụ thuộc freshness và biến thể. Edge/API áp dụng origin check, rate limit, cache header và xử lý lỗi theo endpoint.

Pseudocode: `prepareState(); startWorkers(); bootstrapFastThenComplete(); renderMapAndPanels(); loadVisibleDataFirst(); refreshByFreshnessAndVariant();`.

## Software Factory: người dùng giữ quyền quyết định {#factory}

MultiAIChat là workbench để người dùng chọn dịch vụ, gửi prompt theo workflow, thu phản hồi và so sánh. Junie MCP Broker là PoC độc lập, không đại diện toàn phân hệ và không tự gửi prompt hay merge code. [Xem atlas Software Factory](source:factory).

@workflow id=multiaichat title="Điều phối phản hồi đa dịch vụ"
| lane request | Khai báo yêu cầu |
| lane collect | Gọi dịch vụ đã chọn |
| lane decide | Người dùng đánh giá |
| input | Yêu cầu | external | request |
| choose | Chọn dịch vụ | external | request |
| adapter | Adapter | backend | collect |
| response | Phản hồi | backend | collect |
| compare | So sánh | backend | decide |
| approve | Người dùng duyệt | external | decide |
| input > choose | |
| choose > adapter | |
| adapter > response | |
| response > compare | | emphasis |
| compare > approve | | emphasis |

Tài liệu mô tả React/TypeScript và Tauri 2/Rust cho desktop, provider adapters, WebView/session và trạng thái timeout/retry/skip/replay. Adapter phụ thuộc giao diện nhà cung cấp nên có thể cần cập nhật; không né xác thực hay giới hạn provider. Broker PoC dùng SQLite chia sẻ task/trạng thái/kết quả giữa các phiên; Owner duyệt CLI trước khi task chạy.

Pseudocode: `providers = user.selectProviders(); responses = await runChosenAdapters(providers, prompt); comparison = compare(responses); result = user.approveOrRevise(comparison);`.

## TEST_xmas-tree: phân biệt tap và drag {#xmas-tree}

Source web đã rà ghi vị trí/thời điểm ở `pointerdown`; tại `pointerup`, dùng khoảng cách Euclid và thời gian giữ. Tap hợp lệ khi dịch chuyển không quá **8 px** và giữ không quá **500 ms**; bỏ qua control/form và chờ loader kết thúc. Pixel CSS đổi sang tọa độ camera chuẩn hóa: `x = 2·clientX/width − 1`; `y = 1 − 2·clientY/height`.

Three.js dựng hạt bằng `BufferGeometry`/`Points`, vệt chuyển động bằng line geometry; vật liệu điều khiển màu, kích thước, blending và depth. Giải thích này chỉ nêu input và phép dựng, không đưa ảnh/video hay tên/nội dung riêng lên atlas.

Pseudocode: `down = {position, performance.now()}; moved = hypot(pointerDelta); held = now-down.time; if moved<=8px and held<=500ms and targetIsNotControl: launch(normalizeToCamera(pointer));`.

Regression tests của dự án bao phủ hành vi tap/drag cùng một số tình huống tương tác. Source local chưa có liên kết công khai trong repo Atlas; trang này không giả tạo đường dẫn source.

## ProjectPy: hình học, spline và pixel renderer {#projectpy}

ProjectPy gồm các script Python dùng NumPy cho mảng/hình học và Pygame cho preview/cửa sổ ảnh. Riêng `christmas_tree.py` dùng ModernGL và GLSL để render hoạt ảnh pixel-grid. Phần này chỉ mô tả toán học/pipeline; không chép chữ, sprite, hình hay video.

**Cây và chuyển động:** khung 1080×1920 được vẽ trên lưới 270×480 ở 60 fps. `ease` tính smoothstep `t²(3−2t)`; bán kính cây giảm theo `h^0.92`; ánh sáng chạy trên đường xoắn dùng `sin/cos`. Hạt có vận tốc ngang giảm theo lực cản mũ và chuyển động đứng theo gia tốc. Ví dụ: `r=3+width*h^0.92; angle=2π*7.5*u; x=vx*(1−exp(−2t))/2; y=vy*t−34*t²`.

**Hình học bó hoa:** `lantern_tulips.py` và `lavender_bouquet.py` dựng cánh từ lưới tham số, spline bậc ba qua điểm điều khiển và phép quay/đổi basis. `lavender_bouquet.py` lấy mẫu dày rồi resample theo chiều dài cung để đặt điểm đều hơn. Gradient theo hai trục kết hợp tích có hướng để tính pháp tuyến bề mặt.

**Texture và biến thiên:** `lavender_bouquet.py` tạo value noise bằng lưới ngẫu nhiên có seed và nội suy `smoothstep`. FBM cộng nhiều octave với trọng số giảm dần; ba lượt box blur tách trục làm mềm lớp ảnh. Seed cố định giúp kết quả lặp lại.

**Pixel resolve:** geometry được chiếu lên ô ảnh; depth sort và owner map chọn bề mặt nhìn thấy cho mỗi pixel. Mảng trait giữ màu, normal, gloss, glow và depth để shader tính ánh sáng. Các bước này giải thích cách dựng, không đưa asset hay bản render lên trang.

Các file `christmas_tree.py`, `lantern_tulips.py`, `lavender_bouquet.py` được xem ở mức thuật toán. Với `FlowerForGV`, chỉ giữ tên họ kỹ thuật tổng quát; không trích source ứng dụng, nội dung người nhận, asset hay cấu hình local.

## Ranh giới công khai {#privacy}

Atlas công khai thuật toán phổ thông, ngôn ngữ, thư viện, luồng và pseudocode khái quát. Source X01 được rà trong checkout local nên không gắn link source công khai chưa xác minh.

- Loại ảnh, video, nền, âm thanh, asset, tên người nhận, lời nhắn, nội dung nhóm/gia đình và metadata cá nhân.
- Loại token, khóa, cấu hình máy, đường dẫn local và file chưa rà.
- Chỉ mô tả kỹ thuật tạo hình hoa; không trích code ứng dụng.

Đi tiếp: [Workspace atlas](https://iamlonglou.github.io/DevForge_Achify/) · [Skills Atlas](https://iamlonglou.github.io/DevForge_Achify/skills-atlas.html) · [IRAS](https://iamlonglou.github.io/DevForge_Achify/iras-architecture.html) · [WorldMonitor](https://iamlonglou.github.io/DevForge_Achify/worldmonitor-architecture.html) · [Software Factory](https://iamlonglou.github.io/DevForge_Achify/software-factory-architecture.html).