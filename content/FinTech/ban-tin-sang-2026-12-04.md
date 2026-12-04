# Bản tin sáng 2026-12-04

> Tổng hợp lúc 08:00–08:15 (+07), ngày 04/12/2026. Nguồn: Google/DeepMind, MiniMax, AWS re:Invent, NVIDIA GTC, báo chí công nghệ, XDA Developers, Hacker News (Algolia), GitHub Trending.
> **Lưu ý vận hành:** AGY (Antigravity CLI) không chạy được trong phiên này — tài khoản trả về `PERMISSION_DENIED (403): Verify your account to continue`, cần xác minh tài khoản Google trong trình duyệt. Phần 1 và Phần 2 do đó được tổng hợp trực tiếp bằng pipeline Exa → web_extract (đọc nguyên văn trang gốc), không qua AGY.

## Phần 1 — Tin Công nghệ & AI

**Tóm tắt ngày:** Một ngày nặng về mô hình và hạ tầng. Google tung Gemini 4 Live (độ trễ 0,39 giây) và MedGemma 2; MiniMax công bố M4 2,74 nghìn tỷ tham số chạy được trên chip Huawei; AWS mang Ergo 1.100 tỷ tham số open-weight tới re:Invent; NVIDIA ra mắt Nemotron 4 Super. Mảng an ninh mạng cũng nóng: DoorDash thừa nhận bị tấn công bằng "công cụ AI", Ionos (nhà cung cấp VPS/cloud Đức) xác nhận bị hack gây sập dịch vụ nhiều ngày, và lỗ hổng 9,8 điểm của Juniper đã bị khai thác thực tế.

### 1. Google ra mắt Gemini 4 Live và Gemini 4 Live Translate: độ trễ giảm còn 0,39 giây
([blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/), 02/12/2026)

Gemini 4 Live cắt thời gian tới âm thanh đầu tiên xuống 0,39 giây, nhanh hơn hơn 3 lần so với Gemini 3.8 Live (trước đây hơn 1 giây) — tức là hội thoại giọng nói gần như không còn khoảng lặng chờ. Model cho phép chỉnh "mức suy nghĩ": mức thấp trả lời nhanh cho câu đơn giản, mức cao xử lý tác vụ nhiều bước; ở mức cao, điểm Tau Voice v2 đạt 79,6% (trước là 65,1%). Bản Live Translate giảm gần một nửa thời gian khởi động dịch trực tiếp trên hơn 70 ngôn ngữ, thêm khử vọng tự động cho loa và thiết bị đeo. Nhà phát triển có hơn 2.000 giọng đọc dựng sẵn, nhân bản giọng tùy chỉnh và "proactive video" (model chủ động đưa hình ảnh) trong AI Studio và Gemini Live API. Model đã có trong Gemini app, Antigravity, Search, Google Translate, Google Meet; kính thông minh tích hợp Gemini dự kiến ra mắt ngày 10/12.

### 2. MedGemma 2: model y tế mở mạnh nhất của Google, có tool-calling gốc
([research.google](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/), 03/12/2026)

MedGemma 2 xây trên Gemma 4, chuyển từ "hỏi–đáp" sang quy trình có công cụ: kết hợp chain-of-thought với structured function calling để model tự nhận biết thiếu thông tin, gọi đúng công cụ (EHR, PACS, cơ sở dữ liệu tương tác thuốc, y văn) và xử lý kết quả qua nhiều lượt — tức làm "xương sống" điều phối cho clinical agent. Có hai kích thước: 26B MoE (kích hoạt 4B mỗi token, ~58 GB bf16, cần A100/H100) và E4B (~18 GB bf16, bản 4/8-bit chỉ 4–5 GB chạy được trên điện thoại/Pixel TPU). MedGemma thế hệ 1 đã được tải hơn 10 triệu lần bởi hơn 60.000 người dùng, sinh ra hơn 1.000 model phái sinh và hơn 2.000 ấn phẩm khoa học (có bài trên *Nature Medicine*). Hỗ trợ Ollama, llama.cpp, MLX, Unsloth, vLLM, Hugging Face và Google Cloud Model Garden.

### 3. MiniMax M4: 2,74 nghìn tỷ tham số, tối ưu cho chip nội địa Trung Quốc
([minimax.io/blog](https://www.minimax.io/blog/m4), 04/12/2026)

M4 là model đa phương thức gốc với 2,74 nghìn tỷ tham số tổng, 66 tỷ tham số kích hoạt mỗi token và cửa sổ ngữ cảnh 1 triệu token. Điểm đáng chú ý không phải benchmark mà là kỹ thuật né giới hạn HBM: toàn bộ 68 lớp attention dùng cơ chế sparse attention mới MSA2, giảm 4 lần KV cache mỗi token, tăng thông lượng prefill 4,48 lần và decode 8 lần; hệ thống MFlashKV đẩy phần lớn KV cache xuống SSD, chỉ giữ khối "nóng" trong HBM. Nhờ vậy M4 chạy được trên Huawei 950DT và T-Head Zhenwu M890 SuperNode: ở 100 TPS, cụm 950DT (chỉ 50% HBM và 13% sức tính toán so với GB300) đạt thông lượng gấp 3 lần Kimi K3.1 trên GB300. MiniMax cho biết RL chiếm 20% compute của pre-training, gộp 28 model chuyên ngành thành một model thống nhất, và sẽ mở trọng số trong vài tuần tới.

### 4. AWS re:Invent 2026: Ergo 1.100 tỷ tham số open-weight, chip Trainium3SR
([TechGig](https://techgig.com/news/ai/aws-unveils-ergo-model-trainium3sr-and-security-tools-at-reinvent-2026/136436916), 04/12/2026 — nguồn thứ cấp, chưa đối chiếu bài gốc trên AWS blog)

Trong keynote, CEO Matt Garman giới thiệu **Ergo** — model open-weight 1.100 tỷ tham số của Amazon, thiết kế cho tác vụ agentic và kỹ thuật phần mềm (viết code, debug, tương tác công cụ), dùng qua Bedrock, chạy tại chỗ hoặc tinh chỉnh bằng SageMaker AI. Đi kèm là **Trainium3SR** (ghép Trainium3 với một chip SRAM để tăng tốc inference), **AWS Greenlight** (đặt giới hạn hoạt động cho agent), **Amazon Bedrock Gateway** (quản lý quyền truy cập và hạn mức chi tiêu của model), 6 dòng instance Graviton5 mới và hạ tầng Nitro v7. AWS cũng mở rộng hợp tác OpenAI để đưa **GPT-6 Cyber** lên Bedrock và tích hợp AWS Continuum với nền tảng Daybreak.

### 5. NVIDIA GTC Washington: Nemotron 4 Super và chiến lược "own your own intelligence"
([Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-debuts-new-ai-models-at-gtc-washington-including-nemotron-4-super-and-jev-like-decision-model-own-your-own-intelligence-company-says-in-the-wake-of-heightened-export-controls), 03/12/2026)

NVIDIA công bố loạt model open-weight, dẫn đầu là **Nemotron 4 Super** (ra mắt 2027) — hãng tuyên bố thông lượng cao gấp 5 lần với "độ chính xác frontier cho tác vụ agentic", kiến trúc giữ tốc độ agent khi ngữ cảnh dài và phục vụ nhiều người dùng hơn trên mỗi GPU; sẽ nối tiếp bằng Nemotron 4 Ultra và Lightning. Kèm theo là Nemotron 3.5 (model quyết định kiểu Jev, không phải LLM), CodonFM 5B cho y sinh, Kumo cho dữ liệu tài chính, GR00T 2 cho robot, Alpamayo 2 Edge cho xe tự hành, và bộ **Model Risk Bench** đánh giá rủi ro model. Nemotron Coalition do NVIDIA lập từ tháng 3/2026 có Mistral, Perplexity, Microsoft, CrowdStrike, Salesforce, NAVER, Baseten, H COMPANY và **Nous Research** tham gia. Bối cảnh: giá thuê GPU cloud ở một số khu vực đã giảm tới 40%, kiểm soát xuất khẩu siết chặt — NVIDIA muốn doanh nghiệp tự sở hữu compute thay vì thuê.

### 6. DoorDash bị tấn công bằng "công cụ AI", lộ dữ liệu khách hàng
([USA Today](https://www.usatoday.com/story/tech/2026/12/03/doordash-cyberattack-ai/93076671007/), 03/12/2026)

DoorDash công bố ngày 03/12 rằng một vụ tấn công có sử dụng "AI tools" đã truy cập được dữ liệu khách hàng trong tháng 11: tên, email, số điện thoại và địa chỉ giao hàng — không gồm dữ liệu ngân hàng, thẻ hay mật khẩu. Công ty cho biết đã vá lỗ hổng, tăng cường phòng thủ trước "tấn công do AI dẫn dắt", báo cơ quan thực thi pháp luật và thông báo cho người dùng; khách không cần đổi mật khẩu nhưng nên cảnh giác phishing. Theo khảo sát của Reuters với 16 hãng ứng cứu sự cố/bảo hiểm, số vụ xâm nhập trong tháng 10 tăng 30–100% so với cùng kỳ — giới bảo mật gọi là "Black October". Wiz ghi nhận số yêu cầu điều tra sự cố tăng gấp 3 lần, với mô hình "tấn công hàng loạt, cơ hội chủ nghĩa" của các nhóm đã dùng khung tấn công agentic.

### 7. Ionos xác nhận bị hack: Public Cloud, VPS và Kubernetes sập nhiều ngày
([Five Nines](https://www.thefivenines.com/incidents/ionos-confirms-cyberattack-behind-public-cloud-outages), 03/12/2026)

Ionos (nhà cung cấp hosting/VPS lớn của Đức) thừa nhận hệ thống bảo mật phát hiện truy cập trái phép vào Public Cloud, và họ đã chủ động hạn chế một số dịch vụ để bảo vệ khách hàng. Cloud server, VPS và Cloud Panel vẫn down một phần tại Đức, Pháp, Anh, Tây Ban Nha và Mỹ; dịch vụ Kubernetes vẫn chưa hoạt động; VPN gateway sập từ 29/11 kéo theo NAT gateway và load balancer. Công ty chưa xác nhận có mất dữ liệu khách hàng hay không, cũng chưa có mốc khôi phục hoàn toàn. Một số người dùng báo cáo kẻ tấn công chiếm được hệ thống Identity Management và lấy khóa pre-shared VPN — Ionos không xác nhận. Đây là bài học trực tiếp cho homelab: đừng dồn VPS, VPN và K8s vào một nhà cung cấp duy nhất.

### 8. Lỗ hổng 9,8 điểm của Juniper Session Smart Conductor đã bị khai thác, không có workaround
([Five Nines](https://www.thefivenines.com/security/attackers-exploit-juniper-networks-session-smart-conductor-command-injection), 03/12/2026)

CVE-2026-103406 (CVSS 9,8) là lỗi command injection trong Session Smart Conductor: kẻ tấn công không cần xác thực có thể chạy lệnh tùy ý với quyền root bằng cách gửi một Salt minion ID được tạo độc hại tới AutomatedProvisioner. Juniper ghi nhận ít nhất một trường hợp khai thác thực tế (báo cáo ngày 24/11); CISA đưa vào danh mục KEV ngày 25/11 và buộc cơ quan liên bang Mỹ vá trước 28/11 theo BOD 26-04. Bản vá nằm ở các phiên bản 7.0.5, 7.1.7 và 7.2.3; mọi bản cũ hơn đều bị ảnh hưởng và **không có workaround**. Đợt vá này còn xử lý 18 lỗi nội bộ khác, trong đó CVE-2026-103409 (cũng 9,8 điểm) cho phép chiếm quyền admin Session Smart Router qua một endpoint nội bộ không được bảo vệ. Khuyến nghị: vá xong vẫn phải rà log provisioning và thiết bị bị quản lý, vì vá không đẩy được kẻ đã có root ra ngoài.

### Xu hướng đáng chú ý

- **Cuộc đua open-weight chuyển sang "chạy được trên chip nào".** Cùng một tuần có MiniMax M4 (2,74T tham số, tối ưu cho Huawei 950DT/T-Head), Ergo 1,1T của AWS và Nemotron 4 của NVIDIA. Điểm khác biệt không còn là benchmark mà là hiệu suất trên phần cứng không phải NVIDIA/không phải HBM dồi dào — MiniMax giảm 4 lần KV cache và đẩy cache xuống SSD để bù thiếu HBM.
- **Real-time trở thành mặt trận mới của model giao tiếp.** Gemini 4 Live kéo độ trễ xuống 0,39 giây và thêm "thinking level" — tức bài toán "nhanh hay giỏi" được chuyển thành tham số cấu hình thay vì chọn model. Với agent thoại (tổng đài, kính thông minh, trợ lý trong xe), ngưỡng 0,4 giây gần như là ranh giới giữa "máy" và "người".
- **Model mở đang bị "chuyên môn hoá theo ngành".** MedGemma 2 (y tế, tool-calling vào EHR/PACS), CodonFM (y sinh), Kumo (tài chính), Alpamayo 2 (xe tự hành): model nền generic + lớp công cụ đang thay thế model khổng lồ đa dụng cho từng bài toán.
- **AI tấn công và AI phòng thủ đã ở cùng một trận tuyến.** DoorDash bị xâm nhập bằng "AI tools"; Wiz và khảo sát Reuters mô tả làn sóng "Black October" với khung tấn công agentic. Song song, NVIDIA thêm Model Risk Bench để chấm rủi ro model — bảo mật đang trở thành tiêu chí đánh giá model ngang với độ chính xác.
- **Nút thắt vật lý vẫn là điện và bộ nhớ.** CEO Infineon nói nguồn cấp chip nguồn cho data center AI sẽ còn khan tới 2027, với sổ đơn hàng trên 10 tỷ EUR so với mức hướng dẫn 4 tỷ EUR ([The Inference](https://theinference.org/article/infineon-ceo-says-ai-power-chip-shortage-runs-through-2027-with-the-order-book-above-10-billion)). Giá thuê GPU giảm không có nghĩa là điện, packaging và HBM hết khan.

## Phần 2 — 5 bài trending trên XDA Developers

> Đọc nguyên văn từng bài trên xda-developers.com (web_extract lấy đủ nội dung, không gặp chặn WAF trong phiên này). Không có caveat "chưa đối chiếu bài gốc".

### 1. Giả lập PS5 tiến bộ nhanh bất ngờ, nhưng còn xa mới "chơi được"
[PS5 emulation is making surprisingly fast progress, but there's still a long way to go](https://www.xda-developers.com/ps5-emulation-is-making-rapid-progress-but-theres-still-a-long-way-to-go/)

Cách đây một năm, giả lập PS5 chỉ được coi là thí nghiệm kỹ thuật; nay các bản build đã chạy được game thật ở khung hình dùng được. KytyPS5 đạt khoảng 30 FPS với *XIII* và 22–24 FPS với *TMNT: Wrath of the Mutants* (7/2026); SharpEmu đưa *Quake II*, *Dead Cells*, *Hades II*, *Tomb Raider IV-VI Remastered* vào gameplay, nhiều tựa chạm 60 FPS; tracker cộng đồng của KytyPS5 ghi nhận hàng trăm tựa đạt "một mức gameplay nào đó", gồm *Cyberpunk 2077*, *Red Dead Redemption*, *GTA V* bản PS5. Lý do tiến nhanh: PS5 dùng CPU Zen 2 x86-64 và GPU RDNA 2 — gần với PC — chứ không có kiến trúc dị dị như Cell của PS3. Ngoài giả lập thuần, dự án AnyPS5 còn dịch thực thi PS5 sang binary Windows/Linux native. Tác giả kết luận: đã qua mốc "render được" và đang ở mốc "chơi được", nhưng chưa đủ để bán console.

### 2. Một người dùng dùng Claude chẩn đoán bệnh ô tô chỉ từ 2 phút ghi âm
[Someone used Claude to diagnose a car problem with just 2 minutes of audio](https://www.xda-developers.com/someone-used-claude-to-diagnose-a-car-problem-with-just-2-minutes-of-audio/)

Thành viên `poetry_in_shm` trên Reddit kể lại: xe phát ra tiếng "thình thịch trầm, như ai đó đang chỉnh máy xe bên cạnh", anh ghi 2 phút âm thanh khi chạy quanh khu nhà ở tốc độ 20 mph rồi đưa cho Claude (Opus 5.5 Max, khoảng 18 phút phân tích). Model thực hiện phân tích spectrogram dựa trên tốc độ đã biết, tách ra tiếng "thình thịch trầm" và kết luận hỏng vòng bi bánh sau. Chủ xe vẫn mang ra garage — thợ xác nhận đúng là vòng bi bánh sau. Bài viết nhấn mạnh đây là minh chứng LLM đã giỏi xử lý âm thanh/hình ảnh chứ không chỉ code, nhưng cảnh báo không nên dùng nó để tự sửa xe; giá trị thực tế là mang chẩn đoán đó ra làm gợi ý cho thợ.

### 3. JEDEC công bố DDR6: băng thông tăng hơn 50%, nhưng thứ duy nhất trên PC cần nó là LLM cục bộ
[JEDEC just revealed DDR6, and only one thing on my PC needs that bandwidth](https://www.xda-developers.com/jedec-just-revealed-ddr6-and-only-one-thing-on-my-pc-needs-that-bandwidth/)

Ngày 18/11, JEDEC công bố bản xem trước DDR6: RDIMM server khởi điểm 12,8 GT/s (DDR5 dừng ở 9,2 GT/s), bus dữ liệu mở rộng từ 64 lên 96 line (mỗi lần truyền thêm 50% dữ liệu), thêm layout "pseudo-channel", gấp đôi số bank và cải thiện refresh — mục tiêu tăng hơn 50% băng thông so với DDR5. Tuy nhiên mọi con số công bố đều là bộ nhớ server, chưa có điện áp/timing/chân chip, và kit cho người dùng phổ thông khó có trước cuối 2028. Với tác giả (gaming 1440p + chạy model cục bộ trên RTX 4070 Ti Super), chỉ có một tác vụ thực sự khát băng thông: khi model vượt 16GB VRAM và tràn sang RAM hệ thống — đúng lúc DDR6 mới đáng tiền.

### 4. Chạy model 125B trên card 12GB VRAM: gần nhất với việc huỷ gói Claude
[I ran a 125B model on my 12GB graphics card, and it's the closest I've come to cancelling Claude](https://www.xda-developers.com/ran-125b-model-12gb-graphics-card-closest-ive-come-cancelling-claude/)

Cấu hình: RTX 4070 Ti (12GB), Ryzen 7 7700X, 32GB DDR5, SSD NVMe PCIe 4.0; model Qwen3.8-Flash-Next bản Unsloth UD-IQ1_S 66,4GB, chạy llama.cpp bản CUDA, 16K context. Bí quyết: chỉ đẩy expert của 4 lớp cuối lên GPU, phần còn lại nằm trong RAM, bảng N-gram trên SSD — mỗi token chỉ "chạm" khoảng 6B tham số thay vì toàn bộ 125B. Kết quả: ~3 t/s prompt, 13 t/s sinh token lần đầu và 18–19 t/s khi đã nóng; RAM luôn 99%, SSD có lúc 90%. Model xử lý tốt tác vụ đóng (viết compose file...), nhưng hỏi về data path mới của Postgres 18 thì trả lời sai tự tin trong khi Sonnet đúng; gắn thêm MCP Context7 để tra tài liệu thì đúng nhưng mất 3 phút 42 giây. Kết luận: tác giả giữ model cục bộ (miễn phí, offline, riêng tư) nhưng **chưa** huỷ Claude — khoảng cách tốc độ và kiến thức vẫn còn.

### 5. Ubuntu vá GNOME từ 2017, nhưng những gì nó không vá được mới là vấn đề
[Ubuntu has spent years patching GNOME, but the things it can't fix are the real problem](https://www.xda-developers.com/ubuntu-has-been-patching-gnomes-missing-basics-since-2017-and-gnome-still-wont-take-the-hint/)

Discord thông báo client Rust sắp có overlay trong game trên Linux — thứ đáng ra phải có từ nhiều năm trước, nhưng người dùng GNOME có thể vẫn không dùng được vì overlay dựa trên một protocol Wayland mà GNOME chưa triển khai; thread yêu cầu trên GitLab của GNOME mở từ 2019 và vẫn bị từ chối. Từ khi chuyển sang GNOME ở Ubuntu 17.10, Canonical đã tự vá hàng loạt "thiếu sót cơ bản": dock luôn hiện, trả lại nút minimize/maximize, giữ icon trên desktop, làm tray icon hoạt động — tất cả đều là những gì extension của bên thứ ba vẫn phải làm. Tác giả lập luận: khi hàng triệu lượt tải extension chỉ để khôi phục hành vi mặc định cũ, GNOME nên chấp nhận tín hiệu người dùng thay vì để từng distro tự vá.

## Phần 3 — Hacker News: e-commerce / thiết kế đồ hoạ / tạo video

Quét 1.242 story trong 24h qua (Algolia, cửa sổ chia 6h) — 17 ứng viên thô, sau khi loại trùng lặp (cùng bài submit 2 URL) và false positive còn 11 ứng viên đúng chủ đề; chọn 3 bài.

Loại false positive tiêu biểu: *"Sea Mermaids, Cigarettes, E-Commerce, and the Conservation of Dugongs"* (bài về bảo tồn động vật, không phải e-commerce kỹ thuật); *"GameStop is auctioning the Game Informer Vault"* / *"A GameStop auction is now going for $100M on eBay"* (tin đấu giá doanh nghiệp, không phải e-commerce kỹ thuật); *"Sans AI"* xuất hiện 2 lần với 2 item ID khác nhau (đã gộp).

### 1. [Thiết kế đồ hoạ] Sans AI — bộ font không đọc được bằng máy
**Sans AI – A Font that can't be read by AI** · 9 điểm · 5 comment
Bài gốc: [rmit.edu.au/sans-ai](https://www.rmit.edu.au/about/schools-colleges/media-and-communication/industry/sans-ai) · Thảo luận: [HN](https://news.ycombinator.com/item?id=50741119)

Sans AI (RMIT University hợp tác Public Letters, Helsinki — Eino Korkala và Daniel Coull) hoạt động ở tầng dữ liệu chứ không phải tầng hiển thị: mỗi ký tự được thay bằng một mã ẩn ngẫu nhiên, chỉ bản copy font riêng của tài liệu đó giải mã ngược lại thành hình dạng đúng, nên người đọc thấy bình thường còn crawler copy ra ký tự vô nghĩa. Font đủ 395 ký tự, monospaced cùng độ rộng với Courier nên không làm lệch số dòng của kịch bản phim, và hỗ trợ một số ngôn ngữ bản địa Australia (Pitjantjatjara, Yankunytjatjara, Yolnu Matha). Có Chrome extension và bộ chuyển PDF chạy hoàn toàn cục bộ, không server, không tài khoản. Giới hạn được chính tác giả nêu rõ: ảnh chụp màn hình vẫn đọc được (mục tiêu là chặn bot scrape hàng loạt chứ không chặn người nhập ảnh vào AI), nội dung đã bị scrape trước đó không thu hồi được, và việc xáo trộn text có thể làm hỏng copy/search/dịch tự động.

### 2. [E-commerce] ShopTools.one — bộ sửa CSV Shopify chạy trong trình duyệt
**Show HN: ShopTools.one – Local-first Shopify CSV validator** · 2 điểm · 0 comment
Bài gốc: [shoptools.one](https://www.shoptools.one) · Thảo luận: [HN](https://news.ycombinator.com/item?id=50746512)

ShopTools gồm 6 công cụ cho chủ shop, tất cả chạy cục bộ trong trình duyệt — không upload file lên server, không cần đăng ký: (1) Smart Inspector & Repair tự phát hiện và sửa lỗi định dạng/header mapping của CSV Shopify, (2) sửa giá hàng loạt theo % hoặc số tiền cố định, (3) sinh SKU từ vendor/category/title/variant, (4) chuyển CSV từ Amazon Flat File, WooCommerce, Etsy sang định dạng Shopify, (5) kiểm tra toàn bộ URL ảnh sản phẩm có truy cập được không trước khi import, (6) sinh file redirect CSV từ danh sách URL cũ → mới. Điểm đáng chú ý về thiết kế: chọn mô hình local-first cho dữ liệu sản phẩm — đúng loại dữ liệu mà merchant thường không muốn đẩy lên một web app lạ.

### 3. [Tạo video] Dark Studio — để agent dựng video, không cần timeline
**Show HN: I built a video editor for agents to automate making good content** · 1 điểm · 3 comment
Bài gốc: [darkstud.io](https://darkstud.io/) · Thảo luận: [HN](https://news.ycombinator.com/item?id=50744020)

Dark Studio định vị ngược với các trình dựng video hiện có: sản phẩm trả ra "một bản draft, không phải project file". Agent của người dùng tự làm phần việc dựng — chọn take tốt nhất, cắt đoạn quay lại và từ đệm, thêm phụ đề, overlay, punch-in zoom — rồi xuất video hoàn chỉnh 1080p hoặc 4K ở 16:9, 9:16 hoặc 1:1, âm thanh đã chuẩn hoá theo mức loudness YouTube dùng. Cách làm này nhắm vào luồng "một người làm nội dung, nhiều nền tảng" (YouTube + Reels + X) — nơi công đoạn tốn thời gian nhất là dựng lại cùng một video theo nhiều tỉ lệ khung hình. Nội dung công khai hiện chủ yếu là trang giới thiệu + demo, chưa có chi tiết kỹ thuật về cách agent chọn take.

## Phần 4 — GitHub Trending top 3 (opencli, đã lọc trùng)

Nguồn: `opencli github-trending repos` (16 repo, đúng thứ tự trending của github.com/trending). Tập trùng đã gom từ Phần 4 của 3 bản tin gần nhất: 01/12 (toeverything/AFFiNE, Tracer-Cloud/opensre, XiaoYouChR/Ghost-Downloader-3), 02/12 (cursor/plugins, firecrawl/firecrawl, jingyaogong/minimind), 03/12 (cathrynlavery/diagram-design, nginx/nginx, openvinotoolkit/openvino).

### 1. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)
Gói skill Claude Code phục vụ săn lỗ hổng và red-team: 85 skill, 16 slash command, 681 mẫu báo cáo đã công bố thuộc 24 lớp lỗ hổng, kèm ma trận tấn công hạ tầng và identity doanh nghiệp. · Python · 34.468 ★ · +1.422 ★ hôm nay

### 2. [obra/superpowers](https://github.com/obra/superpowers)
Khung skill agentic kiêm phương pháp phát triển phần mềm cho coding agent. · Shell · 332.261 ★ · +904 ★ hôm nay

### 3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)
"Making ALL Software Agent-Native" — biến phần mềm thành CLI để agent dùng được, kèm CLI-Hub. · Python · 70.555 ★ · +585 ★ hôm nay

Đã bỏ qua 0 repo top đầu vì trùng bản tin 3 ngày gần nhất (01–03/12 không chứa 3 repo trên). *Ghi chú minh bạch: bộ ba này từng lên bản tin 23–27/11, sau đó bị loại trùng liên tục; hôm nay chúng đã ra khỏi cửa sổ 3 bản tin nên hợp lệ theo quy tắc lọc, dù vẫn giữ nguyên thứ hạng 1–3.*

## Ghi chú nguồn

- **AGY không khả dụng:** hai lần gọi `agy -p` đều dừng ở bước kiểm tra điều kiện tài khoản: `Eligibility check failed … PERMISSION_DENIED (code 403): Verify your account to continue.` Cần mở link xác minh của Google trong trình duyệt (hoặc đăng nhập tài khoản Google khác) rồi chạy lại AGY. Phần 1 và Phần 2 vì vậy do pipeline Exa (metadata + highlights) → web_extract (nguyên văn bài gốc) tổng hợp, không qua AGY.
- **Nguồn thứ cấp:** mục AWS re:Invent dựa trên TechGig (chưa đối chiếu AWS blog chính thức); một số dòng về NVIDIA/Firmus/Renesas trong bước sàng lọc chỉ đọc từ highlights của Exa, không đưa vào bài.
- **Không dùng Tavily:** toàn bộ trang công khai đều lấy được bằng web_extract (miễn phí); XDA không chặn WAF trong phiên này nên không cần nguồn thay thế.
- **Hacker News:** script `hn_topics_24h.py` quét 1.242 story/24h; 17 ứng viên thô; sau khi loại trùng và false positive còn 11; chọn 3 đúng chủ đề (1 thiết kế + 1 e-commerce + 1 video).