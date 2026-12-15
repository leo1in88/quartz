# Bản tin sáng 2026-12-15

## Phần 1 — Tin Công nghệ & AI (qua AGY, Gemini 4 Hydrogen Medium)

**Tóm tắt ngày:** Ngày 14–15/12/2026 chứng kiến cuộc đua "Computer Use" tốc độ cao bùng nổ khi OpenAI tung Skydive (xử lý qua luồng video trực tiếp) ngay cùng ngày DeepSeek cập nhật V4.1-Flash-1214 tối ưu tác vụ dài hạn, song song với hàng loạt cảnh báo an ninh mạng nghiêm trọng từ sự cố xâm nhập HashiCorp HCP Terraform, lỗ hổng Microsoft tại Bộ Tài chính Pháp đến đường dây zero-day phía sau spyware Predator.

---

### 1. OpenAI ra mắt Skydive: Điều khiển máy tính bằng giọng nói và video thời gian thực
OpenAI công bố **Skydive**, giao diện mới trong ứng dụng ChatGPT trên macOS cho phép người dùng điều khiển máy tính bằng giọng nói hoặc văn bản ở tốc độ nhanh hơn hơn 10 lần so với tính năng computer use trước đây. Thay vì vòng lặp chụp ảnh màn hình – chờ suy luận – thao tác, Skydive truyền **luồng video trực tiếp** toàn màn hình kết hợp **luồng token âm thanh** thẳng vào mô hình, giúp rút ngắn thời gian phản hồi nhanh hơn 17 lần (mặc định) đến 26 lần (chế độ Fastest) so với GPT-6.1 Terra trước đó. Trên benchmark OSWorld 2.1, Skydive hoàn thành tác vụ trong khoảng 2 phút thay vì 11 phút, đồng thời hỗ trợ vẽ chú thích trực tiếp lên màn hình và ưu tiên thao tác chuột/phím của người dùng để ngắt bất cứ lúc nào. OpenAI khẳng định không lưu trữ hình ảnh, video màn hình hay âm thanh từ micro, và đã triển khai trước cho người dùng Pro (ngoài EEA, Anh, Thụy Sĩ) và Business Premium trên macOS.
- Nguồn: [Meet Skydive | OpenAI](https://openai.com/index/meet-skydive/)

### 2. DeepSeek phát hành DeepSeek-V4.1-Flash-1214, hợp tác huấn luyện trên NVIDIA và Ascend 950DT
DeepSeek cập nhật mô hình **DeepSeek-V4.1-Flash-1214** đồng loạt trên Web, App và API (`deepseek-flash`) với giá và cách gọi không đổi. Điểm đáng chú ý về hạ tầng là mô hình này được **huấn luyện liên hợp trên GPU NVIDIA và chip Ascend 950DT**, đồng thời cải thiện mạnh khả năng **gọi công cụ song song (parallel tool calls)** để giảm thời gian chờ và rút ngắn tổng thời gian thực thi tác vụ mà không làm tăng độ dài đầu ra. Trên các benchmark agentic so với bản 1017, mô hình đạt 61,1 điểm Terminal Bench 4.1, 46,5 điểm Terminal Bench Science 0.1, 13,1 điểm SWE-sweep, 83,3* điểm OSWorld V2.1 (tập offline 82 tác vụ) và 65,7 điểm THU-ResearchMath. Bản cập nhật cũng tăng cường khả năng tự vận hành máy tính (Computer Use) chạy nền thông qua các framework như DeepSeek Harness, Codex, Claude Code, OpenCode, cùng kỹ năng dựng mô hình 3D, tái tạo cảnh động từ video và viết kernel phục vụ tự huấn luyện.
- Nguồn: [Change Log | DeepSeek API Docs](https://api-docs.deepseek.com/updates/)

### 3. HashiCorp HCP Terraform bị truy cập trái phép, gián đoạn dịch vụ suốt 5 ngày
Trang trạng thái chính thức của HashiCorp xác nhận hệ thống **HCP Terraform** (trước đây là Terraform Cloud) đã phát hiện **truy cập trái phép (unauthorized access)** trong môi trường dịch vụ, dẫn tới đợt gián đoạn kéo dài 5 ngày liên tiếp ảnh hưởng cả HCP Terraform và HCP Waypoint. Song song đó, một số chức năng của HCP Vault Dedicated (tạo mới, mở rộng, nâng cấp hoặc khôi phục từ backup) và HCP Infragraph Snapshots cũng ghi nhận suy giảm dịch vụ trong 3 ngày, dù các cụm Vault hiện hữu vẫn chạy bình thường. HashiCorp cho biết đang chuẩn bị khôi phục dịch vụ dự kiến vào 20h giờ miền Đông Mỹ (17h PT) thứ Hai 14/12/2026. Sau khi mở lại, nền tảng sẽ bổ sung cơ chế bắt buộc khách hàng tự xác nhận kích hoạt lại hoạt động cho từng tenant để tự kiểm soát thời điểm nối lại.
- Nguồn: [HashiCorp Services Status](https://status.hashicorp.com)

### 4. Điều tra của Lighthouse Reports: Công ty an ninh mạng Mỹ Kryptos Logic cung cấp zero-day cho spyware Predator
Cuộc điều tra chung của Lighthouse Reports, Amnesty International Security Lab, Mother Jones, Inside Story và Haaretz phanh phui việc **Kryptos Logic** — công ty Mỹ từng được ca ngợi vì tìm ra "kill switch" chặn mã độc WannaCry năm 2017 — lại chính là nguồn cung cấp lỗ hổng zero-day iOS và Android cho **Intellexa**, nhà phát triển phần mềm gián điệp **Predator**. Dựa trên hồ sơ kiện tụng bị che mờ sơ sài tại Israel năm 2020, tài liệu nội bộ và phân tích mã nguồn (các bộ khai thác mang tên lóng *Smack*, *Crank*, *Molly*, *Yaba*), nhóm điều tra cho thấy Kryptos Logic đã ký thỏa thuận chia sẻ doanh thu với Intellexa từ tháng 2/2020 và tiếp tục cung cấp bản vá vượt rào bảo mật đến ít nhất năm 2024 — ngay cả sau khi Intellexa bị Bộ Thương mại Mỹ đưa vào danh sách đen (7/2023) và bị Bộ Tài chính trừng phạt (2024). Vụ việc chỉ ra lỗ hổng lớn trong kiểm soát spyware thương mại khi các nhà cung cấp exploit thượng nguồn tại Mỹ hoạt động ngoài tầm giám sát.
- Nguồn: [Hidden Exploits — Lighthouse Reports](https://www.lighthousereports.com/investigation/hidden-exploits/)

### 5. Bộ Tài chính Pháp xác nhận bị xâm nhập qua lỗ hổng nghiêm trọng trên ứng dụng Microsoft
Tổng cục Kho bạc (Direction générale du Trésor) thuộc Bộ Kinh tế và Tài chính Pháp ra thông cáo xác nhận hệ thống thông tin của cơ quan này đã bị tấn công mạng trong đêm 9 rạng sáng 10/12/2026. Kẻ tấn công đã khai thác một **lỗ hổng nghiêm trọng mới phát hiện liên quan đến ứng dụng của Microsoft** để xâm nhập trái phép vào hệ thống. Cơ quan này cho biết đã áp dụng các biện pháp phòng vệ khẩn cấp, chủ động ngắt kết nối (offline) một số dịch vụ để phục vụ điều tra pháp y số và phối hợp chặt chẽ với các đơn vị an ninh mạng cấp bộ và liên bộ nhằm khôi phục hệ thống an toàn trong thời gian sớm nhất.
- Nguồn: [Ministère des Finances — Communiqué N°1323](https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/)

### 6. keytremor: MacBook có thể đọc trộm phím gõ qua cảm biến chuyển động không cần cấp quyền
Dự án mã nguồn mở **keytremor** chứng minh rằng cảm biến gia tốc kế và con quay hồi chuyển (tần số 800 Hz) tích hợp trên MacBook Apple Silicon có thể bị bất kỳ ứng dụng macOS nào đọc mà **không hề có hộp thoại xin quyền (0 permission prompts)** hay đèn báo riêng tư. Mỗi phím bấm tạo ra rung động và độ xoắn khung máy đặc trưng kéo dài khoảng 130 ms; một mạng nơ-ron tích chập dư (residual CNN) kết hợp mô hình ngôn ngữ chỉ cần 3–15 phút gõ mẫu để học đặc trưng từng phím. Trong thử nghiệm trên MacBook Air M5 (macOS 26.6.2, 17.458 lượt nhấn phím), mô hình khôi phục được **87,9% ký tự** (đoán đúng ngay lần đầu 67,9% phím) khi biết thời điểm nhấn phím, và đạt **39,1% ký tự** khi chỉ dựa hoàn toàn vào cảm biến rung, phơi bày khoảng trống kiểm soát quyền riêng tư phần cứng trên macOS.
- Nguồn: [ds-kimi/keytremor — GitHub](https://github.com/ds-kimi/keytremor)

### 7. Grad: Stack post-training mã nguồn mở biến log thực tế thành mô hình AI nhỏ chuyên biệt
Dự án **Grad** (`gradiated/grad`, Show HN) giới thiệu bộ công cụ mã nguồn mở (CLI, recipe và SDK cho Python, TypeScript, Go, Rust) giúp lập trình viên lấy dữ liệu trace thực tế từ Langfuse, Braintrust hoặc PostHog để tinh chỉnh (SFT/RL) các mô hình nhỏ kích thước 100M–27B tham số. Nhóm phát triển cho rằng với các tác vụ hẹp như định tuyến mô hình (model-routing), bộ lọc an toàn, ra quyết định hay embedding, mô hình nhỏ được huấn luyện đúng ngữ cảnh có thể vượt mô hình frontier (như Astra hay Fable) với **chi phí và độ trễ thấp hơn 100–1.000 lần**. Người dùng có thể chạy cục bộ, tự host trên Kubernetes hoặc tải trọng số LoRA về phục vụ trực tiếp bằng vLLM hay SGLang.
- Nguồn: [gradiated/grad — GitHub](https://github.com/gradiated/grad)

### 8. Google Antigravity CLI gặp lỗi ghi đè file log 25 MB mỗi giây, đốt 287 GB ổ cứng trong 3,5 giờ
Một báo cáo lỗi trên GitHub của **Google Antigravity CLI (`agy` 1.5.11 trên Linux)** thu hút chú ý lớn trên Hacker News khi ghi nhận hiện tượng khuếch đại ghi (write amplification) nghiêm trọng từ tác vụ nền. Cụ thể, khi một lệnh chạy nền (như test runner) cập nhật thanh trạng thái mỗi giây và lượt hội thoại của mô hình đã kết thúc, tiến trình `agy` không ghi nối tiếp (append) mà **cắt rỗng và ghi lại toàn bộ file log 25 MB mỗi giây một lần**. Đo đạc trực tiếp qua `/proc/<pid>/io` cho thấy `write_bytes` tăng tới 252 MB chỉ trong 10 giây và đạt **287 GB sau khoảng 3,5 giờ** chỉ cho một file log 25 MB, đặt ra cảnh báo về hao mòn SSD và quản lý vòng đời tiến trình nền trong các công cụ coding agent.
- Nguồn: [google-antigravity/antigravity-cli Issue #1641 — GitHub](https://github.com/google-antigravity/antigravity-cli/issues/1641)

---

### Xu hướng đáng chú ý
- **Agent "Computer Use" chuyển từ vòng lặp ảnh tĩnh sang luồng video & nền thời gian thực:** Cả OpenAI Skydive (stream video + audio token trực tiếp trên desktop) lẫn DeepSeek-V4.1-Flash-1214 (parallel tool calls + CUA chạy nền) đều giải quyết nút thắt lớn nhất của AI agent hiện nay là độ trễ thao tác giao diện, đưa tốc độ hoàn thành tác vụ máy tính từ hàng chục phút xuống còn vài phút.
- **Đa dạng hóa phần cứng huấn luyện và tối ưu chi phí suy luận theo hai cực:** Trong khi DeepSeek công khai huấn luyện liên hợp trên GPU NVIDIA và Ascend 950DT để giảm phụ thuộc phần cứng đơn nguồn, làn sóng công cụ như `grad` lại đẩy mạnh hướng chưng cất dữ liệu thực tế xuống mô hình nhỏ 100M–27B cho tác vụ sản xuất để cắt giảm 100–1.000× chi phí so với gọi mô hình frontier.
- **Hạ tầng phát triển & đám mây đối mặt rủi ro kép từ bảo mật đến lỗi vận hành cấp thấp:** Từ sự cố xâm nhập buộc HCP Terraform ngừng hoạt động 5 ngày, vụ Bộ Tài chính Pháp bị tấn công qua lỗ hổng Microsoft, đến lỗi ghi đè 287 GB log của `agy`, độ tin cậy của chuỗi công cụ DevOps và agent đang trở thành điểm nghẽn sống còn.
- **Bề mặt tấn công mở rộng sang cả chuỗi cung ứng zero-day lẫn cảm biến vật lý không cần cấp quyền:** Phóng sự về Kryptos Logic cho thấy kiểm soát spyware sẽ thất bại nếu bỏ qua các nhà cung cấp exploit thượng nguồn, còn `keytremor` nhắc nhở rằng ranh giới quyền riêng tư của hệ điều hành vẫn bỏ ngỏ các kênh phụ (side-channel) như cảm biến chuyển động 800 Hz.

---
*Ghi chú truy cập nguồn (từ AGY): Hai bài trên Ars Technica (về lỗ hổng Windows đang bị khai thác và sự cố gián đoạn Azure 11 giờ ngày 14/12/2026) trả về mã HTTP 405 và RSS của TechCrunch trả về HTTP 403 khi truy vấn trực tiếp, nên không đưa vào phần tóm tắt chi tiết do không đọc được toàn văn trang gốc. Liên kết `gemini.google/overview/agent/` chuyển hướng về trang giới thiệu chung `gemini.google/about/`.*

## Phần 2 — XDA Developers: 5 bài trending hôm nay (qua AGY)

> **Lưu ý:** Kết nối trực tiếp tới `xda-developers.com` từ máy hiện bị timeout. Danh sách và tóm tắt dưới đây được tổng hợp từ kết quả tìm kiếm web và các trang tổng hợp (`windowsforum.com`, `daily.dev`), **chưa đối chiếu trực tiếp nội dung bài gốc trên XDA Developers**.

### 1. Chẩn đoán và khắc phục lỗi Double NAT trên Windows 10/11 và mạng gia đình
- **Ngày ghi nhận:** 14/12/2026 · Nguồn tham chiếu: [WindowsForum (tổng hợp bài XDA)](https://windowsforum.com/news/how-to-diagnose-and-fix-double-nat-on-windows-10-and-11-bridge-mode-cgnat-and-port-forwarding.456862/)

Bài viết phân tích tình trạng Double NAT (hai lớp dịch địa chỉ mạng liên tiếp) thường xảy ra khi người dùng cắm router cá nhân vào phía sau gateway cáp quang do nhà mạng (ISP) cung cấp. Dù các tác vụ duyệt web hay xem video thông thường vẫn hoạt động, Double NAT gây lỗi nghiêm trọng cho chơi game trực tuyến, port forwarding, VPN tự host, máy chủ media hoặc truy cập máy tính từ xa. Tác giả hướng dẫn ba phương pháp xử lý chính gồm: bật chế độ Bridge Mode / IP Passthrough trên thiết bị của ISP, chuyển router cá nhân sang chế độ Access Point (AP Mode), hoặc cấu hình port forwarding hai chặng thủ công nếu không thể bridge.

### 2. Biến cáp đồng trục (Coax) sẵn có thành mạng Ethernet với MoCA Adapter
- **Ngày ghi nhận:** 14/12/2026 · Nguồn tham chiếu: [WindowsForum (tổng hợp bài XDA)](https://windowsforum.com/news/moca-adapters-turn-existing-coax-into-ethernet-and-check-filters-splitters-and-compatibility.456899/)

Bài viết giới thiệu giải pháp dùng adapter MoCA (Multimedia over Coax Alliance) để tận dụng hệ thống cáp đồng trục TV có sẵn trong nhà làm đường truyền Ethernet tốc độ cao khi việc đi dây Cat6a xuyên tường quá phức tạp hoặc tốn kém. Theo mô tả, chuẩn MoCA 2.5 có thể đạt băng thông chia sẻ lên tới 2.5 Gbps với độ trễ thấp (khoảng dưới 3–5 ms), ổn định hơn Wi-Fi mesh hay Powerline. Khi triển khai, người dùng cần nối một adapter từ router vào ổ coax và đặt adapter thứ hai ở phòng cần mạng, đồng thời lưu ý dùng bộ chia (splitter) tương thích tần số MoCA (lên tới 1675 MHz) và gắn bộ lọc PoE (PoE filter) để tránh rò rỉ tín hiệu sang hàng xóm.

### 3. Matter từng được kỳ vọng xóa bỏ rào cản thương hiệu smart home, nhưng Home Assistant đã làm được trước
- **Ngày ghi nhận:** 11/12/2026 · Tác giả: Patrick Hearn (XDA) · Nguồn tham chiếu: [daily.dev (XDA Developers)](https://daily.dev/posts/matter-was-supposed-to-make-smart-home-brands-irrelevant-and-home-assistant-got-there-first-btoi7xz0i)

Bài viết đánh giá khoảng cách giữa kỳ vọng và thực tế của chuẩn nhà thông minh Matter sau nhiều năm ra mắt. Dù Matter hứa hẹn chấm dứt tình trạng khóa hệ sinh thái giữa Alexa, Google Home, Apple HomeKit hay SmartThings, quá trình triển khai chậm chạp và tính năng phân mảnh khiến chuẩn này chưa đạt được sự liền mạch như mong đợi. Tác giả chỉ ra rằng Home Assistant đã đạt được khả năng liên thông đa thương hiệu từ trước đó rất lâu. Nhờ Home Assistant, người dùng có thể tự do kết hợp các thiết bị từ nhiều hệ sinh thái đóng (như camera chỉ hỗ trợ HomeKit) vào một hệ thống điều khiển cục bộ thống nhất dựa trên công năng và giá thành thực tế.

### 4. Claude và ChatGPT giờ nhớ mọi thứ, nên tôi chuyển các phiên riêng tư sang LLM cục bộ biết "quên"
- **Ngày ghi nhận:** 10/12/2026 · Nguồn tham chiếu: [daily.dev (XDA Developers)](https://daily.dev/posts/claude-and-chatgpt-now-remember-everything-about-me-so-i-moved-all-my-private-sessions-to-a-local-l-mds7m0pa4)

Trước việc các trợ lý AI đám mây như ChatGPT và Claude bật mặc định tính năng ghi nhớ lịch sử và ngữ cảnh người dùng trên máy chủ doanh nghiệp, tác giả quyết định chuyển toàn bộ các phiên làm việc riêng tư sang mô hình ngôn ngữ chạy cục bộ (local LLM). Thiết lập sử dụng các mô hình như Qwen (chẳng hạn Qwen 3.5 9B) hoặc Bonsai (27B) thông qua LM Studio, nơi mỗi cuộc trò chuyện mặc định sẽ bị xóa sạch hoàn toàn khi đóng phiên. Khi thực sự cần lưu giữ ngữ cảnh dài hạn, tác giả chủ động kết nối mô hình cục bộ với kho ghi chú Obsidian (hoặc workspace AnythingLLM) qua trình kết nối hệ thống tệp để tự kiểm soát và chỉnh sửa dữ liệu bộ nhớ theo ý muốn.

### 5. Home Assistant hiện điều khiển đèn và điều hòa của tôi, còn công tắc tường chỉ để trang trí
- **Ngày ghi nhận:** 10/12/2026 · Nguồn tham chiếu: [daily.dev (XDA Developers)](https://daily.dev/posts/home-assistant-runs-my-lights-and-acs-now-and-the-wall-switches-are-just-decoration-tqah7aah3)

Bài viết chia sẻ cách tác giả hợp nhất hệ thống nhà thông minh vốn bị phân mảnh trên khoảng tám ứng dụng khác nhau (khóa cửa, đèn, quạt, máy lọc không khí, điều hòa) về một nền tảng duy nhất là Home Assistant. Để điều khiển hệ thống đèn, tác giả lắp đặt các rơ-le Wi-Fi Sonoff MiniR4 (khoảng 12 USD/chiếc, yêu cầu dây trung tính khi đấu sau công tắc) kết nối qua eWeLink rồi tích hợp vào Home Assistant, biến công tắc vật lý trên tường thành thành phần phụ. Đối với năm máy điều hòa LG, hệ thống sử dụng ThinQ Connect API kèm access token để điều khiển trực tiếp trong Home Assistant, gần như không cần mở lại ứng dụng LG ThinQ gốc.

## Phần 3 — Hacker News 24h: E-commerce / Thiết kế đồ hoạ / Video

Quét 1226 story trong 24h qua (Algolia) — 15 ứng viên đúng chủ đề.

### 1. [Design] Falsehoods programmers believe about fonts (2018) — 35 điểm · 31 bình luận
Bài tổng hợp dạng "falsehoods" nổi tiếng của Roel Noorman (nhà thiết kế chữ, @pixelambacht) điểm lại những giả định sai mà lập trình viên thường tin khi xử lý font: định dạng tệp, glyph, encoding trong `@font-face`, so khớp tên font… — cố tình không kèm giải thích để người đọc tự tra cứu, và loại trừ các nhầm lẫn thuần typography ngoài ngữ cảnh code. Bài cũ từ 2018 nhưng hôm nay lên lại thảo luận sôi nổi (31 comment) vì đụng đúng các lỗi kinh điển khi làm web font và text rendering.
- Bài gốc: [RoelN/Font-Falsehoods — GitHub](https://github.com/RoelN/Font-Falsehoods) · [HN](https://news.ycombinator.com/item?id=50889875)

### 2. [Video] Kling 4.5 Preview Can Make a 45-Second Video. Can It Hold a Scene Together? — 6 điểm · 0 bình luận
Tiêu đề HN đặt vấn đề về khả năng giữ mạch cảnh quay của Kling 4.5 khi thế hệ mới quảng bá sinh video **một mạch tới 45 giây**. Trang nguồn mô tả bộ ba chế độ Flash / Standard / Pro trong cùng một workspace, nhấn vào tính liên tục nhân vật và không gian 3D, bám prompt nhiều nhịp (multi-beat) và tốc độ render nhanh cho reel dọc lẫn phim quảng cáo. *Lưu ý: kling3.io là trang studio/giới thiệu sản phẩm (không phải review độc lập), nội dung thiên về marketing; chi tiết kỹ thuật chưa đối chiếu từ bài đánh giá độc lập nào.*
- Bài gốc: [kling3.io/kling-4-5](https://kling3.io/kling-4-5) · [HN](https://news.ycombinator.com/item?id=50894934)

### 3. [E-commerce] Helix: The internal tool powering our Shopify app's native migration — 1 điểm · 0 bình luận
Shopify Engineering kể chuyện đưa app Shopify (300+ màn hình) từ React Native về native Swift/Kotlin bằng **Helix** — bộ tool + skill chạy LLM theo cơ chế "checkpoint & gate": mỗi màn được chia thành lát cắt nhỏ, muốn qua gate phải có integration test do subagent sinh từ góc nhìn người dùng, visual review khớp app tham chiếu ("the reference *is* the spec"), hai vòng adversarial code review và kỹ sư duyệt. Điểm là 1 nhưng giá trị kỹ thuật cao — kinh nghiệm trực tiếp về guardrails cho autonomous migration ở quy mô lớn (Shop app từng rebuild+publish trong 12 weeks theo cùng hướng).
- Bài gốc: [shopify.engineering/helix](https://shopify.engineering/helix) · [HN](https://news.ycombinator.com/item?id=50884603)

*Đã loại khỏi danh sách: tin PR/đối ngoại ("Shopify CEO: Effective Altruism peddling 'modern religion of AI doom'") — không phải e-commerce kỹ thuật; 3 tin font "Sans AI" trùng chủ đề → chọn bài discussion lớn nhất.*

## Phần 4 — GitHub Trending Top 3 (đã lọc trùng 3 bản tin gần nhất)

Đã bỏ qua 1 repo top đầu vì trùng bản tin 3 ngày gần nhất: mksglu/context-mode

1. **[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)** — *Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.* — TypeScript · ⭐ 104,211 (+1,514 hôm nay) · [link](https://github.com/heygen-com/hyperframes)
2. **[abhinavxd/libredesk](https://github.com/abhinavxd/libredesk)** — *Open-source, self-hosted customer support desk in a single binary. A lightweight alternative to Intercom, Zendesk, Chatwoot.* — Go · ⭐ 4,969 (+768 hôm nay) · [link](https://github.com/abhinavxd/libredesk)
3. **[horizon-rust/horizon](https://github.com/horizon-rust/horizon)** — *Minecraft 26.3 rewritten in Rust.* — Rust · ⭐ 12,913 (+85 hôm nay) · [link](https://github.com/horizon-rust/horizon)

---
*Bản tin do Hermes Agent tổng hợp (AGY: Gemini 4 Hydrogen Medium cho Phần 1–2; HN Algolia API cho Phần 3; opencli github-trending cho Phần 4) — 15/12/2026 08:0x +07.*
