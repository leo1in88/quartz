# Bản tin sáng 2026-12-07

> Bản tin tổng hợp 4 phần: Tech/AI (AGY · Gemini 4 Hydrogen Medium), XDA trending (AGY), Hacker News theo chủ đề (Algolia scan 24h), GitHub trending (opencli, đã lọc trùng 3 ngày).

## Phần 1 — Tin Công nghệ & AI

Hôm nay bức tranh công nghệ và AI nổi bật với sự chuyển dịch từ "cơn sốt tạo ứng dụng/bộ nhớ phức tạp" sang tính thực dụng, kiểm chứng hình thức (Lean 4) và phòng thủ hạ tầng: các lab hàng đầu cảnh báo lỗ hổng toán học nền tảng của mật mã internet, trong khi ngành AI chứng kiến cả bước tiến tự động hóa chứng minh toán học lẫn làn sóng thanh lọc các startup vibe-coding.

---

### 1. OpenAI và Anthropic ra tuyên bố chung về lỗ hổng mật mã học do AI phát hiện

Trong quá trình thử nghiệm các mô hình frontier chưa phát hành, nhóm nghiên cứu tại OpenAI và Anthropic đã độc lập phát hiện những điểm yếu tồn tại sẵn trong nền tảng toán học của một số thuật toán mật mã đang bảo vệ internet hiện nay. Hai công ty khẳng định các phát hiện này không ảnh hưởng đến chuẩn hậu lượng tử (post-quantum cryptography) của NIST và chưa gây ra mối đe dọa tức thời cho công chúng, nhưng đã lập tức báo cáo và phối hợp chặt chẽ với chính phủ Mỹ (liên quan đến thông báo ngày 2/12 của NSA). Để phòng ngừa rủi ro dài hạn, cả OpenAI và Anthropic quyết định đẩy nhanh lộ trình chuyển đổi hệ thống nội bộ sang mật mã hậu lượng tử từ kế hoạch nhiều năm xuống hoàn thành trong nửa đầu năm 2027, với các hệ thống trọng yếu hoàn tất sớm hơn. Hai hãng cũng hạn chế quyền truy cập vào kết quả nghiên cứu, không công bố phương pháp khai thác và siết chặt hàng rào bảo vệ trên các mô hình thương mại lẫn nội bộ để ngăn việc dùng AI phát triển công cụ tấn công mật mã.

- Nguồn: [OpenAI](https://openai.com/index/joint-statement-recent-advances-cryptography) | [Anthropic](https://www.anthropic.com/news/joint-statement-cryptography) | [TechCrunch](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/)

### 2. Google DeepMind phát hành `formal-papers`: kho bài báo toán học & KHMT được AI chính thức hóa sang Lean 4

Google DeepMind vừa công khai bộ dự án mã nguồn mở `formal-papers` trên GitHub, bao gồm thư viện dùng chung `PaperLib` và 42 repository chia theo từng giai đoạn lịch sử (từ `pre1500` đến `formal-papers-2026`). Toàn bộ các bài báo toán học, khoa học máy tính trong kho này được hệ thống AI tự động dịch sang ngôn ngữ chứng minh hình thức Lean 4 và biên dịch vượt qua kiểm tra của kernel Lean mà không dùng placeholder `sorry` (`warn.sorry = true`, `warningAsError = true`). Để xử lý các định lý lớn chưa có sẵn nền tảng lý thuyết trong Mathlib, `PaperLib` giới thiệu cơ chế `megatheorem` gắn nhãn axiom riêng tư (`@[megatheorem]`) giúp theo dõi chính xác chuỗi phụ thuộc và tự động gỡ phụ thuộc khi định lý nền được chứng minh sau này. Tuy nhiên, DeepMind nhấn mạnh đây là dữ liệu thử nghiệm ("Expect Mistakes"): việc Lean biên dịch thành công chỉ đảm bảo tính nhất quán logic nội bộ chứ chưa tự động bảo chứng rằng phát biểu hình thức đã phản ánh đúng ý nghĩa của bài báo gốc.

- Nguồn: [GitHub — google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers)

### 3. "The Bitter Lesson" cho bộ nhớ Agent: Tìm kiếm SQL/FTS5 trên log thô vượt trội hệ thống nén chuyên biệt

Bài nghiên cứu từ Hatchery chỉ ra rằng việc nén và chưng cất ký ức hội thoại thành fact/graph (như cách làm của Mem0, Mastra hay các hệ thống tóm tắt nền) thường làm mất thông tin quan trọng vì hệ thống phải đoán trước truy vấn tương lai. Thay vào đó, chỉ cần cho agent chạy truy vấn SQL và tìm kiếm toàn văn SQLite FTS5 trực tiếp trên nhật ký sự kiện thô bất biến (immutable event log), hệ thống đã đạt hoặc vượt các bộ nhớ chuyên biệt trên mọi benchmark lớn như DolphinBench (85,7% với chi phí 4,73 USD, bằng 1/20 chi phí của Mem0 ở mức 70,7%), LongMemEval V1 và BEAM tới 10M token. Đáng chú ý, hiệu năng của cách tiếp cận log thô tỉ lệ thuận với độ thông minh của mô hình (Opus 5.5, GPT-6.1 Sol/Terra), còn bước "dreaming" tạo wiki nền hầu như chỉ giúp ích cho các mô hình nhỏ/trung bình và không mang lại lợi thế trên mô hình mạnh nhất. Từ kết quả này, tác giả đề xuất kiến trúc bộ nhớ 3 tầng giống phân cấp bộ nhớ máy tính: L0 (Hot Cache vật liệu hóa), L1 (Index dẫn hướng thông tin) và L2 (Event Log gốc không mất dữ liệu).

- Nguồn: [Hatchery Blog](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)

### 4. LLM UI Smells: Nhận diện và loại bỏ giao diện "rập khuôn AI"

Một bản hướng dẫn chi tiết trên GitHub Gist đang đứng top Hacker News phân tích lý do các mô hình ngôn ngữ lớn thường tạo ra giao diện "slop" giống hệt nhau: hội tụ phân phối về mẫu Tailwind/Dribbble giai đoạn 2019–2024, thiên lệch RLHF chuộng sự hào nhoáng bề mặt và rò rỉ ngữ cảnh prompt vào văn bản hiển thị cho người dùng. Tác giả liệt kê 8 "mùi" UI điển hình của AI như: lạm dụng nhãn monospace kiểu quân sự (`// 02 — CONFIGURATION MODULE`), badge trạng thái nhấp nháy vô nghĩa (`ACTIVE`, `SYSTEM READY`), nền gradient tím `#6366f1`, lồng card trong card thay vì dùng khoảng trắng, nhồi emoji vào nút/tiêu đề và câu chữ marketing sáo rỗng ("Supercharge", "Command center"). Ngay cả xu hướng "chống slop" (nền kem `#FBF9F5`, font serif kết hợp JetBrains Mono) cũng đang trở thành một cái bẫy rập khuôn bậc hai mới. Giải pháp cốt lõi được đúc kết theo nguyên tắc điện ảnh "The Motivated Move": mọi hiệu ứng, badge hay nhãn chữ chỉ được phép tồn tại nếu giúp người dùng định hướng, nhận biết thay đổi trạng thái hoặc thực hiện hành động chính.

- Nguồn: [GitHub Gist — LLM UI Smells](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb)

### 5. Startup vibe-coding Anything đóng cửa trình tạo app AI sau 1 năm đạt định giá 100 triệu USD

Startup Anything (San Francisco) vừa thông báo đóng cửa trình tạo ứng dụng AI của mình để chuyển hướng, chỉ hơn một năm sau khi gọi vốn 11 triệu USD ở mức định giá 100 triệu USD và từng chi 2 triệu USD mua tên miền `Anything.com`. Theo thông báo, trình chỉnh sửa app sẽ ngừng hoạt động vào ngày 11/12/2026, dịch vụ hosting tắt vào ngày 4/1/2027, và người dùng có hạn đến ngày 4/3/2027 để xuất toàn bộ mã nguồn, cơ sở dữ liệu hoặc chuyển sang đối thủ Replit trước khi dữ liệu bị xóa vĩnh viễn. Đồng thời, nền tảng triển khai AI agent Skydive mà công ty mới ra mắt hồi tháng 8 cũng dừng hoạt động cùng ngày 4/1/2027 và hoàn tiền credit chưa dùng. Diễn biến này nối tiếp ngay sau khi startup vibe-coding Ấn Độ Rocket đóng cửa vì hụt vòng gọi vốn, cho thấy áp lực cạnh tranh và bài toán doanh thu bền vững đang siết chặt nhóm sản phẩm tạo app bằng ngôn ngữ tự nhiên.

- Nguồn: [TechCrunch](https://techcrunch.com/2026/12/06/vibe-coding-startup-anything-shuts-down-its-ai-app-builder-a-year-after-reaching-100m-valuation/)

### 6. Bê bối điều tra xuất khẩu chip Nvidia: Cáo buộc can thiệp từ Bộ Thương mại Mỹ và phản ứng của Bộ Tư pháp

Theo điều tra của CBS News được The New Republic dẫn lại, các điều tra viên thuộc Cục Công nghiệp và An ninh (BIS — Bộ Thương mại Mỹ) đã tìm đến FBI sau khi cáo buộc Bộ trưởng Thương mại Howard Lutnick và Thứ trưởng Jeffrey Kessler nhiều lần trì hoãn hoặc làm đình trệ khoảng 50–60 cuộc điều tra liên quan đến đường dây tuồn chip Nvidia sang Trung Quốc, bao gồm cả công ty Megaspeed (từng mua 13 tỷ USD máy chủ Nvidia). Trước Thượng viện, CEO Nvidia Jensen Huang thừa nhận từng có quan hệ ngoài luồng với lãnh đạo Megaspeed Alice Huang, tiếp tục duy trì quan hệ đến đầu năm 2026 dù đã biết báo cáo buôn lậu chip từ tháng 5/2025, đồng thời tiết lộ Tổng thống Donald Trump và Phó Tổng thống JD Vance đã gọi điện động viên ông quay lại điều hành Nvidia sau thời gian ngắn rời chức. Tuy nhiên, xuất hiện trên các chương trình truyền hình Chủ nhật 6/12, Bộ trưởng Tư pháp Mỹ Todd Blanche tuyên bố chưa thấy bằng chứng Nvidia hay Jensen Huang phạm tội hình sự, cho rằng các bên trung gian đã "nói dối Nvidia" để đưa máy chủ vào Trung Quốc.

- Nguồn: [The New Republic](https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi) | [TechCrunch](https://techcrunch.com/2026/12/06/attorney-general-todd-blanche-doesnt-think-nvidia-committed-any-crimes/)

### 7. Bài học từ mạng lưới honeypot LLM: 426.832 request từ 11.312 IP trong 4 tuần

Nhóm nghiên cứu bảo mật Vectoral công bố kết quả vận hành một mạng lưới máy chủ mồi nhử (honeypot) giả lập LiteLLM, Ollama và vLLM bị cấu hình mở công khai trên internet trong 4 tuần từ cuối tháng 10/2026. Hệ thống ghi nhận request độc hại đầu tiên chỉ sau 5 giờ và tổng cộng 426.832 lượt truy cập từ 11.312 địa chỉ IP, trong đó 76,5% là quét danh sách mô hình/kiểm tra trạng thái, 7,5% tìm tệp nhạy cảm (`.env`, `.git/config`, credential đám mây) và khoảng 2.161 lượt dò tìm máy chủ MCP hoặc công cụ agent nội bộ. Chỉ khoảng 5,8% địa chỉ thực sự gọi suy luận miễn phí (thường dùng câu đố toán học đổi số ngẫu nhiên để phát hiện model thật ẩn sau alias), và khoảng 33 IP thử jailbreak với các prompt như giả lập "offensive security engine". Đáng chú ý nhất là nhóm tấn công nhắm vào API quản lý của Ollama không xác thực: kẻ tấn công thử tạo model từ tệp `/etc/shadow`, dùng route tải model để quét mạng nội bộ (SSRF) hoặc hoán đổi mô hình nền (model swapping) nhằm thao túng tool call và xâm nhập máy khách của lập trình viên.

- Nguồn: [Vectoral Blog](https://vectoral.com/blog/llm-honeypot-network)

---

### Xu hướng đáng chú ý

- **An ninh nền tảng dịch chuyển từ "chống prompt injection" sang hạ tầng và toán học lõi:** Từ việc OpenAI–Anthropic gấp rút chuyển sang mật mã hậu lượng tử trước nửa đầu 2027 đến dữ liệu honeypot của Vectoral cho thấy kẻ tấn công đang rà quét trực tiếp cổng quản trị Ollama/vLLM/MCP và nhắm vào hoán đổi mô hình để đánh chiếm máy lập trình viên, buộc đội ngũ vận hành AI phải coi trọng bảo mật hạ tầng ngang hàng với an toàn mô hình.
- **"The Bitter Lesson" lan sang kiến trúc Agent và kiểm chứng khoa học:** Nghiên cứu của Hatchery chứng minh việc giữ nguyên dữ liệu thô để mô hình tự truy vấn SQL/FTS5 khi cần (deferring compression) thắng thế trước các pipeline nén ký ức phức tạp; song song đó, `formal-papers` của DeepMind cho thấy AI đã đủ sức tự động dịch hàng loạt bài báo sang Lean 4 để kiểm tra bằng kernel hình thức thay vì chỉ tóm tắt văn bản.
- **Thị trường ứng dụng AI bước vào giai đoạn thanh lọc thực tế:** Sự sụp đổ nhanh chóng của Anything (định giá 100 triệu USD) và Rocket trong mảng vibe-coding cùng phản ứng của giới kỹ sư trước "UI slop" cho thấy lớp vỏ AI tạo app/giao diện nhanh không còn đủ tạo lợi thế giữ chân người dùng nếu thiếu giá trị cốt lõi và thiết kế có chủ đích.
- **Chuỗi cung ứng bán dẫn AI trở thành điểm nóng chính trị – pháp lý:** Vụ điều trần của Jensen Huang và cáo buộc can thiệp điều tra xuất khẩu tại Bộ Thương mại Mỹ cho thấy chip AI hiệu năng cao không còn thuần túy là câu chuyện thương mại hay kỹ thuật mà đã gắn chặt với an ninh quốc gia, kiểm soát xuất khẩu và xung đột lợi ích cấp cao.

---

> *Ghi chú minh bạch nguồn:* Các trang chặn truy cập tự động/paywall hoặc render hoàn toàn phía client khi quét bằng script (như Reuters bản tin NSA, Bloomberg, trang HY-Math của Tencent và blog Potluria) không đọc được đầy đủ nội dung gốc nên không đưa vào tóm tắt chi tiết để đảm bảo không suy đoán.

## Phần 2 — 5 bài trending trên XDA Developers

Lấy từ trang chủ `xda-developers.com` lúc 08:02 (+07), đọc nội dung đầy đủ từng bài qua proxy CDN (`r.jina.ai`) do kết nối trực tiếp từ server tới `xda-developers.com` bị WAF của Valnet chặn/timeout — nội dung đã đọc đủ từ bản proxy, nhưng **chưa đối chiếu trực tiếp trên bài gốc / UI gốc**.

### 1. Tôi cấp quyền truy cập internet trực tiếp cho LLM local bằng ứng dụng tự host, và câu trả lời cuối cùng đã hết lỗi thời

Các mô hình ngôn ngữ lớn (LLM) chạy local tuy bảo mật và không tốn phí credit, nhưng trọng số bị đóng băng tại thời điểm huấn luyện nên nhanh chóng lỗi thời khi tra cứu gói phần mềm hay lỗi hệ thống mới (như lỗi mất GPU trên Proxmox PVE 9.2). Thay vì đẩy dữ liệu nội bộ lên cloud hoặc trả phí cho Tavily MCP server, tác giả sử dụng **Vane** — một công cụ mã nguồn mở tự host kết hợp với metasearch engine **SearXNG** để cung cấp khả năng tìm kiếm web trực tiếp cho LLM. Người dùng có thể triển khai Vane nhanh chóng qua Docker (hoặc ghép với instance SearXNG có sẵn có bật Wolfram Alpha và định dạng JSON), đồng thời tùy chỉnh nguồn tìm kiếm, chế độ tốc độ/chất lượng và hỗ trợ cả đầu vào hình ảnh. Nhờ Vane, các mô hình MoE local trên home lab có thể cập nhật thông tin mới nhất theo thời gian thực mà vẫn giữ toàn bộ dữ liệu riêng tư trên hạ tầng tự quản lý.

- Nguồn: [XDA](https://www.xda-developers.com/i-gave-my-local-llm-live-internet-access-with-a-self-hosted-app/)

### 2. Chỉ vì bạn có thể chơi GTA 6 ở 60fps không có nghĩa là bạn nên làm vậy

Dù *GTA 6* bị khóa ở mức 30fps trên mọi console (kể cả PS5 Pro), nhiều game thủ đã dùng capture card kết hợp công cụ mã nguồn mở **Veyra** (hoặc qua Remote Play) để nội suy khung hình lên 60fps trên PC. Tuy nhiên, tác giả chỉ ra trải nghiệm này không giống 60fps thực sự vì độ trễ phản hồi vẫn bị ràng buộc vào mức 30fps gốc, đồng thời phát sinh thêm độ trễ thu hình (khoảng 42ms trên Elgato 4K60 Pro cộng 21ms từ frame generation theo đo đạc của Digital Foundry, chồng lên ~160ms input lag sẵn có). Vì Veyra chỉ xử lý luồng video thay vì có motion vector và dữ liệu độ sâu từ game engine như DLSS/FSR gốc, chế độ Video Frame Generation (VFG) vẫn gây bóng mờ quanh tâm ngắm khi xoay camera nhanh, làm phụ đề bị trượt và đòi hỏi GPU đủ mạnh cho mức High. Tác giả kết luận việc bỏ thêm hơn 100 USD mua capture card hay chấp nhận nén hình qua Remote Play để chơi trên màn hình nhỏ không đáng so với việc chơi 30fps ổn định trên TV OLED lớn trong lúc chờ bản PC chính thức.

- Nguồn: [XDA](https://www.xda-developers.com/just-because-you-can-play-gta-6-at-60fps-doesnt-mean-you-should/)

### 3. "Jellyfin cho game" thực sự tồn tại, và nó hữu ích đến bất ngờ

Trong khi Plex hay Jellyfin đã giải quyết gọn gàng việc quản lý phim ảnh, bộ sưu tập game cài đặt offline (như các bộ cài không DRM lưu trên NAS) vẫn thường nằm rải rác trong các thư mục khó tra cứu. **Gameyfin** là ứng dụng tự host chạy qua Docker lấy cảm hứng từ Jellyfin, cho phép quét thư mục chứa game và tự động tải metadata (ảnh bìa, mô tả, ngày phát hành) thông qua plugin từ IGDB, Steam và Epic Games Store. Người dùng có thể duyệt thư viện trực quan qua trình duyệt trên bất kỳ máy tính nào, tải bộ cài về máy, tạo tài khoản phân quyền cho bạn bè/gia đình và thậm chí chia sẻ qua BitTorrent để tiết kiệm băng thông server. Dù không hỗ trợ stream game như Moonlight và không thay thế các storefront như Steam hay GOG, Gameyfin lấp đầy khoảng trống quản lý cho kho game Windows, Mac và Linux lưu trữ cục bộ.

- Nguồn: [XDA](https://www.xda-developers.com/jellyfin-for-games-actually-exists-and-its-surprisingly-useful/)

### 4. Trình quản lý gói của Linux chính là kho ứng dụng mà Windows chưa bao giờ làm được, và nó đã 30 năm tuổi

Trái ngược với trải nghiệm cập nhật rời rạc trên Windows — nơi mỗi ứng dụng tự báo cập nhật qua khay hệ thống hoặc bắt người dùng lên web tải bộ cài mới — Linux đã có hệ thống kho lưu trữ và trình quản lý gói tập trung từ thập niên 1990. Chỉ với một dòng lệnh như `sudo apt update && sudo apt upgrade` trên Ubuntu hay `sudo dnf upgrade` trên Fedora (hoặc qua giao diện đồ họa), hệ thống sẽ kiểm tra chữ ký bảo mật và cập nhật đồng bộ cả hệ điều hành lẫn mọi ứng dụng. Dù Microsoft đã giới thiệu **WinGet** cho phép chạy `winget upgrade --all`, công cụ này vẫn tách rời khỏi Windows Update, xử lý dependency kém linh hoạt hơn và còn thiếu nhiều phần mềm phổ biến. Tác giả thừa nhận repo chính thức trên Linux đôi khi chậm cập nhật phiên bản mới (như Node.js), nhưng nhờ các giải pháp bổ sung như Flathub, AUR hay Fedora Atomic, trải nghiệm cài đặt và nâng cấp tập trung trên Linux vẫn vượt trội hoàn toàn.

- Nguồn: [XDA](https://www.xda-developers.com/why-linux-package-managers-beat-windows-app-store/)

### 5. 3 tính năng GPU tôi từng nghĩ là chiêu trò cho đến khi thực sự dùng thử

Tác giả từng chỉ quan tâm đến tốc độ thuần và dung lượng VRAM khi mua RTX 4090 bốn năm trước, đồng thời hoài nghi các tính năng phần mềm gắn mác AI của Nvidia và AMD sau vài phút thử nghiệm ban đầu. Thứ nhất là **Frame Generation** — dù gây cảm giác trễ chuột khó chịu ở mức FPS nền thấp, tính năng này hoạt động rất tốt để làm mượt chuyển động trên màn hình OLED 360Hz khi game đã đạt nền từ 60fps (hoặc 100fps) trở lên trong các tựa game chơi đơn nhịp độ chậm. Thứ hai là **RTX Video Super Resolution** (tương tự Video Upscaling trên AMD Adrenalin), giúp khử nhiễu nén và làm nét đáng kể các video YouTube 1080p cũ từ đầu thập niên 2010 hay bản rip DVD xem qua VLC. Thứ ba là **RTX HDR**, mang lại dải tương phản sống động hơn hẳn Windows Auto HDR nhờ cho phép tinh chỉnh độ tương phản, độ bão hòa và middle gray ngay trong Nvidia Overlay cho các game cũ chưa hỗ trợ HDR gốc.

- Nguồn: [XDA](https://www.xda-developers.com/gpu-features-i-thought-were-gimmicks-until-i-actually-used-them/)

## Phần 3 — Hacker News: e-commerce / thiết kế đồ hoạ / tạo video

Quét 780 story trong 24h qua (Algolia) — 2 ứng viên đúng chủ đề. Chỉ có 2 bài phù hợp trong 24h (không mở rộng cửa sổ quét).

### 1. `[Design]` Rbanffy/vt330-font: A TTF version of the VT-330 ROM fonts

Repo của Rafael Rbanffy chuyển bộ font ROM của terminal DEC VT-330 (máy terminal ký tự thập niên 1980) sang định dạng TTF dùng được trên máy hiện đại, đóng gói thành hai file `vt330-80.ttf` và `vt330-132.ttf` tương ứng chế độ 80 và 132 cột. Đây là kiểu dự án "bảo tồn typography máy tính" quen thuộc của tác giả: font bitmap gốc được vector hoá để vẫn giữ đúng dáng chữ monospace đặc trưng của màn hình CRT xanh/amber khi render ở mọi cỡ. Giá trị thực dụng nằm ở chỗ font terminal cổ thường không tồn tại dưới dạng cài được trên Windows/macOS, nên repo này cho phép dùng lại chúng trong editor, trang docs hoặc giao diện giả lập retro mà không phải tự convert. Nội dung repo rất gọn (README, LICENSE, hai file TTF), không có tài liệu kỹ thuật sâu về quy trình chuyển đổi.

Score 9 · 3 comment · [Bài gốc (GitHub)](https://github.com/rbanffy/vt330-font) · [HN](https://news.ycombinator.com/item?id=50784948)

### 2. `[Design]` U.S. Space Force design system

Bài giới thiệu **Astro** — design system mã nguồn mở do RocketCom làm với U.S. Space Force, được quảng bá là design system UX công khai duy nhất cho các ứng dụng vận hành, giám sát và bảo trì phương tiện không gian. Nội dung mô tả khá chi tiết các thành phần của một enterprise design system thật: design tokens dùng chung, component library xây bằng W3C Web Components (để tránh lock-in vendor và giữ accessibility/bảo mật lâu dài), UI kit, bộ icon chuyên cho operator không gian, sample application kèm wireframe có chú thích, và tài liệu compliance theo chuẩn DoD. Điểm đáng chú ý về mặt kỹ thuật là việc chọn Web Components thay vì framework cụ thể, cùng một working group họp hằng tuần để cập nhật hệ thống theo phản hồi vận hành. Lưu ý: nguồn là trang portfolio/case study của agency (không phải bài báo), nên đây là mô tả sản phẩm từ phía nhà thực hiện, không phải đánh giá độc lập.

Score 2 · 0 comment · [Bài gốc (RocketCom)](https://www.rocketcom.com/portfolio/astro-ux-design-system/) · [HN](https://news.ycombinator.com/item?id=50783216)

## Phần 4 — GitHub trending top 3

Đã bỏ qua 2 repo top đầu vì trùng bản tin 3 ngày gần nhất: bitcoin/bitcoin, jundot/omlx.

### 1. [Niko1221/Strata](https://github.com/Niko1221/Strata) — rank 1

Big AI models on any consumer hardware: one-click install cho Windows / Linux / Mac; inference engine hỗ trợ toàn bộ GPU Intel, AMD, Nvidia và Apple. C++ · **53.874 ★** · +1.170 sao hôm nay.

### 2. [andrewyng/openworker](https://github.com/andrewyng/openworker) — rank 3

Desktop app "AI coworker" (research, viết, review code) kèm **Harness SDK** để tự dựng app agentic desktop/web; chạy local, bring-your-own model key hoặc Ollama, có sandbox OpenShell và cơ chế phê duyệt hành động. Repo không đặt description trên GitHub — mô tả lấy từ README. Python · **21.372 ★** · +427 sao hôm nay.

### 3. [jesdga95/basalt](https://github.com/jesdga95/basalt) — rank 5

Local inference engine tối ưu riêng cho NVIDIA Blackwell — nhắm tới việc khai thác kiến trúc GPU mới thay vì chạy engine phổ thông. C++ · **3.411 ★** · +304 sao hôm nay.
