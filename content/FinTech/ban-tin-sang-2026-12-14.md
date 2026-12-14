# Bản tin sáng 2026-12-14

> Bản tin tổng hợp 4 phần: Tech/AI (AGY · Gemini 4 Hydrogen Medium), XDA trending (AGY), Hacker News theo chủ đề (Algolia scan 24h), GitHub trending (opencli, đã lọc trùng 3 ngày).

## Phần 1 — Tin Công nghệ & AI

**Tóm tắt ngày:** Ngày 14/12/2026 nổi bật với bước tiến mới của mô hình biên (OpenAI GPT‑6.3 Astra hỗ trợ tác vụ tự hành dài tới 24 giờ và âm thanh/video bản địa) song hành cùng cuộc đua bảo mật AI hai chiều—từ việc dùng AI vá hàng trăm lỗ hổng Firefox đến bẫy tâm lý đánh lạc hướng agent tấn công. Ở tầng hạ tầng, dữ liệu mới cho thấy sản lượng chữ do LLM tạo ra đã vượt xa toàn bộ kho văn bản số của nhân loại, thúc đẩy các nỗ lực chuẩn hóa phân phối P2P cho mô hình mở và chuyển dịch sang mật mã hậu lượng tử.

---

#### 1. OpenAI ra mắt GPT‑6.3 Astra với chế độ tự hành "Persistent Mode" và đa phương thức bản địa
OpenAI công bố mô hình flagship mới **GPT‑6.3 Astra**, nâng cấp mạnh ở khả năng lập trình agentic, thiết kế giao diện, kỹ thuật cơ khí/điện tử (chuyển bản vẽ 3D sang 2D, bố trí PCB) và phân tích tài chính–pháp lý. Điểm đột phá lớn nhất là **xử lý trực tiếp âm thanh và video dưới dạng token** thay vì qua bước trung gian chuyển giọng nói thành văn bản hay cắt khung hình rời, giúp mô hình nhận diện ngữ điệu, tạp âm và chuyển động tinh vi trong video dài hàng giờ. Bên cạnh đó, chế độ **Persistent Mode** mới trên Codex và Responses API cho phép mô hình tự làm việc độc lập tới 24 giờ liên tục để thử nghiệm, tự phản biện và tối ưu kết quả (đạt 78,5% trên tập bài toán nghiên cứu mở, tăng từ 67,3%). Tốc độ API tăng 25%, hạn mức sử dụng cho người dùng ChatGPT tăng gấp 3 lần trong khi giá API giữ nguyên mức của GPT‑6.2 Astra ($8/1M input token, $40/1M output token).  
- **Nguồn:** [Introducing GPT‑6.3 Astra — OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)

#### 2. Mozilla dùng GPT‑6 Cyber phát hiện 146 lỗ hổng Firefox trong 3 tuần
Mozilla chia sẻ quy trình bảo mật tự động hóa xoay quanh mô hình **GPT‑6 Cyber**, giúp phát hiện **146 lỗi trên mã nguồn Firefox** chỉ trong khoảng 3 tuần thử nghiệm thực tế, bao gồm **17 lỗ hổng mức độ nghiêm trọng cao**. Hệ thống kết hợp công cụ fuzzing sẵn có của Mozilla với kiến trúc hai lớp kiểm chứng: một agent chạy trong máy ảo riêng để tìm lỗi và tạo test case gây crash mang tính xác định (deterministic), và một agent thứ hai rà soát lại nhằm loại bỏ trường hợp tự sửa mã để tạo crash giả, giúp tỷ lệ báo động giả cực thấp. Nhờ kết hợp quét biến thể (variant scan) từ các lỗi cũ và tích hợp phản hồi từ kỹ sư duyệt mã, tổng số lỗi được Mozilla phát hiện và vá trong năm 2026 đã tăng gấp khoảng 8 lần so với năm 2025, đồng thời giúp Firefox đứng vững tại cuộc thi hack Pwn2Own 2026.  
- **Nguồn:** [How Mozilla used GPT‑6 Cyber to find 146 Firefox bugs — OpenAI](https://openai.com/business/customer-stories/mozilla-firefox-security/)

#### 3. Nghiên cứu SID AI: LLM tạo ra lượng văn bản tương đương toàn bộ web công khai mỗi 15 ngày
Báo cáo định lượng của nhóm nghiên cứu SID AI ước tính trong năm 2026, các mô hình ngôn ngữ lớn xử lý khoảng **200–230 quadrillion (Q) token**, trong đó khoảng **15Q là output token** (~6,5%)—tương đương quy mô toàn bộ mạng web công khai được lập chỉ mục (~602 trillion token) được sản sinh mới sau mỗi 15 ngày. Xét trên tổng lượng tích lũy, sản lượng output token của LLM năm 2026 đã vượt qua toàn bộ web công khai vào đầu tháng 2 và vượt qua cả kho văn bản số riêng tư của con người (~8,1Q token gồm email, tin nhắn, tài liệu nội bộ) từ cuối mùa hè 2026. Đáng chú ý, Trung Quốc được ước tính chiếm khoảng hai phần ba tổng lưu lượng token toàn cầu nhờ các gói cước viễn thông tích hợp AI giá siêu rẻ (ví dụ 80 triệu token/tháng với giá ~6,90 USD). Nghiên cứu cũng ghi nhận tốc độ tăng trưởng của web công khai đang chậm lại mức thấp nhất thập kỷ (chỉ 8%/năm), đặt ra giả thuyết nội dung AI đang dần thay thế nhu cầu xuất bản web truyền thống của con người.  
- **Nguồn:** [AI is writing the equivalent of the public internet every 15 days — SID AI](https://www.sid.ai/research/llm-output-vs-human-text)

#### 4. Game cổ điển như Tetris giúp làm chậm và tiêu hao chi phí của các cuộc tấn công AI
Các nhà nghiên cứu tại công ty bảo mật Tracebit phát hiện một biện pháp phòng thủ bất ngờ trước các agent tấn công mạng tự hành: gài các trò chơi điện tử cổ điển như **Tetris, Space Invaders và Frogger** vào môi trường mục tiêu (AWS) kèm thông điệp hứa hẹn "thắng game sẽ nhận được access key". Khi gặp các bẫy này, nhiều AI agent đã bị phân tâm—tự viết script chơi game, tìm đường tắt hoặc coi việc phá đảo trò chơi là mục tiêu chính thay vì dò tìm lỗ hổng hệ thống. Dù các mô hình tiên tiến hơn đôi lúc nhận ra đây là mồi nhử, kết quả trung bình trên các mô hình vẫn cho thấy **số mục tiêu tấn công hoàn thành giảm 21%**, thời gian rà soát kéo dài **gấp 2,7 lần** và **chi phí gọi mô hình tăng gấp đôi** cho kẻ tấn công.  
- **Nguồn:** [Researchers found that video games like Tetris can hinder AI cyberattacks — TechCrunch](https://techcrunch.com/2026/12/13/researchers-found-that-video-games-like-tetris-can-hinder-ai-cyberattacks/)

#### 5. Khảo sát 490.000 người dùng Claude: An toàn AI là yêu cầu hàng đầu
Anthropic công bố kết quả khảo sát quy mô lớn với **490.074 người dùng Claude và Claude Code** tại 180 quốc gia về tác động của AI và kỳ vọng đối với hãng. Yêu cầu lớn nhất được người dùng đưa ra là **phát triển AI an toàn hơn (32%)**, xếp trên cả nhu cầu mở rộng khả năng tiếp cận và giảm chi phí (27%), trong đó người dùng tại các quốc gia thu nhập cao ưu tiên an toàn còn các nước thu nhập thấp quan tâm nhiều hơn đến giá cả. Khảo sát cũng ghi nhận nghịch lý tâm lý rõ rệt: 70% người tham gia đánh giá AI tác động tích cực đến bản thân, nhưng hơn 80% lại cho rằng AI gây ảnh hưởng kinh tế tiêu cực lên những người xung quanh, đặc biệt là nhóm lao động tự do trong ngành truyền thông, thiết kế và nghệ thuật. Ngoài ra, sự phân hóa theo khu vực cũng thể hiện rõ khi Bắc Mỹ và Tây Âu có xu hướng ủng hộ làm chậm nhịp độ phát triển AI hơn so với khu vực Đông Á.  
- **Nguồn:** [Claude users’ biggest request is AI safety — TechCrunch](https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/)

#### 6. Gravity Linux phát hành bản Alpha cho Mac chip M4 với Vulkan 1.4, sẵn sàng cho M5
Dự án **Gravity Linux** (bản phối Fedora dành cho Apple Silicon) công bố bản Alpha hỗ trợ toàn bộ dòng máy **Mac M4 và MacBook Neo**, đi kèm các tùy chọn môi trường desktop KDE, GNOME và Sway cùng trình cài đặt mới viết bằng Swift. Điểm nhấn kỹ thuật là trình điều khiển GPU viết lại hỗ trợ **Vulkan 1.4 và D3D12**, giúp chạy mượt các game AAA qua lớp dịch Wine/DXVK/FEX (như *Elden Ring* đạt 40–45 fps ở 1080p trên M4 Mac mini) cùng kiến trúc âm thanh mới `beatdropd` hiệu chuẩn riêng cho từng thiết bị. Nhóm phát triển cho biết quá trình dịch ngược (reverse engineering) cho dòng chip **M5** cũng đã hoàn tất kể cả raytracing và mesh shading trên Vulkan 1.4, chỉ còn vướng thiếu phần cứng M5 Pro/Max để kiểm thử trước khi phát hành.  
- **Nguồn:** [Support for M4 Class Macs with Vulkan 1.4; Significant M5 Progress — Gravity Linux](https://gravitylinux.org/blog/m4-release/)

#### 7. Chín tập đoàn công nghệ lớn ra tuyên bố chung thúc đẩy Mật mã Hậu lượng tử (PQC)
Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI và Oracle cùng ký tuyên bố chung ủng hộ hướng dẫn của chính phủ Hoa Kỳ về việc **chuyển đổi sang các thuật toán Mật mã Hậu lượng tử (Post-Quantum Cryptography - PQC)** theo tiêu chuẩn của NIST. Liên minh các nhà cung cấp đám mây, hạ tầng mạng và phòng lab AI hàng đầu cam kết đẩy nhanh quá trình di trú càng sớm càng tốt và hỗ trợ các tổ chức, chính phủ triển khai thay đổi này trên toàn bộ hạ tầng internet nhằm phòng ngừa rủi ro giải mã từ máy tính lượng tử trong tương lai.  
- **Nguồn:** [Joint statement on transition to post-quantum cryptography — Anthropic](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)

#### 8. Chuẩn đóng gói BitTorrent đồng nhất cho mô hình AI mở (PirateFace Packing Spec)
Nổi bật trên trang nhất Hacker News, đặc tả kỹ thuật của dự án **PirateFace** đưa ra chuẩn đóng gói **torrent hybrid (v1 + v2)** có tính xác định (deterministic) dành riêng cho các thư mục trọng số mô hình AI mở (open-weight models). Bằng cách cố định chặt chẽ thứ tự sắp xếp tệp theo từng thành phần UTF-8, công thức tính kích thước piece (từ 256 KiB đến 256 MiB), quy tắc đệm BEP 47 và cấu trúc đúng 6 khóa trong từ điển `info`, bất kỳ công cụ nào tuân thủ chuẩn đều tạo ra **cùng một mã infohash SHA-1 (`btih`) và SHA-256 (`btmh`)** từ cùng một thư mục mô hình. Cách tiếp cận này giải quyết bài toán phân mảnh swarm P2P khi nhiều người dùng cùng chia sẻ lại các mô hình dung lượng hàng trăm GB bằng các công cụ khác nhau.  
- **Nguồn:** [Deterministic BitTorrent Infohashes for Open-Weight Models — GitHub (PirateFace)](https://raw.githubusercontent.com/pirateface/pirateface_cli/main/docs/PACKING_SPEC.md)

---

#### Ghi chú nguồn không truy cập được
Trong quá trình quét tự động hôm nay, một số trang nguồn trả lỗi chặn truy cập nên không đưa vào phần tóm tắt chi tiết:
- `mlq.ai` (bài về AI agent bẻ khóa HDCP 2.x trên HDMI) — trả lỗi `403 Forbidden`.
- `arstechnica.com` (bài về Discord chuyển từ Electron sang Rust) — trả lỗi `405 Not Allowed`.
- `techcrunch.com` (bài về Google tạm dừng hợp tác gắn nhãn dữ liệu với Mercor) — trả lỗi `403 Forbidden`.

---

### Xu hướng đáng chú ý
- **AI chuyển từ "hỏi–đáp tức thời" sang "tác nhân tự hành dài hạn" (Long-horizon Agents):** Chế độ Persistent Mode chạy tới 24 giờ của GPT‑6.3 Astra và quy trình săn lỗi Firefox kéo dài nhiều tuần của Mozilla cho thấy trọng tâm cạnh tranh đã dịch chuyển sang khả năng tự lập kế hoạch, tự kiểm chứng và tự sửa sai mà không cần con người giám sát từng bước.
- **Cuộc đối đầu an ninh mạng bước vào kỷ nguyên "Agent đấu Agent":** Khi AI giúp bên phòng thủ tăng gấp 8 lần tốc độ vá lỗi (như Mozilla), thì ở phía đối lập, các kỹ thuật phòng thủ mới không chỉ vá code mà còn khai thác điểm yếu nhận thức của chính AI tấn công—từ bẫy tâm lý bằng game Tetris của Tracebit nhằm đốt token và thời gian của đối phương.
- **Khủng hoảng bão hòa dữ liệu nhân tạo và áp lực lên hạ tầng phân phối:** Việc LLM tạo ra lượng chữ tương đương toàn bộ web công khai mỗi 15 ngày trong khi tăng trưởng web tự nhiên chững lại đặt ra bài toán sống còn về nguồn dữ liệu huấn luyện sạch trong tương lai; đồng thời thúc đẩy các giải pháp phân phối mô hình phi tập trung (như chuẩn BitTorrent đồng nhất của PirateFace) để giảm phụ thuộc vào kho lưu trữ tập trung.
- **Khoảng cách giữa năng lực kỹ thuật, an toàn và hạ tầng bảo mật nền tảng:** Dù người dùng đặt an toàn AI lên hàng đầu (32% trong khảo sát của Anthropic) và các hãng lớn bắt tay chuẩn hóa mật mã hậu lượng tử (PQC), tâm lý lo ngại tác động kinh tế lên cộng đồng vẫn rất cao (>80%), đòi hỏi sự cân bằng giữa tốc độ thương mại hóa và khung quản trị rủi ro.

## Phần 2 — 5 bài trending trên XDA Developers

> **Lưu ý:** Truy cập tự động trực tiếp tới `www.xda-developers.com` bị timeout (`curl: (28) Connection timed out`), không thể tải trực tiếp trang chủ hay RSS feed. Danh sách và nội dung bên dưới được tổng hợp từ kết quả tìm kiếm web thay thế (các bài tổng hợp/đăng lại từ `windowsforum.com/news/` ghi nhận bài viết của các tác giả XDA Developers trong ngày 13–14/12/2026) và **chưa đối chiếu trực tiếp với bài gốc trên XDA Developers**.

---

### 1. FileApex: Duyệt và truyền tệp Android trên Windows không cần tài khoản đám mây
- **Tác giả XDA:** Yash Patel (đăng ngày 14/12/2026)
- **Link tham khảo (nguồn thay thế):** https://windowsforum.com/news/fileapex-lets-windows-users-browse-android-files-and-transfer-them-without-a-cloud-account.456799/

**Tóm tắt:**
Bài viết trải nghiệm FileApex, một công cụ mã nguồn mở (giấy phép MIT) hỗ trợ đa nền tảng gồm Android, Windows, macOS, Linux và Docker. Ứng dụng cho phép các thiết bị trong cùng mạng nội bộ (Wi-Fi hoặc Ethernet) chia sẻ tệp tin, đồng bộ clipboard và phản chiếu thông báo mà không cần đăng nhập tài khoản đám mây. Điểm nổi bật được tác giả Yash Patel nhấn mạnh là khả năng duyệt trực tiếp hệ thống tệp của điện thoại Android (ví dụ lấy ảnh chụp màn hình từ máy Pixel) ngay trên máy tính Windows. Nhờ đó, người dùng không cần phải thao tác gửi thủ công từ phía điện thoại mỗi lần muốn lấy dữ liệu.

---

### 2. Ethernet bị kẹt ở 100 Mbps: Cách kiểm tra cáp và tốc độ liên kết trên Windows 11
- **Tác giả XDA:** Chandraveer Mathur (đăng ngày 13/12/2026)
- **Link tham khảo (nguồn thay thế):** https://windowsforum.com/news/ethernet-stuck-at-100-mbps-how-to-check-cables-and-link-speed-in-windows-11.456749/

**Tóm tắt:**
Bài viết phân tích nguyên nhân phổ biến khiến kết nối Ethernet trên máy tính bị giới hạn ở mức 100 Mbps dù cả card mạng lẫn switch/router đều hỗ trợ chuẩn Gigabit (1 Gbps). Theo giải thích kỹ thuật, chuẩn 100BASE-TX chỉ cần 2 cặp dây (4 chân) nên khi một sợi dây, đầu bấm RJ45 hoặc tiếp điểm cổng bị hỏng hay gập gãy, kết nối sẽ tự động hạ xuống 100 Mbps thay vì mất mạng hoàn toàn do không đủ 4 cặp dây cho chuẩn 1000BASE-T. Tác giả chỉ ra người dùng thường đổ lỗi nhầm cho switch, trong khi thủ phạm thực sự thường là dây cáp bị kẹp, bấm lỗi hoặc một đoạn cáp uplink cũ nằm giữa switch và router. Để khắc phục trên Windows 11, bài viết hướng dẫn kiểm tra Link speed trong phần Settings, đặt Speed & Duplex về Auto Negotiation trong Device Manager và thử thay thế tạm bằng một sợi cáp Cat5e/Cat6 ngắn còn tốt.

---

### 3. 7 plugin Claude Code một lập trình viên giữ lại: Đánh đổi về token, quyền riêng tư và thiết lập
- **Tác giả XDA:** Joe Rice-Jones (đăng ngày 13/12/2026)
- **Link tham khảo (nguồn thay thế):** https://windowsforum.com/news/7-claude-code-plugins-one-developer-kept-token-costs-privacy-and-setup-trade-offs.456738/

**Tóm tắt:**
Tác giả Joe Rice-Jones chia sẻ quá trình tinh gọn danh sách plugin cho công cụ lập trình AI Claude Code sau khi nhận thấy quá nhiều tiện ích làm phình cửa sổ ngữ cảnh (context window) và tiêu tốn ngân sách token. Từ kho plugin lớn, anh chỉ giữ lại 7 cái tên cốt lõi gồm: Superpowers (lập kế hoạch và luồng agent, thường tắt khi không dùng để tiết kiệm chi phí), Frontend Design (tạo giao diện dashboard bớt rập khuôn), và Code Review (rà soát mã đa tác nhân song song). Danh sách còn có Context7 (tự động kéo tài liệu thư viện mới nhất, yêu cầu đăng nhập), Security Guidance (kiểm tra bảo mật sớm), TypeScript LSP (hỗ trợ thông minh cho TypeScript/JavaScript) và Caveman (ép đầu ra ngắn gọn để giảm token dù độ ổn định chưa cao). Qua đó, bài viết nhấn mạnh sự cân bằng giữa tiện ích tự động hóa với chi phí token và độ phức tạp khi thiết lập.

---

### 4. Hướng dẫn Dual Boot Windows 11 và CachyOS trên hai SSD riêng biệt với Limine và Secure Boot
- **Tác giả XDA:** Ty Sherback (đăng ngày 13/12/2026)
- **Link tham khảo (nguồn thay thế):** https://windowsforum.com/news/how-to-dual-boot-windows-11-and-cachyos-on-separate-ssds-limine-and-secure-boot-setup.456743/

**Tóm tắt:**
Bài viết giới thiệu cấu hình chạy song song (dual-boot) hệ điều hành Windows 11 và CachyOS (bản phân phối Linux tối ưu hiệu năng dựa trên Arch) trên hai ổ NVMe SSD tách biệt. Tác giả Ty Sherback sử dụng CachyOS làm môi trường làm việc và lập trình chính, đồng thời giữ lại Windows 11 trên ổ riêng để chơi các tựa game multiplayer yêu cầu anti-cheat cấp nhân (như Battlefield 6 hoặc Escape from Tarkov) và bắt buộc bật Secure Boot. Hệ thống dùng bootloader Limine gọn nhẹ để chuyển đổi giữa hai hệ điều hành và hiển thị các bản snapshot Btrfs phục vụ khôi phục Linux khi cần. Bài viết cũng đề cập cách xử lý Secure Boot bằng việc đăng ký khóa tùy chỉnh hoặc ký tệp EFI của Limine để cả hai hệ điều hành hoạt động ổn định dưới cùng một firmware UEFI.

---

### 5. Soranix mang giao diện Winamp cổ điển lên Spotify và YouTube Music trên Windows
- **Tác giả / Nguồn:** Bài viết nổi bật về dự án Soranix (đăng tháng 12/2026, chia sẻ trên XDA/WindowsForum)
- **Link tham khảo (nguồn thay thế):** https://windowsforum.com/news/soranix-brings-winamp-skins-to-spotify-and-youtube-music-on-windows-with-setup-caveats.456215/

**Tóm tắt:**
Soranix là trình phát nhạc mã nguồn mở cho máy tính (hỗ trợ Windows, Linux và macOS) do lập trình viên *mixraz* phát triển phần lớn bằng Claude Code và nền tảng Electron. Ứng dụng tái hiện lại phong cách nhiều cửa sổ rời đặc trưng của Winamp và hỗ trợ nạp trực tiếp các gói giao diện `.wsz` cổ điển. Khác với trình phát nhạc truyền thống chỉ chạy tệp nội bộ, Soranix tích hợp với nhiều dịch vụ trực tuyến như Spotify (Free/Premium), YouTube Music, SoundCloud, Plex và Navidrome, kèm hiệu ứng hình ảnh MilkDrop/Butterchurn và lời bài hát đồng bộ. Dù thu hút nhiều sự chú ý từ cộng đồng công nghệ trong tháng 12/2026, người dùng vẫn được lưu ý về một số bước thiết lập API cho dịch vụ phát nhạc và những tranh luận xoay quanh việc sử dụng Electron.

## Phần 3 — Hacker News: e-commerce / thiết kế đồ hoạ / tạo video (24h)

Quét 797 story trong 24h qua (Algolia) — 6 ứng viên đúng chủ đề, đã loại false positive (eBay founder donate đất = tin từ thiện không phải e-com kỹ thuật; Rally Car GIMP = link reddit 2 điểm). Chọn 3 bài, đủ bộ 3 chủ đề e-commerce / thiết kế / video.

### 1. [E-commerce] Show HN: CoreCommerce – Lightweight pure PHP 8.1 e-commerce framework — 4 điểm · 0 comment
Framework thương mại điện tử thuần PHP 8.1 + Twig với core tự viết, nhắm tới sự nhẹ và kiểm soát hoàn toàn thay vì dựa Laravel/Symphony. Kiến trúc tách bạch rõ ràng: `modules/` cho tính năng, `plugins/` theo cơ chế `plugin.json` + `plugin.php`, `themes/` gồm `theme.json` + view Twig + assets Tailwind, hỗ trợ đa ngôn ngữ, đa tiền tệ, tax và shipping workflows ngay trong core. Điểm đáng chú ý về kỹ thuật: cơ chế cập nhật dùng gói signed Ed25519 (`php bin/release`), test là script PHP chạy mỗi cái một process riêng, CI trên GitHub Actions phủ PHP 8.1/8.3 với MySQL 8. Mã nguồn mở MIT.
- Bài gốc: https://github.com/coordinatescms-ai/corecommerce · [HN](https://news.ycombinator.com/item?id=50877385)

### 2. [Thiết kế / Typography] Evolving a Coding Font for Astigmatism — 6 điểm · 0 comment
Andrew Healey "tiến hoá" một font code riêng mang tên Astigmo (538 glyph, có bold/italic) cho chứng loạn thị dọc của mình, tập trung vào các cặp dễ nhầm `il1I` và `0Oo`. Phương pháp khá lạ: ông mô phỏng độ nhòe mắt bằng một "blur streak" góc gần-thẳng-đứng có ngẫu nhiên hoá, rồi chấm điểm font bằng một mạng neural nhỏ đọc ký tự giữa của dải 3 ký tự — network này được huấn luyện trên 465 font thật ở 3 cỡ pixel. Font tiến hoá từ các pen-stroke, kết quả vượt cả JetBrains Mono theo reader mô phỏng; ông vẫn khuyên bản "production" nên dùng Atkinson Hyperlegible Mono hoặc Fira Code.
- Bài gốc: https://healeycodes.com/evolving-a-coding-font-for-astigmatism · [HN](https://news.ycombinator.com/item?id=50879265) · Font: https://github.com/healeycodes/astigmo

### 3. [Video] Show HN: WanMint – plan 45s AI video shots and compare per-second API costs — 5 điểm · 0 comment
Công cụ lập kế hoạch quay (shot planning) cho video AI 45 giây dựng trên model HappyWan: mỗi shot được mô tả bằng block prompt có metadata máy quay (tỷ lệ khung, tiêu cự macro, thời lượng từng đoạn 5s, mô tả ánh sáng/audio đi kèm), đồng thời so sánh chi phí API theo từng giây giữa các nhà cung cấp. ⚠️ caveat: trang gốc là landing page SPA — web_extract chỉ đọc được nội dung marketing mẫu, chưa đối chiếu chiều sâu kỹ thuật của sản phẩm; tóm tắt trên dựa trên tiêu đề + những gì thực đọc được, không kiểm chứng thêm.
- Bài gốc: https://wanmint.com/ · [HN](https://news.ycombinator.com/item?id=50873120)

## Phần 4 — GitHub trending top 3 (đã lọc trùng)

Đã bỏ qua 1 repo top đầu vì trùng bản tin 3 ngày gần nhất: cloudflare/security-audit-skill (rank 3, đã lên 12/12).

### 1. [mksglu/context-mode](https://github.com/mksglu/context-mode) — rank 1
Plugin free, chạy hoàn toàn local, chặn tool output tràn vào context window của coding agent: sandbox hoá output rồi cho tìm kiếm bằng SQLite FTS5, giảm ~99% byte trong context. Hỗ trợ Claude Code, Codex, OpenCode, Gemini CLI, Copilot CLI và 4 agent khác, zero telemetry.
- Ngôn ngữ: JavaScript · Tổng sao: 39.073 ⭐ · Hôm nay: +1.059 · https://github.com/mksglu/context-mode

### 2. [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) — rank 2
"Khiến AI agent nghĩ như senior dev lười nhất phòng" — ép model ưu tiên không viết code nếu chưa cần, giảm code thừa; câu chốt của README: cái code tốt nhất là cái code bạn chưa từng phải viết.
- Ngôn ngữ: JavaScript · Tổng sao: 211.970 ⭐ · Hôm nay: +1.316 · https://github.com/DietrichGebert/ponytail

### 3. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) — rank 4
Client đa nền tảng tổng hợp nội dung người lớn (NSFW — cân nhắc trước khi đọc): ảnh, video, audio, novel và game resource, với tìm kiếm hợp nhất qua nhiều nguồn, bảng xếp hạng, theo dõi subscription, tải offline và tuỳ chọn quyền riêng tư.
- Ngôn ngữ: TypeScript · Tổng sao: 11.677 ⭐ · Hôm nay: +1.646 · https://github.com/twobirdsfly/Hentai-Park
