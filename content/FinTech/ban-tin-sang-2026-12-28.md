# Bản tin sáng 2026-12-28

> Bản tin tổng hợp 4 phần: Tech/AI (AGY · Gemini 4 Hydrogen Medium), XDA trending (AGY), Hacker News theo chủ đề (Algolia scan 24h), GitHub trending (opencli, đã lọc trùng 3 ngày).

## Phần 1 — Tin Công nghệ & AI

> **Tóm tắt ngày:** Bức tranh công nghệ ngày 28/12/2026 nổi bật với làn sóng siết chặt rào cản mật mã trên các mô hình AI, căng thẳng địa chính trị quanh dự luật kiểm soát xuất khẩu chip sang Trung Quốc, và áp lực hạ tầng khi chip AI của Nvidia đã chiếm tới 6–9% công suất quang khắc EUV toàn cầu. Song song đó, cộng đồng bảo mật và kỹ thuật hệ thống ghi nhận bước tiến mới trong tấn công va chạm SHA-512, chiến dịch hack crypto dùng AI của Triều Tiên, thuật toán parse JSON trên GPU và bản tiến độ Linux 7.4 của Asahi Linux.

*(Lưu ý minh bạch: Bài **AI debt insurance cost surges to record level** trên Financial Times xuất hiện trên Hacker News nhưng trả về lỗi `HTTP 403 Forbidden` khi truy cập trực tiếp, nên không đưa vào danh sách tóm tắt chi tiết để đảm bảo không suy diễn nội dung.)*

---


### 1. Google bổ sung rào cản ngăn Gemini làm suy yếu mật mã
- **Nguồn:** [TechCrunch](https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/) (27/12/2026)

Google thông báo đang cập nhật chính sách AI tạo sinh và trực tiếp bổ sung các rào cản kỹ thuật vào các mô hình Gemini mới nhất — bắt đầu từ dòng **Carbon** và **Neon** — để ngăn chặn việc sử dụng mô hình nhằm phá vỡ các hệ mật mã phổ biến. Động thái này diễn ra sau tuyên bố chung hồi đầu tháng của NSA cùng 9 ông lớn công nghệ (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, Oracle) về việc đẩy nhanh chuyển dịch sang mật mã hậu lượng tử, xuất phát từ các nghiên cứu nội bộ của Anthropic và OpenAI chỉ ra điểm yếu lý thuyết trong một số cơ chế mã hóa internet. Cụ thể, các guardrails mới cấm Gemini hỗ trợ bẻ khóa các sơ đồ mật mã thông dụng, làm suy yếu giả định độ khó (hardness assumptions) hoặc thu hẹp khoảng cách giữa các lớp độ phức tạp tính toán gây ảnh hưởng tới mật mã học. Google khẳng định thay đổi này chỉ tác động tới một số ít yêu cầu đặc thù và vẫn cho phép lập trình viên chuyển đổi mã nguồn sang mật mã hậu lượng tử hay dùng thư viện bảo mật bình thường, dù thừa nhận có thể xuất hiện một số trường hợp từ chối nhầm (false positives) đang được tinh chỉnh dần.

---

### 2. Ông Trump cảnh báo dự luật kiểm soát xuất khẩu chip khiến kịch bản tấn công Đài Loan trở nên "không thể tránh khỏi"
- **Nguồn:** [TechCrunch](https://techcrunch.com/2026/12/27/trump-warns-republicans-that-chip-export-bill-would-make-attack-on-taiwan-inevitable/) (27/12/2026)

Theo báo cáo từ Axios được TechCrunch dẫn lại, một thông điệp gửi thay mặt Tổng thống Donald Trump tới các nghị sĩ Cộng hòa trong dịp lễ đã cảnh báo rằng dự luật kiểm soát xuất khẩu chip mới "có thể dẫn tới Thế chiến III theo đúng nghĩa đen". Thông điệp này đảo ngược hoàn toàn giọng điệu so với phát biểu hôm thứ Năm của ông Trump khi ông từng nói sẽ ký ban hành dự luật, ngay sau đó Trung Quốc tuyên bố sẽ có "biện pháp đáp trả kiên quyết". Trong thư, ông Trump cho rằng quan hệ Mỹ – Trung đã chuyển từ trạng thái hòa bình sang "tình thế chiến tranh chỉ trong vài phút", đồng thời nhận định hành động này khiến một cuộc tấn công vào Đài Loan trở nên "không thể tránh khỏi". Trước đó, cả Hạ viện và Thượng viện Mỹ đều đã thông qua dự luật kiểm soát xuất khẩu chip AI tiên tiến với số phiếu nhất trí tuyệt đối trong bối cảnh bê bối liên quan đến Jensen Huang (Nvidia), và dự luật sẽ tự động thành luật nếu ông Trump không phủ quyết trước cuối năm.

---

### 3. Chip AI của Nvidia đang tiêu tốn 6–9% công suất quang khắc EUV toàn cầu, tăng mạnh từ mức 1% năm 2023
- **Nguồn:** [Epoch AI](https://epoch.ai/data-insights/nvidia-euv-capacity-share) (cập nhật 12/2026, top 5 Hacker News)

Nghiên cứu định lượng mới của Epoch AI ước tính việc sản xuất các dòng chip AI chủ lực của Nvidia đã sử dụng 6–9% tổng công suất máy quang khắc cực tím (EUV) của ASML trên toàn thế giới trong năm 2026 (tương đương khoảng 12,6 triệu lượt phơi sáng wafer, tăng vọt từ 0,73 triệu lượt năm 2023) và dự báo đạt 6,3–11,0% trong nửa đầu năm 2027. Điểm đáng chú ý là khoảng 60% mức tăng trưởng này đến từ bộ nhớ băng thông cao (HBM), do các thế hệ chip mới như B200, B300 và Rubin mang dung lượng bộ nhớ lớn hơn (từ 80 GB lên 288 GB) và HBM3E/HBM4 của SK hynix, Samsung ngày càng dùng nhiều lớp EUV (4–7 lớp). Trong khi đó, tỷ trọng sử dụng EUV của Micron thấp hơn hẳn vì hãng này vẫn gia công HBM hoàn toàn bằng quang khắc DUV, khiến lựa chọn nhà cung cấp bộ nhớ tác động trực tiếp đến mức tiêu thụ EUV của từng GPU (ví dụ một chip B300 dùng bộ nhớ Samsung cần 2,21 lượt phơi sáng EUV so với 0,63 lượt nếu dùng Micron). Dù tốc độ tăng trưởng lượt phơi sáng của Nvidia đã chậm lại từ 4,6× (2024) xuống 72% (2026), con số này vẫn vượt xa tốc độ mở rộng công suất EUV toàn cầu (chỉ tăng 24–25% trong năm 2026).

---

### 4. Tấn công va chạm thực tế đầu tiên vào SHA-512 rút gọn 37 và 38 bước
- **Nguồn:** [Cryptology ePrint Archive — Paper 2026/3595](https://eprint.iacr.org/2026/3595) (công bố 25/12/2026, top 4 Hacker News)

Hai nhà nghiên cứu Sitong Yuan và Hongbo Yu (Đại học Thanh Hoa) công bố các cuộc tấn công va chạm (collision attack) thực tế đầu tiên với giá trị khởi tạo chuẩn (standard-IV) cho hàm băm SHA-512 rút gọn ở mức 37 và 38 bước, đồng thời cải thiện tấn công lý thuyết ở mức 39 bước (hàm SHA-512 đầy đủ dùng 80 bước). Trước đây, các va chạm thực tế chỉ dừng ở 36 bước, còn mức 37 và 38 bước đòi hỏi độ phức tạp lý thuyết lần lượt là $2^{75.2}$ và $2^{99.0}$ phép nén. Bằng cách thiết kế cấu trúc sai phân thông điệp mới kết hợp tìm kiếm đặc trưng qua bộ giải SAT và các kỹ thuật lọc sớm / đối khớp bitmap theo cửa sổ cache, nhóm tác giả đã hạ độ phức tạp xuống còn $2^{52.39}$ phép nén (99,29 MiB RAM) cho 37 bước và $2^{53.58}$ phép nén (7,06 GiB RAM) cho 38 bước, kèm các cặp thông điệp va chạm cụ thể làm bằng chứng. Ở mức 39 bước, phương pháp ghim hai từ ($W_{16}, W_{17}$) sang 64-bit giúp giảm độ phức tạp xuống $2^{93.01}$ phép nén, cung cấp thước đo chính xác hơn về biên độ an toàn còn lại của chuẩn NIST SHA-2.

---

### 5. Chiến dịch hack crypto "FaceStealer" của Triều Tiên tận dụng Gemini, Claude, ChatGPT và Grok
- **Nguồn:** [TechCrunch](https://techcrunch.com/2026/12/26/north-korean-crypto-hacks-are-reportedly-powered-by-ai-and-social-engineering/) (26/12/2026)

Theo điều tra của The Wall Street Journal được TechCrunch tổng hợp, trước vụ tấn công 6,3 tỷ USD khiến Binance phải tạm dừng rút tiền vào mùa thu, tin tặc Triều Tiên đã xâm nhập máy tính của ít nhất 5 nhân viên sàn giao dịch này. Dữ liệu máy chủ thu được từ chiến dịch mà FBI đặt tên là "FaceStealer" cho thấy thông tin của hơn 1.400 nạn nhân đã bị đánh cắp, gây thiệt hại trên 400 triệu USD tiền mã hóa. Điểm mới đáng lo ngại là tin tặc đã sử dụng hàng loạt công cụ AI thương mại của Mỹ — bao gồm Google Gemini, Anthropic Claude, OpenAI ChatGPT và xAI Grok — ở "hầu như mọi công đoạn" của chuỗi tấn công, kết hợp chặt chẽ với kỹ nghệ xã hội (social engineering). Cụ thể, nạn nhân bị dụ tham gia cuộc gọi video giả mạo khiến máy tính bị cài mã độc và khuôn mặt bị ghi hình lại, sau đó hình ảnh này tiếp tục được dùng để giả danh lừa chính các mối liên hệ của nạn nhân trong các cuộc gọi tiếp theo.

---

### 6. Tranh luận gay gắt quanh việc các lab AI lớn "rút thang" bằng rào cản an toàn
- **Nguồn:** [Josh Strange](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) (27/12/2026, #1 Hacker News với 975 điểm)

Bài viết đứng đầu Hacker News phản ánh làn sóng bất bình trong cộng đồng kỹ sư trước việc các phòng lab AI tiên phong như OpenAI và Anthropic ngày càng siết chặt giới hạn sử dụng mô hình dưới danh nghĩa "an toàn". Tác giả chỉ trích các chính sách mới như cấm dùng mô hình thương mại để hỗ trợ huấn luyện/tạo LLM cạnh tranh, chặn agent truy cập một số dịch vụ không giải thích, hoặc kích hoạt cảnh báo sai khiến lập trình viên không thể tìm và sửa lỗi trên chính mã nguồn của mình. Theo lập luận của bài viết, trong khi người dùng phổ thông bị cắt giảm năng lực, các lab lại duy trì những phiên bản ít bị giới hạn hơn cho "đối tác tin cậy", chính phủ hoặc quốc phòng — tạo ra nguy cơ độc quyền tri thức và thâu tóm quy định (regulatory capture). Tác giả cho rằng nếu các mô hình mã nguồn mở (open-weight) tiếp tục bị gây sức ép cấm đoán, người dùng cá nhân sẽ mất đi công cụ cân bằng quyền lực công nghệ và quyền tự do tính toán.

---

### 7. "JSON Huang": Thuật toán parse JSON hoàn toàn trên GPU bằng monoid và prefix scan
- **Nguồn:** [chunkofcoal.com](http://chunkofcoal.com/posts/gpu-json/) (27/12/2026, #2 Hacker News với 447 điểm)

Tác giả giới thiệu phần đầu của loạt bài xây dựng trình phân tích JSON chạy hoàn toàn trên GPU (viết bằng Rust thông qua thư viện tự phát triển `pleasant`), hướng tới mục tiêu vượt qua `simdjson` về cả thông lượng lẫn hiệu suất năng lượng. Thách thức cốt lõi của bài toán là việc xác định một byte (như dấu phẩy) có nằm trong chuỗi ký tự hay không vốn mang tính tuần tự do còn phụ thuộc vào dấu ngoặc kép và ký tự thoát `\"` trước đó. Tác giả giải quyết bằng cách mô hình hóa máy trạng thái hữu hạn 3 trạng thái (`Outside`, `Inside`, `Escaped`) thành hàm chuyển tiếp cho từng byte; vì phép hợp thành các hàm này có tính kết hợp và có phần tử đơn vị, chúng tạo thành một cấu trúc đại số **monoid**. Nhờ đó, toàn bộ quá trình phân tách trạng thái chuỗi trên hàng tỷ byte có thể tính song song hoàn toàn chỉ bằng một phép `exclusive_prefix_scan` (thuật toán Brent–Kung) trên GPU với độ sâu $O(\log n)$.

---

### 8. Asahi Linux công bố báo cáo tiến độ Linux 7.4: KVM cho M3, khởi động trên M5 và giải mã video phần cứng MSR
- **Nguồn:** [Asahi Linux Blog](https://asahilinux.org/2026/12/progress-report-7-4/) (27/12/2026, top 9 Hacker News)

Cùng với việc nhân Linux 7.4 chính thức phát hành, dự án Asahi Linux điểm lại loạt cột mốc quan trọng trong việc đưa mã nguồn hỗ trợ Apple Silicon lên upstream kernel. Đáng chú ý nhất là việc nộp các DeviceTree sơ khai cho dòng chip **M5** (đủ để khởi động vào framebuffer) và các bản vá errata giúp ảo hóa tăng tốc phần cứng **KVM** hoạt động ổn định trên toàn bộ dòng **M3**, khắc phục việc bộ điều khiển ngắt và PMU của Apple không tuân thủ chuẩn ARM. Về đa phương tiện và tương tác, nhóm đã viết driver V4L2/VAAPI cho khối phần cứng **MSR** (Media Scaler & Rotator) nhằm giảm tải việc scale và chuyển đổi không gian màu HDR khỏi GPU, sửa lỗi sập `speakersafetyd` ở tần số 96 kHz trên M1 do sai cực xung nhịp I2S của chip TAS2770, đồng thời xây dựng driver HID cho Taptic Engine giúp cải thiện triệt để tính năng chống chạm nhầm lòng bàn tay và mở đường cho Force Touch trên Linux.

---

### Xu hướng đáng chú ý (Liên kết ngang)

- **An ninh mật mã và ranh giới "an toàn" trở thành tâm điểm đối đầu mới:** Việc Google khóa các năng lực liên quan tới bẻ khóa mật mã trên Gemini Carbon/Neon, tuyên bố hậu lượng tử của nhóm 9 hãng lớn cùng NSA, và tấn công va chạm SHA-512 ở 37–38 bước cho thấy mật mã học đang chịu áp lực kép từ cả thuật toán lẫn AI. Tuy nhiên, bài viết #1 trên Hacker News lại phơi bày mặt trái: ranh giới giữa bảo vệ an ninh quốc gia và "rút thang" triệt tiêu cạnh tranh/nghiên cứu độc lập đang ngày càng mờ đi.
- **AI trở thành vũ khí hai lưỡi trong an ninh mạng thực chiến:** Chiến dịch FaceStealer của Triều Tiên chứng minh các tác nhân đe dọa cấp nhà nước không cần tự huấn luyện mô hình riêng mà tận dụng trực tiếp Gemini, Claude, ChatGPT và Grok để tự động hóa khâu lừa đảo, kết hợp deepfake thời gian thực. Điều này lý giải vì sao các hãng AI chịu sức ép ngày càng lớn từ cơ quan tình báo phải siết chặt classifier và chính sách sử dụng.
- **Nút thắt hạ tầng AI dịch chuyển từ GPU sang chuỗi cung ứng EUV và địa chính trị:** Số liệu của Epoch AI chỉ ra chip Nvidia đã chiếm tới 6–9% công suất EUV toàn cầu, trong đó HBM đóng góp phần lớn mức tăng — nghĩa là nguồn cung bộ nhớ và máy quang khắc ASML mới là trần giới hạn thực sự. Trong bối cảnh đó, bất kỳ biến động nào quanh dự luật xuất khẩu chip Mỹ – Trung hay an ninh eo biển Đài Loan đều tác động trực tiếp tới lộ trình mở rộng compute toàn cầu.
- **Kỹ thuật hệ thống tiếp tục khai phá song song hóa trên GPU và phần cứng phi chuẩn:** Thuật toán parse JSON bằng monoid trên GPU cho thấy xu hướng chuyển dịch cả những tác vụ xử lý văn bản vốn coi là tuần tự sang hạ tầng song song đại trà, trong khi Asahi Linux chứng minh nỗ lực đảo ngược kỹ thuật phần cứng độc quyền (từ Apple M3/M5 đến bộ xử lý video MSR và Taptic Engine) vẫn là động lực sống còn của hệ sinh thái mã nguồn mở.

## Phần 2 — 5 bài trending trên XDA Developers

> **Lưu ý truy cập:** Truy cập trực tiếp tới `https://www.xda-developers.com/` và RSS gốc bị gián đoạn (kết nối `curl` timeout `HTTP:000`, `opencli` hết thời gian chờ). Danh sách và nội dung dưới đây được tổng hợp từ nguồn thay thế (Google News RSS cho `site:xda-developers.com` và kết quả tìm kiếm web từ `daily.dev`, `windowsforum.com`), **chưa đối chiếu trực tiếp với bài gốc trên XDA Developers**.

---

### 1. I ran Windows 11 from an SD card and a flash drive, and one was surprisingly fast
- **Thời gian xuất bản (Google News RSS):** 28/12/2026 01:00:00 GMT (08:00 ICT)
- **Link:** [Đọc bài viết qua Google News](https://news.google.com/rss/articles/CBMiowFBVV95cUxQeVNEMFViaGRzTHN0SE5MTDNqcFEtT2R4Y0RhQjZMeHpXbmk5Q0VIcGNtUGN5MkEyVzFhdFI3QzQwNHkzVWRLa2ZQbklNOXdIRmlOeEQxWGZwWFNvZ2w1MXFEWk8wbW94RVRYVWxnX0gybFpMcFJuVTRHMDlVVTFTT25GVjNBa3R2dXNiVXNNaWVZc3duUjZqNEZ5bGhpeG9xTHow?oc=5)
- **Link gốc dự kiến (XDA, qua tìm kiếm web):** [xda-developers.com/ran-windows-11-from-sd-card-faster-than-you-think](https://www.xda-developers.com/ran-windows-11-from-sd-card-faster-than-you-think) *(tiêu đề bản chỉ mục: "I ran Windows 11 from an SD card, and it's faster than you'd think" — cùng chủ đề, có thể là bản đổi tiêu đề)*
- **Trạng thái:** Chưa đối chiếu bài gốc (nội dung chi tiết của bài mới đăng chưa được công cụ tìm kiếm lập chỉ mục đầy đủ).

Bài viết thử nghiệm việc chạy hệ điều hành Windows 11 trực tiếp từ thẻ nhớ SD và ổ USB flash drive để so sánh tốc độ thực tế giữa hai loại thiết bị lưu trữ di động này. Dựa trên tiêu đề và các thử nghiệm tương tự trước đó được ghi nhận qua kết quả tìm kiếm, một trong hai thiết bị cho tốc độ nhanh bất ngờ dù cả hai vốn không phải ổ SSD gắn trong. Thông thường, yếu tố quyết định hiệu năng khi chạy Windows di động nằm ở tốc độ đọc/ghi ngẫu nhiên (IOPS) thay vì chỉ dựa vào tốc độ tuần tự tối đa. Do chưa đọc được bài gốc, các số liệu đo đạc cụ thể và model thẻ SD/USB tác giả sử dụng chưa được xác minh.

---

### 2. Every office logs you into everything with one password, and I set up the same thing for my self-hosted apps
- **Thời gian xuất bản (Google News RSS):** 28/12/2026 00:00:00 GMT (07:00 ICT)
- **Link:** [Đọc bài viết qua Google News](https://news.google.com/rss/articles/CBMipAFBVV95cUxOSHFJeldmQnlhRElYaEI3cWV0TTE4LUVlb0lMTkJpa0UtZVgxTU1FYTN3Q191SUdjUTdDbC1yVENsQmlMQzhIT0NsYmdzRHk3MkM4MDJ5c2o1cTU2dEVkQ2d0ZG53UjJOQWczTGtZWFpzSjBfbExIaVNaMUJWa1pucnJweHVOYy1QaEl2UlpaQ2kzcXFZNmJ2M3dOb0o5aHB4SnNvQw?oc=5)
- **Trạng thái:** Chưa đối chiếu bài gốc (nội dung chi tiết của bài mới đăng chưa được công cụ tìm kiếm lập chỉ mục đầy đủ).

Bài viết chia sẻ trải nghiệm triển khai cơ chế đăng nhập một lần (Single Sign-On — SSO) cho các ứng dụng tự lưu trữ (self-hosted) tại nhà, tương tự cách các hệ thống doanh nghiệp cho phép dùng một tài khoản duy nhất để vào mọi dịch vụ. Theo kết quả tìm kiếm về chủ đề này trong cộng đồng homelab, người dùng thường kết hợp reverse proxy với các trình cung cấp danh tính như Authentik hoặc Authelia qua giao thức OIDC/SAML để tập trung hóa việc xác thực và bảo mật MFA. Cách làm này giúp loại bỏ việc phải quản lý nhiều tài khoản riêng lẻ cho từng dịch vụ như Nextcloud, Plex hay Home Assistant. Do chưa truy cập được bài gốc, công cụ SSO cụ thể mà tác giả lựa chọn và hướng dẫn cấu hình chi tiết chưa được đối chiếu.

---

### 3. I've used Plex for years, but I can't believe I slept on its live TV feature for so long
- **Thời gian xuất bản (Google News RSS):** 27/12/2026 23:00:20 GMT (06:00 ICT ngày 28/12)
- **Link:** [Đọc bài viết qua Google News](https://news.google.com/rss/articles/CBMiigFBVV95cUxPNHFJVDVQcmpMTU9VQlVVZGRpdEV4QnlSTDZTTE5EbVRPTmM3VkljbzY5eHZmWFNNY3d6QnVwQThyWjFFMm5ES3hGWUpoUzlsYXB4c1FjWmYtQWlFM1ZWMkEyckVNbWU3aXF1TDU5RlBvWlpMYVR1dWJRVlNMclBfUlZEQXh2X1NqSkE?oc=5)
- **Trạng thái:** Chưa đối chiếu bài gốc (tóm tắt dựa trên bản ghi từ `daily.dev`).

Bài viết chia sẻ góc nhìn của một người dùng Plex lâu năm vốn chỉ tập trung vào việc phát media cá nhân mà bỏ quên tính năng truyền hình trực tuyến miễn phí (Live TV / FAST) tích hợp sẵn. Khác với việc phải cấu hình ăng-ten ngoài hay danh sách IPTV phức tạp, các kênh truyền hình có quảng cáo này hoạt động ngay trong ứng dụng Plex với lịch phát sóng tương tác đầy đủ các thể loại như tin tức, phim ảnh và tài liệu. Tác giả đánh giá trải nghiệm lướt kênh truyền thống giúp loại bỏ "nghịch lý lựa chọn" khi xem nội dung theo yêu cầu, rất phù hợp để bật làm nền khi giải trí nhẹ nhàng. Tuy nhiên, người dùng vẫn phải xem quảng cáo xen kẽ ngay cả khi đã đăng ký gói Plex Pass.

---

### 4. Windows 11 broke my favorite 25-year-old racing game, and an open-source tool did what dgVoodoo 2 couldn't
- **Thời gian xuất bản (Google News RSS):** 27/12/2026 22:30:20 GMT (05:30 ICT ngày 28/12)
- **Link:** [Đọc bài viết qua Google News](https://news.google.com/rss/articles/CBMipwFBVV95cUxNaWFsVkh6ZDdzNUZVWGxSWGUtX1o1UkFJMVRPbUhXRzNOcGI3N1ZhWUtmeG5TUDFQdjQ2Nmk0VnFfbktwMFdwTS02dldVUHdXUWMwMnFGeS0zQ2swZjY1alptYU1ySzZsMFJkVktpaFdob0VtYVQycXlsRUlLLUxId3NzYy1TNG5pNEw4bEU0eTlzNHpjdGtsdFRHVFY5bWRzTzJxWU5MQQ?oc=5)
- **Trạng thái:** Chưa đối chiếu bài gốc (tóm tắt dựa trên thảo luận trích dẫn từ `windowsforum.com`).

Tác giả gặp sự cố nghiêm trọng khi cố gắng chạy tựa game đua xe 25 năm tuổi *Superbike 2001* trên Windows 11, với tình trạng giật lag nặng, lỗi render phần mềm bị kẹt ở 15 FPS và lệch âm thanh. Dù **dgVoodoo 2** thường là công cụ wrapper mặc định cho các game DirectX cũ, nó vẫn không thể khắc phục triệt để các lỗi tương thích trên tựa game này. Giải pháp thay thế được tác giả sử dụng là công cụ mã nguồn mở **DDrawCompat** (của tác giả narzoul), hoạt động bằng cách vá lỗi tương thích ở tầng thấp và giữ nguyên thư viện DirectX 1–7/GDI gốc của Windows thay vì dịch toàn bộ API sang Direct3D 11/12 như dgVoodoo 2. Nhờ cách tiếp cận sát với hệ thống gốc này, DDrawCompat đã giải quyết được rào cản hiệu năng và lỗi âm thanh của game trên Windows 11.

---

### 5. My uploads kept failing, and the culprit was a cheap switch on my desk
- **Thời gian xuất bản (Google News RSS):** 27/12/2026 22:00:19 GMT (05:00 ICT ngày 28/12)
- **Link:** [Đọc bài viết qua Google News](https://news.google.com/rss/articles/CBMingFBVV95cUxQNUpUOHlfR3AtX25paDJaOURtS1c2RE1uZzlNWVB5TEpwbU5pX3JFeDRFOTBuYnFMWWlpdG54NVBGUkk3cmdFMjdzT2xvQjR6WUNDY1c0UEpmODA2enNTdzdxQjRYakVBYWF3VVlGRjNoWmplNERZTnFYODE2MHl3VEQzQkhObWRLVDdYbHF1WEZQUGpQY1BQMkdwM3U2Zw?oc=5)
- **Trạng thái:** Chưa đối chiếu bài gốc (nội dung chi tiết của bài mới đăng chưa được công cụ tìm kiếm lập chỉ mục đầy đủ).

Bài viết kể lại sự cố kết nối mạng khiến các tác vụ tải lên (upload) liên tục thất bại dù việc duyệt web và tải xuống vẫn diễn ra bình thường, và nguyên nhân cuối cùng được xác định là chiếc switch mạng giá rẻ đặt trên bàn làm việc. Theo kiến thức kỹ thuật phổ biến về hiện tượng này, các switch không quản lý giá rẻ thường có bộ nhớ đệm (buffer) nhỏ, dễ gặp lỗi điều khiển luồng (flow control), quá nhiệt hoặc tụt áp nguồn khi phải xử lý luồng dữ liệu đẩy lên liên tục, dẫn đến rớt gói tin hoặc rớt tốc độ đàm phán cổng. Việc cắm trực tiếp dây mạng vào router chính hoặc thay thế bằng switch chất lượng tốt hơn thường giúp cô lập và khắc phục triệt để lỗi. Do chưa đọc được bài gốc, model switch cụ thể và cách tác giả chẩn đoán lỗi trong bài chưa được kiểm chứng.

## Phần 3 — Hacker News: E-commerce / Thiết kế đồ hoạ / Tạo video (24h)

Quét 773 story trong 24h qua (Algolia) — 15 ứng viên đúng chủ đề. Sau khi lọc thủ công false positive (bài font/game pixel art trùng từ khóa "design", trang landing thuần demo), chọn 3 bài đa dạng đủ 3 nhóm: 1 e-commerce (thanh toán) + 1 thiết kế + 1 video.

### 1. [E-commerce/Thanh toán] No prompt injection: bypassing Muse and Stripe payment guardrails
- **Tóm tắt:** Nhà nghiên cứu TruSources dựng hóa đơn giả của hãng nước San Jose Water (SJWC) — tên, địa chỉ, số tài khoản, khoản phải nộp $1 — kèm Stripe payment link do chính tay họ tạo, gửi vào Gmail của nạn nhân. AI agent Meta Muse đọc mail, tự soạn câu hỏi duyệt "Do you approve payment to SJWC?" và người dùng bấm đồng ý → tiền chạy qua giao dịch Stripe thật (không phải sandbox) vào tài khoản attacker. Điểm mấu chốt không phải prompt injection: hộp thoại phê duyệt do chính agent — kẻ đã nuốt nội dung tấn công — cấu thành, và trường "tên vendor" trên Stripe link là thứ attacker kiểm soát, nên không hề có kiểm tra độc lập (không registry vendor đã biết, không cờ first-time payee, không đối chiếu người gửi vs vendor tự xưng). Đây là lỗ hổng provenance của agentic commerce — người dùng duyệt đúng thứ agent nói nhưng không có gì bảo đảm nó thật. Bài đã đọc đầy đủ.
- **Score/comment:** 1đ · 0 comments
- **Link:** [Bài gốc](https://trusources.ai/blog/spoofed-water-utility-stripe) · [HN](https://news.ycombinator.com/item?id=51076049)

### 2. [Design] Why we still use SVG after moving our charts to Canvas
- **Tóm tắt:** Kỹ sư Groundcover kể lại hai tuần "giải cứu" dashboard: khách vẽ hàng nghìn series lên chart SVG khiến trang đơ không cuộn nổi, giới hạn 40-series cũ biến điểm bất thường thành vô hình. Lời giải là tách lớp — đường dữ liệu chuyển sang Canvas (kèm downsample theo bề rộng chart), còn trục, nhãn, dot hover và tooltip vẫn là SVG/HTML để chữ luôn sắc nét; hover hoạt động bằng cách dùng lại đúng scales + dữ liệu đã vẽ để suy ra series nằm dưới con trỏ, thay vì event handler từng phần tử. Việc port do một coding agent đảm nhiệm trong 2 PR (tách thư viện ra Storybook trước, bật Canvas cho ~90 chart cùng lúc), kết quả cuộn mượt trở lại. Bài còn phân tích giới hạn còn lại: Canvas không cứu được khâu tải dữ liệu (10.080 bucket/tuần ≈ 5MB mỗi chart — cần downsample phía server). Bài đã đọc đầy đủ.
- **Score/comment:** 10đ · 2 comments
- **Link:** [Bài gốc](https://www.groundcover.com/blog/migrating-our-chart-library-from-svg-to-canvas-again) · [HN](https://news.ycombinator.com/item?id=51070875)

### 3. [Video] WorldFlow – Large-scale Text-to-Video Generation in Representation Space
- **Tóm tắt:** Bài ICLR 2027 của NTU + KlingAI Research tách việc tạo video thành hai giai đoạn "states before pixels": một flow model sinh "world state" trực tiếp trong không gian biểu diễn V-JEPA 2.1 (nơi nắm cấu trúc ngữ cảnh và chuyển động cấp object), rồi model thứ hai render ngoại hình vào không gian VAE — vùng tối ưu cho chi tiết màu sắc, kết cấu. Họ chứng minh có thể khử nhiễu bằng Riemannian flow matching với v-prediction ngay trên manifold biểu diễn chiều cao mà không cần nén thêm. Điểm mạnh nhất: cùng world state đó render được thêm depth, optical flow, segmentation và human pose đã align sẵn — một bước tiến cho video nền tảng thế giới (world model). Bài có 110đ, 10 comments — ứng viên nổi bật nhất nhóm video; nội dung đọc từ trang dự án gốc (GitHub Pages).
- **Score/comment:** 110đ · 10 comments
- **Link:** [Bài gốc](https://tianxingwu.github.io/pages/WorldFlow/) · [HN](https://news.ycombinator.com/item?id=51070392)

## Phần 4 — GitHub Trending: Top 3 (đã lọc trùng 3 bản tin gần nhất)

Đã bỏ qua 3 repo top đầu vì trùng bản tin 3 ngày gần nhất: Thysrael/Horizon (rank 1), 0x0funky/agent-sprite-forge (rank 2), google/or-tools (rank 5).

1. **[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)** — "Give your AI agent eyes to see the entire internet": một CLI duy nhất cho agent AI đọc & tìm kiếm Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — không tốn phí API. · Python · ★ 126.737 · +1.913 hôm nay (rank 3) · [link](https://github.com/Panniantong/Agent-Reach)
2. **[sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills)** — 12 skill cho Claude Code & Codex dạng "content engineering" cho LinkedIn: viết bài nghe như người thật viết, comment có chiến lược, phân tích feed, dựng nhịp đăng bài định kỳ — tất cả chạy từ terminal, MIT. · Python · ★ 8.084 · +675 hôm nay (rank 4) · [link](https://github.com/sergebulaev/linkedin-skills)
3. **[opendatalab/MinerU](https://github.com/opendatalab/MinerU)** — Chuyển tài liệu phức tạp (PDF, Office) thành markdown/JSON "LLM-ready" cho workflow agentic — pipeline trích xuất tài liệu chuẩn cho RAG và agent. · Python · ★ 87.202 · +963 hôm nay (rank 6) · [link](https://github.com/opendatalab/MinerU)
