# Bản tin sáng 2026-12-18

## Phần 1 — Tin Công nghệ & AI (qua AGY)

**Tóm tắt ngày:** Ngày 18/12/2026 chứng kiến làn sóng cạnh tranh mới ở tầng mô hình AI hiệu năng cao tối ưu chi phí (Mistral 5 Nano/Flash) song hành với các bước tiến chuyên sâu về AI cho khoa học sự sống (Claude Conjectures) và an ninh mạng tự động (Gemini Titanium). Ở chiều hạ tầng và bảo mật, cuộc đối đầu địa chính trị quanh GPU tiếp tục leo thang với đề xuất vô hiệu hóa chip buôn lậu từ xa, trong khi các lỗ hổng thực thi lệnh trên PHP và rò rỉ dữ liệu từ trình duyệt/autofill nhắc nhở về rủi ro nền tảng.

---

### 1. Mistral AI ra mắt Mistral 5 Nano và Flash (NemoChonks) hợp tác cùng NVIDIA
Mistral AI công bố bản preview của bộ đôi mô hình open-weight kiến trúc MoE là **Mistral 5 Nano** (95B tham số, 7B active) và **Mistral 5 Flash** (422B tham số, 24B active), được tiền huấn luyện cùng NVIDIA trên nền tảng DSX AI Factory. Điểm nhấn của hai mô hình này là hiệu suất trên mỗi tham số và chi phí rất cao: Nano có thể chạy chỉ trên một GPU NVIDIA Hopper đơn lẻ, còn Flash đạt 40,4 điểm trên Artificial Analysis Intelligence Index, cạnh tranh trực tiếp với DeepSeek V4.1 Flash và Kimi K3.1 dù kích thước nhỏ hơn đáng kể. Trên bộ đánh giá lập trình thực tế từ 200 PR nội bộ, Mistral 5 Flash giải quyết được 77% tác vụ (tăng mạnh từ mức 60% của Mistral Large 4), đồng thời cả hai đều dẫn đầu nhóm open-weight về khả năng phòng thủ mạng và từ chối yêu cầu độc hại. Mô hình được phát hành theo giấy phép Mistral Ecosystem Open-Weight 5 (dạng MIT sửa đổi, miễn phí dùng trừ các đơn vị thương mại hóa quy mô lớn hoặc host mô hình) với giá API từ $0,105/1M token input cho Nano và $0,21/1M token input cho Flash.
- **Nguồn:** [Mistral AI Blog](https://mistral.ai/news/mistral-5/)

### 2. Anthropic công bố "Claude Conjectures" và quỹ tài trợ 100 triệu USD cho nghiên cứu sinh học
Anthropic vừa mở danh mục công khai **Claude Conjectures** gồm hàng trăm giả thuyết sinh học đầy triển vọng do hàng nghìn agent Claude tự động phát hiện khi quét dữ liệu gen và cấu trúc protein công khai. Nhóm agent sử dụng các kỹ thuật như "genome gazing" (đọc trực tiếp tới 64.000 ký tự DNA thô) và công cụ căn chỉnh hình dạng protein mã nguồn mở mới **VIA-align** để tìm ra các hiện tượng chưa từng được ghi nhận, ví dụ mã di truyền đọc 8–16 ký tự thay vì 3, enzyme cắt DNA mới hay họ thụ thể khứu giác mới ở cá mập. Anthropic đã bước đầu kiểm chứng trong phòng thí nghiệm với 4 giả thuyết và mở quỹ tài trợ lên tới **100 triệu USD** (mỗi dự án được duyệt nhận $120.000 tiền mặt kèm $100.000 tín dụng Claude) cho các phòng lab hàn lâm hoặc phi lợi nhuận tự thực nghiệm kiểm chứng. Chương trình yêu cầu bên nhận tài trợ công bố kết quả công khai trong vòng 6 tháng, kể cả khi kết quả phủ định giả thuyết.
- **Nguồn:** [Anthropic](https://www.anthropic.com/conjectures)

### 3. Google DeepMind giới thiệu Gemini Titanium cho phòng thủ mạng chuyên sâu
Google DeepMind ra mắt **Gemini Titanium**, mô hình chuyên biệt cho an ninh mạng phòng thủ (cyber defense), được cung cấp cho các đối tác tin cậy thông qua phân hạng kiểm duyệt nghiêm ngặt mới mang tên **Fairwind Beacon**. Titanium được huấn luyện cho 7 năng lực cốt lõi gồm tìm lỗ hổng, khai thác kiểm chứng, pentest tự động, vá lỗi, dịch ngược mã độc, vận hành SOC và red-teaming hệ thống AI; đạt 92,2% pass@1 trên bài kiểm tra tìm lỗ hổng phức tạp và 99,2% tỷ lệ thành công khi phân tích nhị phân/mã độc bị làm rối. Trong thử nghiệm thực tế, Titanium phát hiện nhiều hơn 5 lần số lỗ hổng trên mã nguồn C++ của Chromium (gồm 140 lỗi chưa từng biết), giúp Wiz tìm ra chuỗi bypass xác thực đám mây chỉ trong 15 phút, và hỗ trợ các chuyên gia bảo mật phát hiện hơn 100 lỗ hổng zero-day chỉ trong 48 giờ thử nghiệm sớm. Mô hình có giá $6/1M token input và $30/1M token output, tích hợp sẵn cơ chế chống prompt injection với tỷ lệ bị tấn công thành công chỉ 0,3% trên Gray Swan Benchmark 2.0.
- **Nguồn:** [Google DeepMind](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/)

### 4. OpenAI công bố báo cáo Enterprise AI: Khoảng cách giữa nhóm dẫn đầu và số đông nới rộng gấp 8,1 lần
Báo cáo mới của OpenAI cho thấy tỷ trọng token từ các sản phẩm dạng agent (Codex, ChatGPT Work, Dots) đã tăng vọt từ 3% cuối năm 2025 lên **76% tổng lượng token đầu ra doanh nghiệp** vào tháng 11/2026, vượt quá 50% ở mọi ngành nghề khảo sát (cao nhất là sản xuất 82%). Tuy nhiên, mức độ khai thác giữa nhóm doanh nghiệp tiên phong (top 10%) và nhóm trung bình đã nới rộng từ 4,9 lần hồi tháng 5 lên **8,1 lần** vào tháng 11/2026, với việc dùng agent tự điều hướng phần mềm phổ biến gấp 7 lần ở nhóm dẫn đầu. Dữ liệu nội bộ cũng minh họa mức độ chuyển dịch khi các công ty như Asana dùng song song nhiều agent Codex để rút ngắn lộ trình chuyển đổi hệ thống kiểm thử từ 5 năm xuống khoảng 2 tuần, hay BNY giảm 75% thời gian rà soát hợp đồng pháp lý. OpenAI dự báo 2027 sẽ là năm của "agentic enterprise", nơi các agent hoạt động liên tục (persistent agents) tự giám sát và đề xuất cải tiến quy trình dưới sự điều phối và quản trị quyền hạn của con người.
- **Nguồn:** [OpenAI](https://openai.com/index/enterprise-ai-in-2027)

### 5. Bộ trưởng Thương mại Mỹ đề xuất buộc hãng chip tích hợp cơ chế "brick" GPU nếu bị buôn lậu sang Trung Quốc
Tại phiên điều trần trước Thượng viện Mỹ ngày 17/12, Bộ trưởng Thương mại Howard Lutnick tuyên bố bộ này đang soạn thảo quy định yêu cầu các hãng bán dẫn (gồm Nvidia, AMD, Intel) tích hợp cơ chế định vị phần mềm tương tự GPS để tự động vô hiệu hóa ("brick") chip AI nếu phát hiện bị đưa trái phép vào Trung Quốc. Quy định dự kiến công bố trong khoảng một tháng tới, nâng cấp mạnh từ phần mềm theo dõi vị trí Fleet Intelligence mà Nvidia mới áp dụng cho các nhà cung cấp cloud ngoài Mỹ nhằm giảm tải gánh nặng thanh tra cho chính phủ. Giới quan sát nhận định giải pháp "tự tắt từ xa" đặt ra rủi ro rất lớn nếu xảy ra lỗi nhận diện nhầm (false positive) với các cụm GPU đắt đỏ, đồng thời có thể khiến khách hàng quốc tế e ngại phụ thuộc vào phần cứng có thể bị Mỹ vô hiệu hóa bất cứ lúc nào. Thực tế trước đó cũng cho thấy Bắc Kinh từng hạn chế doanh nghiệp nội địa mua cả những dòng chip Nvidia H200 được phép xuất khẩu hợp pháp.
- **Nguồn:** [TechCrunch](https://techcrunch.com/2026/12/17/lutnick-says-he-will-require-tech-to-brick-chips-and-gpus-smuggled-into-china/)

### 6. OpenCode v2.6.0 loại bỏ Electron, chuyển sang ứng dụng Native trên Rust và Rune
Dự án mã nguồn mở OpenCode vừa phát hành bản v2.6.0 với thay đổi kiến trúc lớn nhất từ trước tới nay: **loại bỏ hoàn toàn Electron và SolidJS** để chuyển sang engine **Rune viết bằng Rust** cho cả ứng dụng desktop lẫn giao diện Web UI nhúng. Nhờ bỏ Chromium khi khởi động, bản mới đạt tốc độ phản hồi nhanh hơn tới 100 lần, mức tiêu thụ tài nguyên giảm xuống khoảng 40 MB CPU / 90 MB GPU trên Windows Task Manager và bộ cài nhỏ hơn tới 40%, đồng thời vẫn tự động di chuyển dữ liệu từ v2.5.1. Phiên bản này cũng mở rộng kiến trúc agentic với hệ thống plugin GUI Psychoscript không cần bước build, cho phép subagent gọi lồng 2 cấp mặc định, hỗ trợ prompt chuyên biệt cho GPT-6.3 Astra và chuẩn hóa ngưỡng tự nén ngữ cảnh (auto-compaction) khớp với nhà cung cấp Claude và OpenAI. Ngoài ra, OpenCode v2.6.0 tích hợp sẵn cổng MCP server skills, LiteLLM, Kong AI Gateway và cơ chế cập nhật delta nhị phân gọn nhẹ hơn.
- **Nguồn:** [OpenCode Changelog](https://opencode.ai/changelog/v2.6.0)

### 7. Lỗ hổng autofill của 1Password làm rò rỉ tên, email và một phần số thẻ cho mọi trang web
Nhóm nghiên cứu bảo mật Terra Security công bố kỹ thuật tấn công kênh kề (side-channel) nhắm vào menu gợi ý tự điền (autofill) của tiện ích mở rộng 1Password trên trình duyệt, cho phép bất kỳ trang web nào đọc trộm dữ liệu khi kho mật khẩu đang mở khóa. Dù trang web không thể đọc trực tiếp nội dung bên trong shadow DOM của menu 1Password, nó có thể âm thầm gõ từng ký tự vào ô input ẩn rồi đo chiều cao menu bằng `elementFromPoint`: nếu menu không biến mất nghĩa là ký tự đoán đúng. Quá trình brute-force từng ký tự diễn ra rất nhanh (khoảng 15 giây để lấy 4 số đầu và 4 số cuối của 3 thẻ tín dụng, dưới 30 giây để lấy trọn địa chỉ email) và có thể ẩn hoàn toàn khỏi mắt người dùng. 1Password đã vá lỗi rò rỉ số thẻ ở bản 8.12.48.25 và tên ở bản 8.12.50.20 (ra ngày 15/12/2026), nhưng **địa chỉ email vẫn tiếp tục rò rỉ ở cấu hình mặc định** cho đến khi người dùng tự tắt tùy chọn *Show emails and usernames in autofill suggestions*.
- **Nguồn:** [Terra Security](https://www.terra.security/blog/1leak-1password-autofill-leak)

### 8. Lỗ hổng nghiêm trọng trong PHP (GHSA-8w5p-3fr7-83xp): Vượt qua shell escaping dẫn tới thực thi lệnh
Dự án PHP vừa công bố khuyến cáo bảo mật cho lỗ hổng tồn tại từ phiên bản PHP 5.2.6 liên quan đến cơ chế xử lý ký tự đa byte (multibyte) trong các hàm thoát ký tự shell như `escapeshellcmd` và `escapeshellarg`. Khi PHP hoặc shell đích (như bash trên POSIX hay code page trên Windows) sử dụng các bảng mã cũ như GBK, GB18030, Big5, Shift_JIS hoặc EUC-TW — hoặc khi hai bên không đồng nhất bảng mã — byte cuối của một ký tự đa byte có thể "nuốt" mất dấu backslash thoát hoặc dấu nháy đơn đóng của PHP, khiến các ký tự đặc biệt phía sau bị shell diễn giải thành lệnh thực thi tùy ý. Kịch bản khai thác trực tiếp nhất không cần xác thực xảy ra khi ứng dụng truyền dữ liệu từ request người dùng vào tham số thứ 5 của hàm `mail()` hoặc thực thi chuỗi lệnh đã qua `escapeshellcmd`/`escapeshellarg`. Bản vá đã loại bỏ giả định đồng nhất charset giữa PHP và shell, đồng thời khuyến cáo quản trị viên dùng locale UTF-8/C đồng bộ hoặc chuyển sang API chạy tiến trình bằng mảng tham số thay vì ghép chuỗi shell.
- **Nguồn:** [GitHub Security Advisory (php/php-src)](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp)

---

### Xu hướng đáng chú ý

- **Chuyên môn hóa và hiệu quả chi phí thay thế cuộc đua "kích thước thô":** Cả Mistral 5 (Nano 95B/7B active chạy trên 1 GPU) lẫn Gemini Titanium (chuyên biệt cho cyber defense) đều cho thấy trọng tâm của các lab AI cuối 2026 đã chuyển từ mô hình khổng lồ đa năng sang các mô hình tối ưu mật độ trí tuệ/chi phí hoặc tối ưu sâu cho từng miền nghiệp vụ rủi ro cao (an ninh mạng, thiết kế chip, CAD).
- **Agent tự trị bước vào giai đoạn sản xuất thực thụ và tạo "khoảng cách thế hệ" mới:** Báo cáo của OpenAI (76% token doanh nghiệp đến từ sản phẩm agentic, nhóm dẫn đầu bỏ xa trung bình 8,1 lần) cộng hưởng trực tiếp với việc Anthropic dùng hàng nghìn agent Claude tự tìm giả thuyết sinh học và các công cụ như OpenCode v2.6.0 hỗ trợ subagent đa tầng mặc định. AI không còn là công cụ hỏi-đáp mà trở thành hạ tầng thực thi song song.
- **AI trở thành vũ khí hai lưỡi ở tầng an ninh mạng:** Việc DeepMind phải mở phân hạng kiểm duyệt riêng (Fairwind Beacon) cho Gemini Titanium và Mistral phải áp dụng KYC cho nhóm nghiên cứu tấn công mạng phản ánh thực tế rằng năng lực tìm zero-day, khai thác lỗ hổng và dịch ngược mã độc của AI đã đạt ngưỡng chuyên gia cấp cao — buộc cả bên phòng thủ lẫn nhà cung cấp mô hình phải siết chặt kiểm soát truy cập.
- **Chủ quyền công nghệ và rủi ro chuỗi cung ứng phần cứng leo thang:** Đề xuất buộc hãng chip tích hợp cơ chế "brick" GPU nếu bị buôn lậu sang Trung Quốc cho thấy kiểm soát xuất khẩu đang dịch chuyển từ giám sát hành chính sang cưỡng chế kỹ thuật ở tầng firmware/phần mềm, kéo theo phản ứng phòng vệ từ cả khách hàng quốc tế lẫn động lực đẩy mạnh hệ sinh thái open-weight tự chủ (như Mistral nhấn mạnh yếu tố Sovereign AI).
- **Rủi ro từ các "góc khuất" kiến trúc cũ trong kỷ nguyên tốc độ cao:** Dù AI tiến nhanh, các sự cố bảo mật cốt lõi vẫn xuất phát từ những giả định kiến trúc tồn tại nhiều năm — từ độ cao menu shadow DOM trong browser extension (1Password) đến sự lệch pha bảng mã multibyte có từ PHP 5.2.6, hay sự cồng kềnh của Electron khiến công cụ dev phải viết lại bằng Rust (OpenCode/Rune).

---

## Phần 2 — 5 bài trending trên XDA Developers (qua AGY)

> **Lưu ý truy cập:** Truy cập trực tiếp tới `xda-developers.com` từ máy chủ này bị gián đoạn (kết nối TCP tới `52.5.96.96:443` và trình duyệt tự động đều quá thời gian chờ). Các tóm tắt dưới đây được tổng hợp từ kết quả tìm kiếm web và trang tổng hợp tin (`windowsforum.com`), **chưa đối chiếu trực tiếp với bài gốc trên `xda-developers.com`**.

---

### 1. Nâng cấp DLSS 4.5 cho game cũ bằng DLSS Swapper và NVIDIA App
- **Nguồn tham khảo (qua WindowsForum):** https://windowsforum.com/news/dlss-4-5-for-older-games-dlss-swapper-vs-nvidia-app-performance-and-safety.457362/

Bài viết (*"I upgraded the DLSS in my older games with DLSS Swapper, and they look sharper than at launch"*, đăng ngày 17/12/2026) phân tích việc đưa công nghệ DLSS 4.5 (mô hình transformer thế hệ thứ hai và Preset M/L) vào các tựa game PC cũ vốn bị đóng băng ở phiên bản DLSS khi phát hành. Tác giả kết hợp công cụ mã nguồn mở DLSS Swapper để thay thế tệp `.dll` nâng cấp hình ảnh và dùng NVIDIA App hoặc NVIDIA Profile Inspector để ép buộc sử dụng Preset M. Kết quả thử nghiệm trên các game như *Deliver Us The Moon* và *Ghostrunner* cho thấy chế độ Performance ở DLSS 4.5 có thể sắc nét hơn cả chế độ Quality gốc lúc ra mắt, giảm hiện tượng bóng ma và nhấp nháy, dù có thể giảm nhẹ 5–10% hiệu năng trên các card RTX 30-series. Bài viết cũng lưu ý phương pháp này chỉ áp dụng cho game đã hỗ trợ sẵn DLSS 2.0 trở lên và nên hoàn nguyên tệp gốc trước khi chơi các game có hệ thống chống gian lận (anti-cheat) nghiêm ngặt.

---

### 2. Thay thế Windows Voice Typing bằng ứng dụng đọc-chép ngoại tuyến Hex
- **Nguồn tham khảo (qua WindowsForum):** https://windowsforum.com/news/hex-vs-windows-voice-typing-free-offline-dictation-for-windows-10-and-11.457446/

Bài viết (*"I replaced Windows voice typing with a free, open-source dictation app that runs offline"*, đăng ngày 17/12/2026) so sánh tính năng đọc-chép tích hợp của Windows (`Win + H`) với **Hex**, một ứng dụng mã nguồn mở miễn phí (giấy phép MIT) do nhóm Anomaly phát triển cho Windows 10/11, macOS và Linux. Khác với Windows Voice Typing vốn phụ thuộc vào máy chủ đám mây, Hex xử lý nhận diện giọng nói hoàn toàn cục bộ trên thiết bị nhờ các mô hình tải về như Parakeet, Whisper `large-v3-turbo` hoặc Qwen3-ASR. Người dùng chỉ cần nhấn giữ phím tắt (ví dụ `Ctrl + Space`), nói và thả phím để văn bản được chép tự động vào ô nhập liệu đang chọn, kèm hỗ trợ từ vựng tùy chỉnh và lưu lịch sử tối đa 7 ngày. Dù không tích hợp sâu điều khiển hệ thống như Windows Voice Access, Hex phù hợp với người dùng ưu tiên quyền riêng tư và không muốn bị giới hạn số từ hay trả phí thuê bao.

---

### 3. 5 ứng dụng tự lưu trữ (self-hosted) thay thế Google Drive, Photos, Docs, Tasks và Keep
- **Nguồn tham khảo (qua WindowsForum):** https://windowsforum.com/news/5-self-hosted-apps-to-replace-google-drive-photos-docs-tasks-and-keep.457355/

Bài viết của tác giả Parth Shah (*"5 Self-Hosted Apps to Replace Google Drive, Photos, Docs, Tasks and Keep"*, đăng ngày 17/12/2026) hướng dẫn xây dựng hệ sinh thái đám mây cá nhân hoàn toàn miễn phí bằng Docker trên máy chủ tại gia để thay thế Google Workspace. Cụ thể, **OpenCloud** (viết bằng Go, tách nhánh từ ownCloud Infinite Scale) thay thế Google Drive, kết hợp cùng **ONLYOFFICE Docs Community Edition** qua giao thức WOPI để chỉnh sửa tài liệu Word/Excel/PowerPoint trực tiếp trên trình duyệt. Với ảnh và ghi chú/công việc, tác giả sử dụng **Ente Photos** (mã nguồn mở AGPLv3, mã hóa đầu cuối phía khách và nhận diện khuôn mặt cục bộ) thay cho Google Photos, **Vikunja** (hỗ trợ Kanban, Gantt, CalDAV) thay cho Google Tasks, và **Memos** (ghi chú Markdown nhẹ nhàng theo dòng thời gian) thay cho Google Keep. Bài viết cũng đề cập đến các đánh đổi kỹ thuật và quá trình cấu hình nhiều container qua Docker Compose khi tự vận hành thay cho dịch vụ của Big Tech.

---

### 4. Chuyển Home Lab từ Raspberry Pi sang Minisforum U850 chạy Proxmox và chi phí điện thực tế
- **Nguồn tham khảo (qua WindowsForum):** https://windowsforum.com/news/raspberry-pi-to-minisforum-u850-proxmox-home-lab-migration-and-the-real-power-cost.457439/

Bài viết của Rich Edmonds (17/12/2026) ghi lại quá trình nâng cấp máy chủ home lab từ Raspberry Pi sang mini PC **Minisforum U850** dùng vi xử lý Intel Core i5 và cài đặt hypervisor **Proxmox**. Tác giả cho biết Raspberry Pi thường xuyên gặp nghẽn RAM, treo container và chậm I/O thẻ nhớ khi chạy các dịch vụ như Jellyfin, Home Assistant và Immich cùng các tác vụ nặng như `npm install`. Chuyển sang nền tảng x86 với Minisforum U850 giúp loại bỏ rào cản tương thích kiến trúc ARM, mở rộng dung lượng RAM/lưu trữ, bổ sung cổng mạng 2.5GbE và dễ dàng tách biệt dịch vụ thành các máy ảo hoặc LXC container trong Proxmox. Đáng chú ý, phép đo điện năng thực tế cho thấy Minisforum U850 chỉ tiêu thụ trung bình khoảng 7W ở trạng thái nghỉ (so với ~4W của Raspberry Pi), chứng minh mini PC x86 vẫn rất tiết kiệm điện cho máy chủ chạy 24/7.

---

### 5. Plugin Claude Code dựng lại căn phòng từ video điện thoại thành cảnh Blender 5
- **Nguồn tham khảo (qua WindowsForum):** https://windowsforum.com/news/claude-code-plugin-rebuilds-rooms-from-phone-video-as-editable-blender-5-scenes.457338/

Bài viết (17/12/2026) giới thiệu một quy trình kết hợp AI và đồ họa 3D do người dùng Reddit `TiElixir` chia sẻ, sử dụng **Claude Code** (chạy mô hình Claude Opus 5.5 ở mức suy luận cao) để tái tạo một căn phòng thật từ đoạn video điện thoại dài 33 giây thành cảnh 3D đúng tỷ lệ trong **Blender 5**. Thay vì dùng kỹ thuật sinh 3D từ văn bản vốn dễ bị méo tỷ lệ, plugin (gắn với dự án như `blender-anything`) phối hợp cùng FFmpeg và script Python để trích xuất khung hình, đo góc và vị trí camera, sau đó tự viết mã Python dựng hình học trực tiếp trong Blender 5. Trong khoảng hai giờ xử lý tự động, tác nhân AI còn tự đối chiếu ảnh kết xuất ngược lại với video gốc để chỉnh sửa các sai lệch. Kết quả thu được là một cảnh 3D có thể chỉnh sửa hoàn toàn, cho phép di chuyển đồ nội thất và điều chỉnh ánh sáng linh hoạt.

---

## Phần 3 — Hacker News: E-commerce / Thiết kế đồ hoạ / Tạo video (24h qua)

Quét 1303 story trong 24h qua (Algolia) — 15 ứng viên đúng chủ đề, chọn 3 bài. Đã loại false positive: Stellantis trễ thanh toán nhà cung cấp (tin doanh nghiệp ô tô, không phải e-commerce kỹ thuật), 3D Graphics on NES (hack phần cứng, không phải thiết kế), "Hacker News in 2026" (chỉ khớp từ "poster").

### 1. [Video] How Higgsfield built a fast-growing business around AI video
Higgsfield — công ty AI video mới 3 năm tuổi — đang chuẩn bị chốt vòng gọi vốn định giá khoảng 15 tỷ USD (gần gấp 3 chỉ trong 4 tháng) và đạt run-rate doanh thu 333 triệu USD/năm sau một năm, theo phỏng vấn CTO Yerzat Dulat trên TechCrunch. Bước ngoặt của họ là bỏ app mobile tiêu dùng để xây nền tảng desktop cho nhà sáng tạo chuyên nghiệp, học mô hình Pixar (kỹ sư ML ngồi cùng giám đốc sáng tạo), cho ra Higgsfield DoP (kiểm soát camera trong AI video) và model ảnh Soul cho thời trang/editorial. Hiện doanh nghiệp chiếm ~60% doanh thu với net revenue retention 12 tháng vượt 280% — có khách nâng từ gói $99/tháng lên hợp đồng enterprise $12 triệu trong 5 tháng. Nhà đầu tư gồm Nvidia, Goldman Sachs Alternatives, DST Global và Tribe Capital; công ty đặt mục tiêu tiến tới AI video realtime.
- **Score:** 1 điểm · 0 bình luận
- **Bài gốc:** [techcrunch.com](https://techcrunch.com/2026-12-16/how-higgsfield-built-a-fast-growing-business-around-ai-video/) · [HN](https://news.ycombinator.com/item?id=50933817)

### 2. [Design] Show HN: Evatype — English Fonts Derived from Neon Genesis Evangelion
Evatype là bộ 9 font tiếng Anh tái dựng toàn bộ phần chữ (title card, eyecatch, logo, bảng điện tử đếm ngược…) từ anime Neon Genesis Evangelion, kèm CSS nhúng một dòng (`eva.css`) dựng hiệu ứng CRT: glow, grain, scanline, LED meter. Bộ font covers nhiều kiểu — từ masthead đứng dày (EVA Genesis), sans hẹp (Eyecatch), serif nén (Finale/Rebuild) đến font giao diện vuông rộng kiểu hệ thống MAGI (Relay) — ASCII only, giấy phép SIL OFL 1.1, mã nguồn trên GitHub, là fan project không chính thức lấy cảm hứng từ hồ sơ Fonts In Use của Evangelion. Bài nhận 6 điểm với 5 lượt thảo luận trên HN.
- **Score:** 6 điểm · 5 bình luận
- **Bài gốc:** [evatype.dev](https://evatype.dev/) · [HN](https://news.ycombinator.com/item?id=50937635)

### 3. [E-commerce] Show HN: I built a tool to help Shopify stores sell slow-moving inventory
StockGone nhắm vào nỗi đau tồn kho chậm luân chuyển của các shop Shopify: store nhập URL, AI của họ tự soạn mẫu quảng cáo Facebook/Instagram cho các sản phẩm ế, gửi ngân sách đề xuất qua email trong 12 giờ, và toàn quyền chạy/quản lý campaign sau khi chủ shop duyệt. Mô hình thu phí "chỉ trả khi có doanh số" — free thiết kế + setup, StockGone hưởng 3% trên doanh số từ ads (chi phí Meta ads trả trực tiếp cho Meta), chủ shop giữ 97% mỗi đơn. Trang có ví dụ campaign thật (chi phí $12–70/campaign gồm ad spend + phí 3%) và hỗ trợ kết nối tracking với chuyên viên performance marketing.
- **Score:** 1 điểm · 0 bình luận
- **Bài gốc:** [stockgone.app](https://stockgone.app/) · [HN](https://news.ycombinator.com/item?id=50937514)

---

## Phần 4 — GitHub Trending Top 3 (chống lặp 3 ngày)

Đã bỏ qua 3 repo top đầu vì trùng bản tin 3 ngày gần nhất: openai/plugins, shanraisshan/claude-code-best-practice, danieldaeschle/rusty-teams.

1. **[mattpocock/skills](https://github.com/mattpocock/skills)** — "Skills for Real Engineers. Straight from my .agents directory." · Ngôn ngữ: Shell · Tổng sao: 350.855 · Hôm nay: +1.347 ⭐ (đứng #2 trending)
2. **[google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)** — Skills for the Gemini API, SDK and model/agent interactions · Ngôn ngữ: Python · Tổng sao: 5.957 · Hôm nay: +265 ⭐ (đứng #4 trending)
3. **[gofiber/fiber](https://github.com/gofiber/fiber)** — ⚡️ Express inspired web framework written in Go · Ngôn ngữ: Go · Tổng sao: 40.975 · Hôm nay: +385 ⭐ (đứng #6 trending)
