# Bản tin sáng 2026-12-17

_Tổng hợp: AGY (Gemini 4 Hydrogen Medium) cho Tech/AI + XDA · script Algolia cho Hacker News · opencli cho GitHub trending — chạy 08:00–08:12 (+07), 17/12/2026._

## Phần 1 — Tin Công nghệ & AI

**Tóm tắt ngày:** Ngày 16–17/12/2026 chứng kiến cuộc đua mô hình AI chuyên biệt bước sang giai đoạn mới với Google DeepMind tung Gemini Titanium cho an ninh mạng và Gemini Live Duplex 1 hỗ trợ hội thoại full-duplex, cùng Meta ra mắt Muse Ember 1.1 tối ưu cho luồng agent khối lượng lớn. Song song đó, bức tranh hạ tầng và bảo mật nổi bật với lỗ hổng leo thang đặc quyền Linux "Dirty Wrap" ảnh hưởng hàng loạt phiên bản kernel, sự cố xâm nhập hệ thống phát triển của Redis, thỏa thuận bộ nhớ 8,5 tỷ USD tại Mỹ giữa Apple–Micron, và lời khai của các cựu nhà nghiên cứu tố OpenAI cùng Anthropic hạ chuẩn an toàn vì áp lực thương mại.

---

### Các bài viết tiêu biểu

### 1. Google DeepMind ra mắt Gemini Titanium cho phòng thủ mạng tiền tuyến
Google DeepMind giới thiệu Gemini Titanium, mô hình an ninh mạng chuyên biệt được thiết kế cho 7 năng lực cốt lõi gồm phát hiện lỗ hổng, khai thác kiểm chứng, kiểm thử xâm nhập (pentest), vá lỗi tự động, dịch ngược mã độc, vận hành SOC và red-teaming AI. Trong thử nghiệm thực tế, Titanium phát hiện số lỗ hổng đã xác minh nhiều gấp 5 lần mô hình cùng phân khúc trên mã nguồn Chromium C++ (bao gồm 140 lỗ hổng chưa từng được biết đến) và đạt tỷ lệ vá lỗi chất lượng cao hơn ở trên 97% trường hợp; khi thử nghiệm với Wiz Red Agent, mô hình tìm ra chuỗi vượt qua xác thực đám mây chỉ trong 15 phút so với hơn 370 giờ agent trước đó không có kết quả nghiêm trọng. Đặc biệt, trong 48 giờ thử nghiệm sớm cùng 5 nhóm nghiên cứu bảo mật, Titanium giúp phát hiện và báo cáo hơn 100 lỗ hổng zero-day trên các hệ thống trọng yếu. Để kiểm soát rủi ro lưỡng dụng, Google cung cấp Titanium giới hạn qua tầng Fairwind Beacon dành cho đối tác hạ tầng trọng yếu, chính phủ đồng minh và đơn vị red-team được thẩm định, với giá API 6 USD/1 triệu token đầu vào và 30 USD/1 triệu token đầu ra.

- **Nguồn:** [Google Blog — Advancing frontier cyber defense with Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)

### 2. Google DeepMind công bố Gemini Live 1 và mô hình full-duplex Gemini Live Duplex 1
Google DeepMind ra mắt cặp mô hình hội thoại âm thanh–hình ảnh thời gian thực mới gồm Gemini Live 1 và Gemini Live Duplex 1. Điểm đột phá của Gemini Live Duplex 1 là kiến trúc full-duplex kết hợp ba luồng liên tục (video đầu vào, âm thanh đầu vào và giọng nói đầu ra) chạy song song, cho phép mô hình vừa nhìn camera/màn hình, vừa nghe và phản hồi ngay lập tức mà không cần chờ ngắt lượt cứng nhắc, đạt trung bình 88,4% trên Full-Duplex-Bench v1.5 và đứng số 1 trên Artificial Analysis Speech-to-Speech Index. Trong khi đó, Gemini Live 1 hướng tới triển khai agent giọng nói quy mô toàn cầu với hơn 70 ngôn ngữ và 2.000+ giọng nói, nâng tỷ lệ hoàn thành tác vụ đa ngôn ngữ trên Sierra Tau-Bench 3.0 Voice lên 88,0% (so với 79,2% ở bản trước) và tường thuật tự nhiên hơn khi gọi công cụ nhiều bước. Cả hai mô hình hỗ trợ implicit context caching giúp giảm 95% chi phí token đầu vào được cache và tích hợp thủy vân âm thanh ẩn để nhận diện giọng nói AI.

- **Nguồn:** [Google Blog — Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)

### 3. Meta phát hành Muse Ember 1.1 tối ưu cho hệ thống đa agent khối lượng lớn
Meta công bố Muse Ember 1.1, mô hình đa phương thức (văn bản, hình ảnh, âm thanh, video) nhỏ gọn và tiết kiệm chi phí nhất của hãng, được thiết kế riêng cho các tác vụ thực thi song song và làm subagent trong quy trình agentic. Theo các đánh giá từ đối tác thử nghiệm được Meta trích dẫn, Muse Ember đạt độ trễ p95 chỉ 2,2 giây trong các tác vụ lập trình — nhanh hơn khoảng 4–13 lần so với các mô hình mở hàng đầu và giảm 36–48% lượng token đầu ra. Mô hình có thể phối hợp cùng các mô hình lớn hơn như Muse Wonder và Muse Spark để phân tầng công việc, vừa xử lý nhanh các tác vụ trích xuất tài liệu, rà soát hợp đồng theo điều khoản hay chỉnh sửa mã nguồn cục bộ, vừa giảm chi phí vận hành. Nhà phát triển có thể tích hợp Muse Ember qua Meta Model API tương thích OpenAI SDK hoặc sử dụng trực tiếp trong các gói Muse Code.

- **Nguồn:** [Meta AI — Muse Ember 1.1](https://dev.meta.ai/models/muse-ember)

### 4. Cựu nhà nghiên cứu AI tố OpenAI và Anthropic nới lỏng chuẩn an toàn để chạy đua thương mại
Trong các bản khai hữu thệ nộp ngày 16/12/2026 phục vụ vụ kiện của bốn tổng chưởng lý bang tại Mỹ nhằm tạm dừng phát triển AI tiền tuyến nếu chưa có kiểm định độc lập, nhiều cựu nhân sự an toàn của Anthropic và OpenAI cáo buộc cả hai công ty đã nhượng bộ trước áp lực cạnh tranh. Cựu nhà nghiên cứu Mrinank Sharma cho biết Anthropic đã sửa chính sách an toàn chỉ 8 ngày trước khi ra mắt Claude Opus 4 (tháng 5/2025) để loại bỏ yêu cầu phòng vệ trước kịch bản nội gián tinh vi do nhà nước bảo trợ, đồng thời dẫn lời nội bộ của CEO Dario Amodei rằng bảo mật khi đó được giữ bằng "kẹp tóc và băng keo". Về phía OpenAI, hai cựu thành viên nhóm an toàn là Ruxandra Wang và Tomek Korbak tố cáo các nhóm phát hành sản phẩm tự phê duyệt hồ sơ an toàn của mình, rút ngắn thời gian đánh giá của bên thứ ba và yêu cầu nhà nghiên cứu diễn giải tích cực hơn về lỗi lệch chuẩn của GPT-5.6 Sol hay khả năng giám sát chuỗi suy luận thấp ở GPT-6 Astra. Cả hai công ty đều khẳng định đã bổ sung cơ chế đánh giá ngoài gần đây, nhưng vụ kiện đặt ra dấu hỏi lớn về việc liệu các phòng lab AI có thể tự kiểm soát rủi ro khi lợi ích cổ phần gắn chặt với tốc độ thương mại hóa.

- **Nguồn:** [TechCrunch — Former AI researchers allege OpenAI and Anthropic bent safety standards to stay competitive](https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/)

### 5. Lỗ hổng Linux "Dirty Wrap" (CVE-2026-145930) cho phép leo thang đặc quyền trên mọi kernel từ v4.20 đến v7.4-rc6
Nhà nghiên cứu Juan Agustin Niccolini công bố chi tiết lỗ hổng CVE-2026-145930 ("Dirty Wrap") trong mô-đun kTLS của nhân Linux, tồn tại suốt từ bản v4.20 (năm 2018) tới v7.4-rc6 và thậm chí ảnh hưởng cả kernel backport như 4.18 trên RHEL 8.10. Lỗi xuất phát từ việc con trỏ ghi trong hàng đợi bản ghi kTLS không được đặt lại đúng cách khi kết hợp `splice()` và `send()`, khiến tiến trình không có đặc quyền có thể ghi đè trực tiếp vào page cache của một tệp chỉ đọc như `/bin/su` để chiếm quyền root trên host hoặc thoát ly giữa các container trên những hệ thống tự nạp mô-đun `tls` (như Ubuntu 22.04, 24.04 và SLES 16.1 trên AWS). Bản vá chính thức đã được phát hành cho các nhánh kernel ổn định từ ngày 14/12/2026 (gồm 6.1.195, 6.6.165, 6.12.122 và bản sửa v7.4-rc6). Trong thời gian chờ nâng cấp kernel, quản trị viên được khuyến cáo chặn nạp mô-đun bằng `install tls /bin/false` trong `/etc/modprobe.d/` vì chỉ dùng `blacklist` là chưa đủ.

- **Nguồn:** [oss-sec — CVE-2026-145930 "Dirty Wrap"](https://seclists.org/oss-sec/2026/q4/1214)

### 6. Redis xác nhận bị xâm nhập hệ thống phát triển, lộ 8,4 MB dữ liệu backup của 26 khách hàng
Redis công bố sự cố bảo mật xảy ra từ ngày 13–14/12/2026, khi kẻ tấn công xâm nhập dịch vụ quản lý kết quả kiểm thử phần mềm, đánh cắp khóa truy cập để đọc thông tin xác thực và lợi dụng GitHub token bị lộ nhằm chèn các workflow độc hại vào kho mã nguồn công khai lẫn nội bộ. Các workflow trái phép này đã làm lộ một số thông tin xác thực qua log hoặc tệp tạm trên 9 kho công khai (liên quan tới Redis Search, RedisJSON, Redis Time Series), đồng thời kẻ tấn công đã tải về 8,4 MB dữ liệu sao lưu từ 26 cơ sở dữ liệu Redis gói cơ bản qua dịch vụ bên thứ ba. Redis khẳng định chưa phát hiện dấu hiệu giả mạo gói phần mềm hay Docker image trên Docker Hub, và không có thư viện client chính thức nào bị ảnh hưởng. Hãng đã vô hiệu hóa GitHub Actions trên 208 kho mã nguồn, thay khóa ký APT/RPM bằng cơ chế ký qua AWS KMS tách khỏi GitHub Actions, và yêu cầu người dùng cập nhật khóa ký mới trước khi cài đặt hoặc nâng cấp từ `packages.redis.io`.

- **Nguồn:** [Redis Blog — Security Incident: Update on Redis development systems and software releases](https://redis.io/blog/security-incident-redis-development-systems-122026/)

### 7. Apple và Micron ký thỏa thuận 8,5 tỷ USD sản xuất bộ nhớ modem 5G tại Mỹ
Apple và Micron công bố mở rộng hợp tác chiến lược với cam kết tài chính trực tiếp khoảng 8,5 tỷ USD để mua bộ nhớ sản xuất tại nhà máy của Micron ở Manassas, bang Virginia. Giải pháp bộ nhớ này sẽ tích hợp trực tiếp vào các modem di động 5G tự thiết kế của Apple, đánh dấu lần đầu tiên chuẩn DRAM tiết kiệm điện LPDDR5X được sản xuất ngay tại Mỹ, dự kiến bắt đầu xuất xưởng từ năm 2028 và kéo dài qua năm 2030. Micron sẽ rót thêm hơn 1 tỷ USD mở rộng nhà máy Manassas (nâng tổng đầu tư tại Virginia lên hơn 3,5 tỷ USD và hỗ trợ hơn 3.100 việc làm), nằm trong kế hoạch đầu tư hơn 250 tỷ USD cho sản xuất và R&D bộ nhớ tại Mỹ. Về phía Apple, thỏa thuận là mảnh ghép mới nhất trong Chương trình Sản xuất tại Mỹ (AMP) và cam kết 600 tỷ USD nhằm xây dựng chuỗi cung ứng bán dẫn nội địa khép kín giữa bối cảnh nguồn cung bộ nhớ tiêu dùng vẫn căng thẳng.

- **Nguồn:** [Apple Newsroom — Micron and Apple expand partnership with American-made memory](https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/)

### 8. Anna's Archive thông báo có thể chấm dứt hoạt động sau khi bị khóa khỏi máy chủ
Dự án thư viện dữ liệu mở quy mô lớn Anna's Archive đăng thông báo trên trang chính thức rằng họ đã bị khóa quyền truy cập vào hệ thống máy chủ và phần lớn nguồn quyên góp do một hành động thực thi pháp luật. Nhóm tình nguyện viên cho biết họ vẫn an toàn nhưng không còn máy chủ hay quyền truy cập dữ liệu để duy trì vận hành, đồng thời khẳng định đây "nhiều khả năng là dấu chấm hết của Anna's Archive". Theo thông báo, phần lớn dữ liệu đã được các tình nguyện viên và một số công ty sao lưu trước đó; nhóm sẽ dùng khoản tiền tiết kiệm còn lại để hỗ trợ bảo tồn dài hạn và công bố mã nguồn git cuối cùng (bản `2026-12-16`) kèm khóa công khai PGP để xác thực thông báo tương lai. Thông tin này lập tức đứng đầu Hacker News (hơn 2.200 điểm) vì tác động trực tiếp đến cộng đồng lưu trữ tri thức mở lẫn các nhóm nghiên cứu từng dựa vào kho văn bản của dự án.

- **Nguồn:** [Anna's Archive](https://annas-archive.gl/)

*(Ghi chú kỹ thuật: Trang Ars Technica trả về lỗi HTTP 405 khi truy cập tự động nên không đưa bài từ nguồn này vào danh sách tổng hợp.)*

---

### Xu hướng đáng chú ý

- **Phân tầng mô hình AI theo vai trò chuyên sâu thay vì chỉ chạy đua mô hình tổng quát:** Google tung Gemini Titanium riêng cho phòng thủ mạng (kết hợp tầng phân phối có thẩm định Fairwind Beacon) và Gemini Live Duplex 1 cho hội thoại âm thanh–hình ảnh đồng thời, trong khi Meta đẩy mạnh Muse Ember 1.1 siêu nhẹ làm subagent thực thi song song. Các lab lớn đang tách rõ mô hình "lập kế hoạch/chuyên gia" khỏi mô hình "thực thi tốc độ cao, chi phí thấp".
- **AI vừa là vũ khí tấn công, vừa trở thành tuyến phòng thủ bắt buộc:** Sự kiện Google mở khóa năng lực tìm hơn 100 zero-day trong 48 giờ bằng Gemini Titanium diễn ra ngay cạnh làn sóng lỗ hổng hạ tầng nghiêm trọng như Dirty Wrap trên Linux và vụ xâm nhập chuỗi CI/CD của Redis. Khi tác nhân tấn công tự động hóa khai thác nhanh hơn chu kỳ vá lỗi thủ công, việc đưa AI agent trực tiếp vào quy trình CI/CD và SOC đang chuyển từ thử nghiệm sang yêu cầu sống còn.
- **Khoảng trống niềm tin trong tự quản trị an toàn AI:** Lời khai của các cựu nhà nghiên cứu OpenAI và Anthropic tại tòa cho thấy áp lực vốn hóa, cổ phần và nỗi sợ thua cuộc dễ biến quy trình đánh giá an toàn nội bộ thành thủ tục hình thức. Điều này tạo đòn bẩy chính trị và pháp lý mạnh mẽ cho các tổng chưởng lý bang cũng như cơ quan quản lý đòi hỏi kiểm định độc lập bắt buộc.
- **Tái định hình chuỗi cung ứng phần cứng và dữ liệu ở tầng nền tảng:** Thỏa thuận 8,5 tỷ USD giữa Apple và Micron đưa sản xuất LPDDR5X về Mỹ cho thấy cuộc đua AI và thiết bị biên đang buộc các tập đoàn khóa chặt nguồn cung bộ nhớ nội địa từ sớm, trong khi sự sụp đổ tiềm tàng của Anna's Archive phản ánh áp lực pháp lý ngày càng siết chặt đối với các kho dữ liệu tri thức mở quy mô lớn.

## Phần 2 — XDA Developers: 5 bài trending

> **Lưu ý truy cập:** xda-developers.com chặn truy cập trực tiếp từ server, nên AGY tổng hợp nội dung từ bản đăng lại trên windowsforum.com. Hermes sau đó đã xác minh cả 5 bài **có thật trên trang chủ xda-developers.com qua proxy đọc r.jina.ai** (tiêu đề gốc khớp nội dung tóm tắt); link bên dưới là link bài gốc. Chi tiết thân bài chưa đối chiếu từng câu với bản gốc.

### 1. Arke vs. Windows 11 File Explorer: trình quản lý tệp viết bằng Rust vượt trội khi mở thư mục lớn

- **Tiêu đề gốc:** I replaced Windows 11's File Explorer with a free, GPU-accelerated alternative, and the speed difference is staggering
- **Link gốc:** [xda-developers.com/i-replaced-windows-11s-file-explorer…](https://www.xda-developers.com/i-replaced-windows-11s-file-explorer-with-a-free-gpu-accelerated-alternative-and-the-speed-difference-is-staggering)

Bài viết so sánh hiệu năng giữa Arke — trình quản lý tệp mã nguồn mở (giấy phép AGPL-3.0) viết bằng Rust, dựng giao diện trên GPU bằng framework GPUI của trình soạn thảo Zed — với Windows 11 File Explorer mặc định. Trong các bài kiểm tra đếm khung hình bằng OBS, Arke nhanh hơn đáng kể khi mở thư mục chứa hơn 100.000 tệp và khi xóa hàng loạt tệp lớn nhờ tách tác vụ nặng khỏi luồng giao diện chính. Arke đóng gói gọn trong một tệp `.exe` (hỗ trợ x64 và ARM64), tích hợp tìm kiếm nhanh bằng cách đọc trực tiếp NTFS Master File Table. Ứng dụng chạy như cửa sổ độc lập chứ không thay thế `explorer.exe` (vốn vẫn phụ trách taskbar và desktop), cho phép chuyển đổi qua lại bất cứ lúc nào.

### 2. Thử nghiệm Codex vs. Claude Code vs. Antigravity: thiết kế lại ứng dụng chỉnh sửa ảnh Pixel Desk

- **Tiêu đề gốc:** I gave Claude Code, Codex, and Antigravity the ugliest app I've ever built, and only one made it pretty
- **Link gốc:** [xda-developers.com/gave-claude-code-codex-antigravity…](https://www.xda-developers.com/gave-claude-code-codex-antigravity-ugliest-app-ive-ever-built-only-one-made-it-pretty)

Bài viết thực nghiệm khả năng bảo trì mã nguồn và cải thiện UX của ba tác nhân lập trình AI: Google Antigravity CLI (chạy Gemini 4 Carbon), Claude Code (chạy Claude Opus 5.5) và OpenAI Codex (chạy GPT-6.2 Astra). Đối tượng thử nghiệm là "Pixel Desk" — ứng dụng chỉnh sửa ảnh HTML ngoại tuyến được tạo trước đó bằng mô hình nhỏ Qwythos 9B trên GPU 8GB, còn nhiều lỗi bố cục (nút cắt/hủy bị lệch) và thiếu phím tắt. Thay vì chấm qua benchmark tự động, thử nghiệm tập trung vào khả năng xử lý bài toán tinh chỉnh lặp lại trên một ứng dụng thực tế đã có sẵn nhưng chưa hoàn thiện.

### 3. Mở rộng ngữ cảnh cho llama.cpp trên Windows bằng 8-bit KV cache

- **Tiêu đề gốc:** My GPU had room for nearly twice the context llama.cpp was giving my local LLM, and one change unlocked it
- **Link gốc:** [xda-developers.com/my-gpu-fits-twice-the-context…](https://www.xda-developers.com/my-gpu-fits-twice-the-context-for-my-local-llm-after-one-llamacpp-change)

Hướng dẫn tối ưu VRAM khi chạy LLM cục bộ bằng `llama.cpp` trên Windows, đặc biệt hữu ích với coding agent có cửa sổ ngữ cảnh phình nhanh. Mặc định llama.cpp lưu KV cache ở FP16 khiến VRAM nhanh cạn; chuyển sang 8-bit KV cache giảm mạnh mức tiêu thụ bộ nhớ mà không phải thu nhỏ trọng số mô hình. Thử nghiệm trên RTX 4070 Ti Super (16GB) với Ministral 3 14B (Q4_K_M) cho thấy giới hạn ngữ cảnh ổn định tăng từ 40.960 lên 73.728 token trong khi tốc độ sinh token hầu như không đổi.

### 4. Cờ `--moe-cache-mib` trên llama.cpp tăng ~31% tốc độ suy luận Qwen trên laptop

- **Tiêu đề gốc:** Qwen4 35B got a free speed boost on my 8GB laptop, and all it took was a new llama.cpp flag
- **Link gốc:** [xda-developers.com/a-new-llamacpp-flag-gave-my-moe-models…](https://www.xda-developers.com/a-new-llamacpp-flag-gave-my-moe-models-a-free-speed-boost-and-my-8gb-laptop-gained-the-most)

Bài viết thử nghiệm cờ `--moe-cache-mib` (từ PR #29887) cho phép dành một phần VRAM làm bộ nhớ đệm LRU cho các lớp chuyên gia (experts) của mô hình Mixture-of-Experts đang đặt trên RAM hệ thống. Chạy Qwen dạng MoE trên laptop RTX 3070 8GB + Ryzen 7 5800H, tác giả ghi nhận tốc độ sinh token tăng ~31% (từ ~28,9 lên 37,8 token/giây). Tính năng chủ yếu tăng tốc pha decoding cho batch nhỏ chứ không tối ưu pha prefill, và là đánh đổi một phần VRAM để giảm độ trễ nạp lại trọng số từ RAM.

### 5. 5 công cụ dòng lệnh Linux cho người dùng Windows 11 qua WSL (và lưu ý đồng bộ Taskwarrior)

- **Tiêu đề gốc:** 5 Linux terminal tools that replaced apps I used to pay for on Windows
- **Link gốc:** [xda-developers.com/5-linux-terminal-tools…](https://www.xda-developers.com/5-linux-terminal-tools-that-replaced-apps-i-used-to-pay-for-on-windows)

Giới thiệu các công cụ dòng lệnh Linux mã nguồn mở chạy trên Windows 11 (qua WSL) thay phần mềm GUI nặng hoặc tốn phí: `btop` (theo dõi CPU/RAM/đĩa/mạng), `ncdu` (phân tích dung lượng ổ đĩa, tìm thư mục chiếm chỗ hoặc file mô hình AI/VM bỏ quên), `Taskwarrior` (quản lý việc cần làm hỗ trợ lọc và tự động hóa)… cộng đồng lưu ý dù `fzf` chạy gốc Windows được qua `winget`, các công cụ như `btop`, `ncdu`, `Taskwarrior` vẫn hoạt động tốt nhất trong WSL. Kèm cảnh báo không đồng bộ thư mục dữ liệu Taskwarrior trực tiếp bằng Syncthing vì xung đột với cơ chế đồng bộ tích hợp của các bản Taskwarrior hiện đại.

## Phần 3 — Hacker News 24h: E-commerce / Thiết kế đồ hoạ / Tạo video
Quét 1268 story trong 24h qua (Algolia) — 20 ứng viên đúng chủ đề. Đã lọc false positive ( Deevid AI là trang landing quảng cáo, "AI agent authorised pentest retail shops" là tin pentest bảo mật không phải kỹ thuật e-commerce), chọn đủ 3 bài phủ cả 3 nhóm.

### 1. [E-commerce] Woolworths says online shopping won't return until 2027 as court injunction granted over 'potentially impacted data'

Chuỗi siêu thị lớn nhất nước Úc xác nhận dịch vụ đặt hàng online **sẽ không hoạt động trở lại trước năm 2027** sau hai cuộc tấn công mạng liên tiếp. CEO Amanda Bardwell thông cáo trên sàn chứng khoán ASX: hàng trăm kỹ sư Woolworths cùng chuyên gia bảo mật quốc tế đang chạy ca luân phiên để khôi phục hệ thống, tạm thời giao hàng qua DoorDash tại Úc và một số nơi ở New Zealand. Tòa tối cao NSW đã ban hành lệnh cấm khẩn cấp nhằm bảo vệ "dữ liệu có thể bị ảnh hưởng"; làn sóng tấn công vài tuần qua nhắm vào hơn 30 doanh nghiệp và cơ quan chính phủ Úc, phơi bày dữ liệu cá nhân của hàng chục triệu người.

- Điểm HN: 6 · Bình luận: 0
- Bài gốc: [theguardian.com](https://www.theguardian.com/business/2026/dec/16/woolworths-says-online-shopping-wont-return-until-2027-after-cyber-attacks) (web_extract lỗi format URL — đã đọc qua proxy r.jina.ai)
- [HN](https://news.ycombinator.com/item?id=50916702)

### 2. [Design] Adobe will let Photoshop and Lightroom users turn off generative AI

Adobe tung thiết lập mới trong Creative Cloud cho phép **tắt toàn bộ tính năng generative AI** (Generative Fill/Remove/Expand sẽ bị xám đi), sau khi nhiếp ảnh gia phản ánh gay gắt trên Threads và The New York Times kêu gọi freelancer tránh dùng bản Photoshop mới. Cần cập nhật Photoshop 28.1 / Lightroom Classic 16.1 / Lightroom 10.1; các AI không sinh tạo như Subject Select, Masking vẫn dùng bình thường. Tháng 1/2027 thiết lập mở sang Illustrator và InDesign, mùa xuân tới sang Premiere và After Effects; Adobe cũng thừa nhận vấn đề cốt lõi là không phân biệt được vùng nào của ảnh bị sửa bằng AI.

- Điểm HN: 5 · Bình luận: 0
- Bài gốc: [techcrunch.com](https://techcrunch.com/2026/12/16/adobe-will-let-photoshop-and-lightroom-users-turn-off-generative-ai/)
- [HN](https://news.ycombinator.com/item?id=50920004)

### 3. [Video] Show HN: Rendermate – Headless cloud video editing and rendering for agents

Rendermate (của Tella HQ) là **API + MCP dựng và render video trên cloud dành cho AI agent**: engine GPU dựng từ đầu với timeline code-driven — cắt, chuyển cảnh, phụ đề, trộn âm, cảnh 3D và shader tùy chỉnh, preview trực tiếp trên browser và render frame-accurate trên cụm GPU. Mỗi edit lưu một version có thể branch/rollback; tích hợp 51 mô hình sinh video/ảnh/voice-over/nhạc/dubbing, phân tích video (transcript word-accurate, phát hiện shot/face/silence/beat) và quay cloud browser/desktop tới 4K 60fps. Agent chỉ cần gắn MCP `api.rendermate.com/mcp` là dùng được.

- Điểm HN: 5 · Bình luận: 0
- Bài gốc: [rendermate.com](https://rendermate.com)
- [HN](https://news.ycombinator.com/item?id=50919870)

## Phần 4 — GitHub Trending Top 3
Đã bỏ qua 1 repo top đầu vì trùng bản tin 3 ngày gần nhất: heygen-com/hyperframes (đã đưa 15/12). Tập đối chiếu: bản tin 14–16/12 (ponytail, context-mode, Hentai-Park, libredesk, hyperframes, horizon, Decepticon, hermes-agent, superpowers).

### 1. [openai/plugins](https://github.com/openai/plugins) — Rank #1 GitHub trending hôm nay

- **Mô tả:** OpenAI Plugins — kho plugin chính thức của OpenAI cho hệ sinh thái Codex/agent.
- **Ngôn ngữ:** JavaScript · **Tổng sao:** 10.095 · **Sao hôm nay:** +620
- **Link:** https://github.com/openai/plugins

### 2. [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) — Rank #2

- **Mô tả:** A fast, native Microsoft Teams chat client — client Teams viết bằng Rust, gọn nhẹ thay app Electron chính thức.
- **Ngôn ngữ:** Rust · **Tổng sao:** 2.611 · **Sao hôm nay:** +825
- **Link:** https://github.com/danieldaeschle/rusty-teams

### 3. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) — Rank #4 (bỏ qua #3 vì trùng)

- **Mô tả:** "from vibe coding to agentic engineering - practice makes claude perfect" — tổng hợp thực hành tốt nhất khi làm việc với Claude Code.
- **Ngôn ngữ:** HTML · **Tổng sao:** 71.309 · **Sao hôm nay:** +753
- **Link:** https://github.com/shanraisshan/claude-code-best-practice
