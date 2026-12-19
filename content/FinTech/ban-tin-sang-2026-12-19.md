# Bản tin sáng 2026-12-19

> Bản tin tổng hợp 4 phần: Tech/AI (AGY · Gemini 4 Hydrogen Medium), XDA trending (AGY), Hacker News theo chủ đề (Algolia scan 24h), GitHub trending (opencli, đã lọc trùng 3 ngày).

## Phần 1 — Tin Công nghệ & AI

**Tóm tắt ngày:** Tâm điểm công nghệ ngày 19/12/2026 xoay quanh làn sóng tối ưu hóa mô hình AI cho tác vụ đa phương thức thời gian thực và điều phối subagent (Gemini Helium, GPT-Live-1.2, Muse Glimmer 1.5), cùng bước tiến dùng AI tự viết kernel phần cứng và ngôn ngữ kiểm chứng hình thức (Rattle, OpenAI × Etched). Ở chiều ngược lại, rủi ro bảo mật chuỗi cung ứng CI/CD và áp lực từ AI đang buộc các tổ chức phải thay đổi mạnh mẽ, từ sự cố lộ khóa ký gói tại Redis đến quyết định đóng mã nguồn của CockroachDB.

---

#### 1. Google DeepMind ra mắt Gemini Helium: Tối ưu tốc độ, chi phí và năng lực subagent

Google DeepMind chính thức phát hành Gemini Helium, mô hình mới được thiết kế chuyên biệt cho các luồng công việc khối lượng lớn, tác vụ lập trình phức tạp và điều phối song song nhiều subagent. So với Gemini Hydrogen, Helium đạt mức điểm thông minh tương đương ở chế độ suy nghĩ mặc định nhưng giảm hơn 40% lượng output token, giúp hạ 20–30% chi phí lập trình trực tiếp và hoàn thành lượt xử lý nhanh gấp đôi ở mức suy nghĩ `xhigh`. Với mức giá $1,50/triệu input token và $7,50/triệu output token cùng cửa sổ ngữ cảnh 1 triệu token, Helium đạt 55 điểm trên Artificial Analysis Intelligence Index v5.1 và 86,8% trên GraphWalks (256k–1M token). Mô hình này cũng cải thiện mạnh độ kỷ luật của agent (giảm hơn một nửa hành động ngoài yêu cầu, giảm 40% số lần lập trình viên phải hủy hoặc hoàn tác) và đạt tỷ lệ tấn công prompt injection gián tiếp thành công chỉ 1,3% trên chuẩn Indirect Prompt Injection Benchmark 2.0.

- **Nguồn:** [Google Blog — Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)

---

#### 2. OpenAI giới thiệu GPT-Live-1.2 hỗ trợ video song công toàn phần (full-duplex)

OpenAI phát hành GPT-Live-1.2 làm mô hình giọng nói mặc định mới cho người dùng ChatGPT trả phí (cùng bản GPT-Live-1.2 Quip cho gói Free và Go) và mở rộng qua OpenAI API. Điểm đột phá cốt lõi của phiên bản này là kiến trúc full-duplex mở rộng sang video trực tiếp và chia sẻ màn hình trên iOS/Android, cho phép mô hình vừa nghe, vừa nói, vừa nhìn khung hình camera liên tục theo thời gian thực để phản hồi chủ động. Trong các bài đánh giá nội bộ, GPT-Live-1.2 dẫn đầu hoặc đồng hạng nhất ở 4/5 benchmark video và vượt qua mọi đối thủ ở 4/5 benchmark giọng nói, đồng thời xử lý tốt môi trường ồn ào và phân biệt nhiều người nói. Trên API, OpenAI bổ sung tham số điều chỉnh tốc độ phản hồi và mở rộng tổng cộng 40 giọng nói, hỗ trợ các ứng dụng thực tế từ chăm sóc khách hàng (Fin, HubSpot) đến hỗ trợ người khiếm thị (Be My Eyes).

- **Nguồn:** [OpenAI — Introducing GPT-Live-1.2 with full-duplex video](https://openai.com/index/introducing-gpt-live-1-2/)

---

#### 3. Meta AI phát hành Muse Glimmer 1.5: Mô hình mở 30B chạy cục bộ cho agent

Meta AI ra mắt Muse Glimmer 1.5, mô hình ngôn ngữ đa phương thức dạng dense với 30 tỷ tham số, được cấp phép trọng số mở theo giấy phép Apache 2.0. Mô hình này hướng tới việc chạy trực tiếp trên máy cá nhân (Mac tương thích hoặc PC có một GPU phổ thông) thông qua vLLM, llama.cpp hoặc ExecuTorch trên thiết bị biên. Muse Glimmer 1.5 tập trung vào năng lực agent chạy dài giờ nhờ khả năng gọi công cụ ổn định, duy trì trạng thái qua các lần khởi động lại, tự quản lý bộ nhớ và đọc hiểu nội dung hiển thị trên màn hình để thao tác ứng dụng. Đây là lựa chọn trọng lượng nhẹ nhưng tối ưu cao cho các quy trình agentic và lập trình cục bộ không phụ thuộc hạ tầng đám mây.

- **Nguồn:** [Meta AI — Introducing Muse Glimmer 1.5](https://dev.meta.ai/models/muse-glimmer)

---

#### 4. Anthropic công bố Rattle và phát hiện 3 lỗi trong parser đã được kiểm chứng

Anthropic vừa mở mã nguồn bản xem trước nghiên cứu của Rattle, ngôn ngữ lập trình hệ thống giống Rust có kiểu phụ thuộc (dependent types) và công cụ chứng minh AnTT, nhằm kiểm chứng hình thức (formal verification) phần mềm từ mã nguồn đến từng byte thực thi trên x86 Linux. Rattle nhắm tới tốc độ build debug nhanh hơn Rust 10 lần, có backend tối ưu O3 tự kiểm chứng và đi kèm cả mô hình bộ xử lý x86 hình thức chạy được nhân Linux lẫn phần mềm thực tế như GCC, Python hay nginx. Đáng chú ý, ngay sau khi ra mắt, nhà nghiên cứu độc lập tại Modulovalue đã phát hiện 3 lỗi cú pháp trong parser vốn đã được "chứng minh đúng" của Rattle (ví dụ thuộc tính gợi ý trước ký tự char làm hỏng nhánh `match`, hoặc tên trait trùng từ khóa hợp đồng `requires` gây lỗi). Phát hiện này minh họa giới hạn quan trọng của kiểm chứng hình thức: chứng minh toán học chỉ bảo đảm code khớp với đặc tả, chứ không bảo đảm đặc tả phản ánh đúng ý đồ của tác giả.

- **Nguồn:** [GitHub — anthropics/rattle](https://github.com/anthropics/rattle) | [Modulovalue — Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/)

---

#### 5. OpenAI hợp tác Etched dùng AI tự tối ưu kernel đạt 97% ngưỡng roofline trên chip lạ

OpenAI công bố kết quả hợp tác với hãng chip AI Etched, chứng minh các mô hình AI có thể tự viết và tối ưu phần mềm suy luận cho một kiến trúc phần cứng hoàn toàn chưa từng xuất hiện trong dữ liệu huấn luyện. Chỉ dựa trên tài liệu mô hình lập trình của Etched, mô hình của OpenAI đã tạo ra kernel Gated MLA cho Kimi-K3 chính xác về mặt số học và đạt 97% hiệu năng tối đa lý thuyết (roofline) chỉ trong 28 giờ — công việc thường mất nhiều tuần hoặc nhiều tháng của kỹ sư. Khi xuất phát từ mã nguồn vốn đã được chuyên gia và agent tối ưu sẵn, mô hình vẫn đẩy thông lượng prefill của Kimi-K3-2.8T lên thêm 14,2% trong 30 giờ (giữ độ tương đồng cosine trên 0,999) và tăng tốc độ decode của Kimi KDA thêm 21,25% ở mức concurrency 8. Kết quả này cho thấy khả năng tổng quát hóa của AI sang hạ tầng tính toán không đồng nhất, rút ngắn đáng kể thời gian đưa silicon AI thế hệ mới ra thị trường.

- **Nguồn:** [OpenAI — From better models to faster inference with Etched](https://openai.com/index/faster-inference-with-etched/)

---

#### 6. Redis xác nhận sự cố bảo mật GitHub: Tài khoản kỹ sư bị chiếm quyền, lộ khóa ký gói APT

Redis xác nhận kẻ tấn công đã chiếm quyền truy cập một dịch vụ bên thứ ba quản lý kết quả kiểm thử để đánh cắp token GitHub của hai kỹ sư Redis, từ đó đẩy 27 commit chứa workflow độc hại vào ít nhất 9 kho mã nguồn công khai (như RediSearch, RedisJSON, RedisTimeSeries) vào ngày 14/12. Các workflow này sử dụng biểu thức `${{ toJSON(secrets) }}` để xuất toàn bộ bí mật trong môi trường CI/CD, làm lộ dữ liệu sao lưu của 26 cơ sở dữ liệu khách hàng (tổng cộng 1,45 GB), thông tin xác thực AWS/GitHub App và đặt khóa riêng ký kho gói APT `packages.redis.io` vào vùng rủi ro. Redis đã vô hiệu hóa GitHub Actions trên 208 kho mã nguồn, xoay vòng toàn bộ khóa ký APT/RPM bằng khóa sinh trên AWS KMS (gây lỗi `NO_PUBKEY` tạm thời cho các pipeline chưa cập nhật) và khẳng định chưa phát hiện gói phần mềm hay container image nào bị chỉnh sửa. Sự cố này nối tiếp chuỗi tấn công nhắm vào bí mật CI/CD trong tháng 12 sau HashiCorp và `bex-co/bex`, cho thấy rủi ro khi tài khoản con người có quyền đẩy workflow trực tiếp vào môi trường chứa khóa ký phát hành.

- **Nguồn:** [KnoxCall Blog — Redis Confirms GitHub Breach: Hijacked Accounts Hit Signing Key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key)

---

#### 7. CockroachDB chuyển sang phát triển mã nguồn đóng vì lo ngại AI phân tích và sao chép mã

Cockroach Labs thông báo các phiên bản mới của cơ sở dữ liệu phân tán CockroachDB và engine lưu trữ Pebble sẽ được phát triển hoàn toàn trong kho mã nguồn riêng tư, ngừng công khai mã nguồn mới lên GitHub. Công ty giữ nguyên giấy phép CockroachDB Software License và vẫn duy trì kho cũ ở trạng thái chỉ-đọc, nhưng sẽ không nhận đóng góp mã từ cộng đồng đối với phần lõi nữa. Lý do chính được đưa ra là sự trỗi dậy của LLM đã thay đổi hoàn toàn bài toán an ninh và sở hữu trí tuệ: AI có thể quét, phân tích kiến trúc và tìm lỗ hổng trên mã nguồn công khai nhanh hơn tốc độ vá lỗi, đồng thời dễ dàng tái tạo chức năng tương đương gây xói mòn bản quyền. Động thái này phản ánh làn sóng doanh nghiệp hạ tầng thu hẹp mô hình "source-available" để tự vệ trước năng lực phân tích mã tự động ở quy mô lớn của AI.

- **Nguồn:** [Cockroach Labs Blog — CockroachDB Moves to Private Source Code Development](https://www.cockroachlabs.com/blog/source-code-protection/)

---

#### 8. Cơ quan thuế Anh (HMRC) bị hack 8,5 triệu hồ sơ người dân nhưng giấu kín suốt nhiều năm

Cơ quan bảo vệ dữ liệu Anh (ICO) vừa khiển trách Cơ quan Thuế và Hải quan Hoàng gia Anh (HMRC) vì để tin tặc khai thác lỗ hổng WebLogic cũ từ năm 2017 (`CVE-2017-10271`) đánh cắp tên, địa chỉ và lịch sử liên hệ tổng đài của 8,5 triệu người dân. Tài liệu điều tra cho thấy HMRC đã biết về lỗ hổng này từ tháng 3/2023 nhưng đánh giá rủi ro ở mức "chấp nhận được" vì dự định sớm di dời trung tâm dữ liệu; khi kế hoạch di dời bị trễ hạn, tin tặc đã xâm nhập và rút dữ liệu nhiều lần cho đến tháng 10/2023 mà HMRC không hề hay biết cho tới khi Trung tâm An ninh Mạng Quốc gia cảnh báo vào tháng 1/2024. Dù báo cáo nội bộ thừa nhận nạn nhân có nguy cơ bị lừa đảo (phishing) hoặc rao bán dữ liệu trên dark web, HMRC đến nay vẫn từ chối thông báo cho 8,5 triệu người bị ảnh hưởng với lý do dữ liệu "ít nhạy cảm" và tránh gây hoang mang.

- **Nguồn:** [The Record — British tax agency was hacked and never told 8.5 million people their data was stolen](https://therecord.media/british-tax-agency-hacked-and-never-told-victims)

---

#### Xu hướng đáng chú ý

- **Phân tầng mô hình AI cho hệ sinh thái Agent:** Thay vì chỉ chạy đua kích thước mô hình biên (frontier), các hãng lớn đang tách rõ lớp thực thi tốc độ cao/chi phí thấp cho subagent song song (Gemini Helium), lớp tương tác đa phương thức full-duplex thời gian thực (GPT-Live-1.2) và mô hình mở chạy cục bộ trên máy cá nhân (Muse Glimmer 1.5).
- **AI tự động hóa tầng hạ tầng thấp và bài toán độ tin cậy:** Việc AI của OpenAI tự tối ưu kernel trên chip Etched đạt 97% roofline cùng việc Anthropic ra mắt Rattle để kiểm chứng mã nguồn do LLM viết cho thấy trọng tâm đang dịch chuyển xuống tầng hệ thống — nhưng 3 lỗi trong parser Rattle cũng nhắc nhở rằng đặc tả con người viết vẫn là điểm nghẽn.
- **Tác động ngược của AI lên mô hình "mã nguồn mở/công khai":** Quyết định đóng mã nguồn của CockroachDB cho thấy năng lực đọc hiểu và tái tạo mã của LLM đang làm thay đổi căn bản tính toán kinh tế và an ninh của các công ty hạ tầng từng dựa vào mô hình source-available.
- **Điểm yếu chí mạng ở khâu vận hành bảo mật cơ bản và CI/CD:** Từ vụ Redis lộ khóa ký APT qua tài khoản kỹ sư bị chiếm quyền đến vụ HMRC bỏ qua bản vá WebLogic 6 năm tuổi, các sự cố nghiêm trọng nhất vẫn bắt nguồn từ quyền truy cập quá rộng trong pipeline build và sự chậm trễ xử lý nợ kỹ thuật hạ tầng.

## Phần 2 — 5 bài trending trên XDA Developers

> **Nguồn:** [xda-developers.com](https://www.xda-developers.com/) (truy cập qua RSS feed và Jina Reader `r.jina.ai` do kết nối trực tiếp từ máy chủ bị timeout). Nội dung từng bài đã được đọc đầy đủ từ bản trích xuất bài gốc.

---

### 1. Your 15-year-old AMD GPU just got a major Vulkan upgrade on Linux, thanks to Valve
- **Link:** https://www.xda-developers.com/your-15-year-old-amd-gpu-just-got-a-major-vulkan-upgrade-on-linux-thanks-to-valve/
- **Tóm tắt:**
  Nhà phát triển Timur Kristóf của Valve vừa đóng góp các bản vá vào Mesa nhằm cải thiện hỗ trợ Vulkan trên Linux cho các card đồ họa rời AMD GCN 1.0 ra mắt từ khoảng 15 năm trước (như một số mẫu Radeon HD 7000 và dòng R7/R9 200). Bản vá đầu tiên khắc phục tính năng Sparse Resources để bật mặc định, giúp chia nhỏ dữ liệu kết xuất trong VRAM thành từng phần cần thiết nhằm hỗ trợ các GPU có dung lượng VRAM hạn chế. Bản vá thứ hai chuyển lệnh `SURFACE_SYNC` từ Micro Engine (ME) lên Prefetch Parser (PFP), xử lý lỗi treo GPU trên compute queue Vulkan vốn từng khiến driver RADV phải tắt tính năng này (ví dụ trong *Tomb Raider* 2013 chạy qua Proton). Các cải tiến này dự kiến phát hành chính thức trong Mesa 27.0 vào tháng 2/2027, nhưng người dùng có thể trải nghiệm sớm qua gói `mesa-git` hoặc tự biên dịch từ kho mã nguồn Mesa.

---

### 2. My mobile local LLM does more than the one on my gaming PC, and I didn't have to set anything up
- **Link:** https://www.xda-developers.com/mobile-local-llm-does-more-than-the-one-on-gaming-pc/
- **Tóm tắt:**
  Tác giả Nolen Jonker chia sẻ trải nghiệm sử dụng **ternii**, một ứng dụng AI chạy cục bộ (local LLM) miễn phí từ Middletech trên iOS và Android, không cần đăng nhập tài khoản và hoạt động ngoại tuyến mặc định. Ứng dụng sử dụng các mô hình ternary (như PrismML Bonsai 1.7B/4B/8B hoặc Microsoft BitNet 2.4B), trong đó bản Bonsai 8B chỉ chiếm khoảng 2GB dung lượng và chạy mượt trên iPhone 16 có 8GB RAM. Khác với thiết lập trên PC vốn đòi hỏi tự cấu hình LM Studio, MCP server cho tìm kiếm web hay ứng dụng phụ để lưu trí nhớ, ternii tích hợp sẵn công tắc tìm kiếm web (chỉ gửi câu hỏi chứ không gửi toàn bộ lịch sử chat) và tính năng lưu ghi chú/bộ nhớ xuyên suốt các cuộc trò chuyện. Ngoài ra, ứng dụng còn có mục "Today" và "Routines" kết nối cục bộ với Lịch, Nhắc nhở, Danh bạ, Ảnh và Tệp tin trên máy để lên lịch trình và tự động hóa tác vụ hàng ngày.

---

### 3. I play my 3DS games on Android with Azahar, and they run better than on my old 3DS
- **Link:** https://www.xda-developers.com/azahar-nintendo-3ds-games-android/
- **Tóm tắt:**
  Bài viết giới thiệu **Azahar**, trình giả lập Nintendo 3DS mã nguồn mở trên Android (phát triển dựa trên nền tảng Citra và tích hợp các cải tiến từ Lime3DS), có thể tải từ Google Play Store hoặc GitHub. Để giải quyết đặc thù hai màn hình của 3DS, Azahar cho phép tùy chỉnh vị trí, kích thước từng màn hình trên giao diện điện thoại và chuyển đổi nhanh giữa hai màn hình khi chơi. Điểm nâng cấp lớn nhất so với máy 3DS gốc (vốn chỉ có độ phân giải ngang 400 pixel) là khả năng tăng độ phân giải kết xuất nội bộ lên mức 4K hoặc cao hơn, kèm thiết lập riêng cho từng tựa game và tốc độ khung hình ổn định trên điện thoại đời mới. Ngoài ra, trình giả lập còn hỗ trợ save states (lưu/tải trạng thái bất cứ lúc nào) và chế độ tăng tốc (turbo) rất tiện lợi cho các game nhập vai nhiều hội thoại.

---

### 4. I gave Claude Code, Google Antigravity, and ChatGPT Codex my childhood DOS platformer, and only one gave me a Steam-worthy remake
- **Link:** https://www.xda-developers.com/i-gave-claude-code-google-antigravity-and-chatgpt-codex-my-childhood-dos-platformer-and-only-one-gave-me-a-steam-worthy-remake/
- **Tóm tắt:**
  Tác giả Samarveer Singh thử thách ba tác nhân lập trình AI — Claude Code (Sonnet 5.5), Google Antigravity (Gemini 4 Hydrogen) và ChatGPT Codex (Luna 6) — cùng một prompt để làm lại tựa game MS-DOS kinh điển *Dangerous Dave* (1990) thành game 3D góc nhìn qua vai chạy trực tiếp trên trình duyệt với 20 màn chơi. ChatGPT Codex hoàn thành trong 2 phút nhưng cho kết quả tệ nhất khi không tạo được môi trường 3D, thiếu cấu trúc màn chơi và mã gian lận không hoạt động. Google Antigravity mất khoảng 12 phút và tạo ra bản làm lại rất trung thành với bản gốc từ thiết kế nhân vật, âm thanh, màn bí mật đến chi tiết dòng chữ *"Go thru the door"*. Tuy nhiên, Claude Code (mất 49 phút) giành chiến thắng nhờ giữ được chất bụi bặm thời DOS kết hợp đồ họa hiện đại, tái hiện chuẩn xác hành vi kẻ địch, cơ chế jetpack/súng bắn và cả đoạn cắt cảnh đi qua đường hầm giữa các màn chơi.

---

### 5. I measured my old mini PC's power draw, and running Home Assistant costs me about $21 a year
- **Link:** https://www.xda-developers.com/my-old-mini-pc-now-runs-local-home-assistant-and-media-services-and-it-costs-pennies-a-day-to-run/
- **Tóm tắt:**
  Tác giả Jasmine Mannan đo thực tế mức tiêu thụ điện của một chiếc mini PC cũ chạy Home Assistant và các dịch vụ media cục bộ liên tục 24/7 bằng ổ cắm đo điện năng trong suốt một tuần. Với mức công suất trung bình 13W (tổng khoảng 114 kWh/năm) và giá điện trung bình tại Mỹ là 18,6 cent/kWh, chi phí vận hành chỉ vào khoảng 21 USD mỗi năm (dưới 6 cent/ngày, chưa tính phí cố định và thuế). Bài viết cũng chia sẻ các mẹo tối ưu như bật ASPM/C-states để giảm điện năng nhàn rỗi, cô lập tài nguyên bằng Docker Compose hoặc Proxmox VE để tác vụ media không làm nghẽn hệ thống nhà thông minh, và cân nhắc giữa phát trực tiếp (direct play) với chuyển mã phần cứng (Quick Sync). Cuối cùng, tác giả khuyên nên tận dụng mini PC sẵn có thay vì mua phần cứng mới tiết kiệm điện hơn (như bo mạch ARM 1,7–3W), vì mức tiền điện tiết kiệm được hàng năm quá nhỏ so với chi phí đầu tư thiết bị mới.

## Phần 3 — Hacker News: E-commerce / Thiết kế đồ hoạ / Tạo video (24h qua)

Quét 1191 story trong 24h qua (Algolia) — 14 ứng viên đúng chủ đề, chọn 3 bài. Đã loại false positive/bài trống: các post chỉ khớp từ "SVG" (Tree of Life SVG, particlefps VR, xkcd poster — trivia/gag, không phải thiết kế đồ hoạ), Community Sans (trang JS canvas, không đọc được nội dung gốc), dcut.studio (landing page tool, không có bài viết).

### 1. [E-commerce] Show HN: 50-shop sample from a 58K-shop Etsy sales-growth panel
Repo của Etsy Pulse (Publicrecords Data, không liên kết với Etsy Inc.) phát hành miễn phí mẫu 50 shop từ bảng theo dõi tăng trưởng doanh số shop Etsy — snapshot ngày 17/12/2026, đo bằng cách đọc công khai số sales hiển thị trên từng shop hằng ngày. 50 shop trong mẫu đã cộng thêm tổng 597.532 đơn trong 28 ngày; dẫn đầu là Lamoriea (quà tặng phù dâu, UK) +39.074 đơn, WisconsinKrafts +33.061 đơn với mức tăng 112% so với doanh số lũy kế. Dữ liệu đầy đủ theo README gồm 30.346 shop (tiêu đề bài ghi 58K — chưa xác minh được con số này) với các cột `sales_last_28d`, `growth_28d_pct`, `sales_last_7d`, `active_listings`, `rating`, kèm script Python `load_sample.py` và trang duyệt theo niche. hữu ích cho ai bán POD/Etsy muốn soi đối thủ mới nổi lên theo tuần.
- **Score:** 1 điểm · 1 bình luận
- **Bài gốc:** [github.com/GeminiGeorge22/etsy-fast-growing-shops-dataset](https://github.com/GeminiGeorge22/etsy-fast-growing-shops-dataset) · [HN](https://news.ycombinator.com/item?id=50955695)

### 2. [Design] Good Rag: Typography details and meticulous typesetting
Good Rag là tool tự động chỉnh "rag" (lề phải lởm chởm của đoạn văn) — thay vì designer phải tay chỉnh tracking từng dòng hàng giờ trên vài trăm trang, Good Rag xét cả đoạn rồi cân chỉnh letterspacing (mặc định ±20/1000 em), word spacing (±20%) và điểm ngắt dòng mà không sửa một chữ nào. Điểm khác biệt: nó được thiết kế để coding agent dùng — cài "skill" từ `goodrag.design/agent.md`, agent chạy được trong Figma, InDesign hoặc directly trong browser (demo re-typeset trang Stripe Payments), đoạn văn tự balance lại mỗi khi đổi bề rộng màn hình. Bản browser package miễn phí cho cả mục đích thương mại theo license MIT, có chế độ line-by-line fine-tune và giới hạn spacing tự đặt. Bài mới tinh (đăng 00:03 hôm nay) nên điểm còn khiêm tốn.
- **Score:** 1 điểm · 0 bình luận
- **Bài gốc:** [goodrag.design](https://goodrag.design/) · [HN](https://news.ycombinator.com/item?id=50959387)

### 3. [Video] Seedance 2.6
ByteDance vừa đưa Seedance 2.6 lên OpenRouter (release theo trang model là 18/12/2026): model sinh video tạo clip 4–30 giây ở 720p/1080p/4K, kèm audio đồng bộ tự sinh, hỗ trợ text prompt, ảnh khung đầu/cuối, và tham khảo đa phương thức ảnh + video + audio; cũng edit và extend video có sẵn. Giá theo token video: $11.70/M token (~$0.2527/giây ở 720p, tới ~$1.011/giây ở 4K); hiện một provider duy nhất (Seed) host, latency end-to-end ~190 giây với tốc độ sinh ~1,5 giây video/phút xử lý — chậm nhưng cùng phân khấc các model video điện ảnh khác. Đáng chú ý với người làm content: chuỗi Seedance 2.x cộng thêm bản Flash/Mini/Fast cho thấy ByteDance đang phủ kín mọi mức giá trong cuộc đua AI video.
- **Score:** 3 điểm · 0 bình luận
- **Bài gốc:** [openrouter.ai/bytedance/seedance-2.6](https://openrouter.ai/bytedance/seedance-2.6) · [HN](https://news.ycombinator.com/item?id=50954833)

---

## Phần 4 — GitHub Trending Top 3 (chống lặp 3 ngày)

Đã bỏ qua 3 repo top đầu vì trùng bản tin 3 ngày gần nhất: mattpocock/skills, openai/plugins, google-gemini/gemini-skills.

1. **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** — "Cinematic launch films and motion design from code, directed by your coding agent." · Ngôn ngữ: TypeScript · Tổng sao: 4.030 · Hôm nay: +677 ⭐ (đứng #2 trending — repo mới nổi, chưa từng lên bản tin)
2. **[php/php-src](https://github.com/php/php-src)** — The PHP Interpreter · Ngôn ngữ: C · Tổng sao: 41.984 · Hôm nay: +24 ⭐ (đứng #4 trending)
3. **[commaai/openpilot](https://github.com/commaai/openpilot)** — openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars. · Ngôn ngữ: Python · Tổng sao: 65.842 · Hôm nay: +719 ⭐ (đứng #6 trending)
