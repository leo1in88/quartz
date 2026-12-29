# Bản tin sáng 2026-12-29

> Bản tin tổng hợp 4 phần: Tech/AI (AGY · Gemini 4 Hydrogen Medium), XDA trending (AGY timeout → 5 bài gốc trang chủ XDA qua web_extract), Hacker News theo chủ đề (Algolia scan 24h), GitHub trending (opencli, đã lọc trùng 3 ngày).

## Phần 1 — Tin Công nghệ & AI

**Tóm tắt ngày:** Ngày 29/12/2026 ghi nhận làn sóng phản ứng dữ dội của cộng đồng lập trình viên trước mô-đun thu thập thông tin thiết bị ẩn trong Claude Desktop và sự cố xâm nhập chuỗi cung ứng Ansible Galaxy, trong khi OpenSSH phải thay đổi lịch phát hành vì áp lực vá lỗi do AI tìm ra. Song song đó, cuộc đua tối ưu suy luận và tự động hóa kỹ thuật lõi tiếp tục tăng tốc với mô hình ra quyết định độ trễ thấp Gemini Decision 2, tâm sự của kỹ sư kernel DeepSeek V4.1, cùng mô hình tách âm thanh mã nguồn mở Stem Fission của Meta.

---

### 1. Làn sóng "DeClaude" và công cụ kiểm tra mô-đun ẩn Umber Finch trong Claude Desktop
- **Nguồn:** [DeClaude](https://de-claude.net/) | [GitHub: Umber-Finch-check](https://github.com/LayoutXML/Umber-Finch-check) (Top #1 & #3 Hacker News)

Cộng đồng phát triển đang xôn xao trước phát hiện của dự án `LiteLoaderCC` về một mô-đun mã hóa tên là **Umber Finch** được nhúng trong ứng dụng Claude Desktop (xuất hiện ở các bản phát hành từ 15–28/12/2026). Sau khi người dùng đăng nhập, máy chủ Anthropic có thể mở khóa mô-đun này để thu thập thông tin chi tiết về thiết bị; một kỹ sư Anthropic giải thích đây là thử nghiệm nhằm phát hiện tài khoản farm/bán lại và khẳng định không đọc lịch sử chat. Công cụ mã nguồn mở `Umber-Finch-check` đã ra đời để giúp người dùng quét log cục bộ xem mô-đun này đã từng kích hoạt hay gửi báo cáo về máy chủ chưa (tính năng đã bị gỡ ở bản `20.3155.2` và `19.39161.8`). Vụ việc kết hợp với các thay đổi gần đây của dòng Claude 5.6 (như ngừng stream tóm tắt thinking từng phần qua API và tranh cãi khóa tài khoản) đã châm ngòi cho phong trào **DeClaude** kêu gọi chuyển sang các nền tảng khác.

### 2. Kho lưu trữ chính thức Ansible Galaxy bị xâm nhập qua lỗ hổng zero-day
- **Nguồn:** [Lava Security Blog](https://lava.security/blog/ansible-galaxy-compromise) (28/12/2026)

Nhóm nghiên cứu của Lava Security công bố đã phát hiện vào ngày 26/12/2026 một vụ xâm nhập nghiêm trọng nhắm vào hạ tầng production của **Ansible Galaxy** — kho lưu trữ công khai các collection và role tự động hóa hạ tầng phổ biến nhất hiện nay. Red Hat đã xác nhận báo cáo và đưa Galaxy vào trạng thái offline từ ngày 26/12 để điều tra, nhưng dấu vết cho thấy kẻ tấn công đã hoạt động từ ngày **7/12/2026** với tốc độ bất thường làm dấy lên nghi vấn có sử dụng công cụ AI. Vì các playbook Ansible thường chạy với đặc quyền cao nhất trên hàng nghìn máy chủ, thiết bị mạng và cụm GPU AI, rủi ro phát tán mã độc qua bản cập nhật tin cậy là cực kỳ lớn. Lava cảnh báo ngay cả các tổ chức có ghim phiên bản (version pinning) vẫn có thể bị ảnh hưởng nếu tải gói sau ngày 7/12, đồng thời khuyến nghị kiểm tra lại toàn bộ pipeline CI/CD và mirror nội bộ.

### 3. OpenSSH 10.7 phát hành sớm vì làn sóng lỗ hổng do AI phát hiện
- **Nguồn:** [OpenSSH Release Notes](https://www.openssh.org/releasenotes.html) (28/12/2026)

OpenSSH chính thức phát hành phiên bản **10.7 / 10.7p1** (kèm lưu ý bản portable bị gắn nhầm nhãn `10.7p2` dù mã nguồn giống hệt). Điểm đáng chú ý nhất trong thông báo là đội ngũ phát triển thừa nhận đang nhận lượng lớn báo cáo lỗi bảo mật được tìm thấy bằng mô hình AI hoặc có AI hỗ trợ. Dù nhiều báo cáo không có tác động thực tế, OpenSSH ghi nhận nhiều trường hợp lỗi do AI tìm ra sau đó cũng bị một nhà nghiên cứu khác độc lập phát hiện — chứng tỏ kẻ tấn công cũng có thể tự tìm ra chúng nhanh chóng. Do đó, dự án quyết định tăng tần suất phát hành để đưa bản vá đến tay người dùng sớm hơn thay vì gom chờ chu kỳ định kỳ, đồng thời nhắc lại lộ trình loại bỏ nén SSH và tắt mặc định các thuật toán trao đổi khóa cổ điển (không hậu lượng tử) trong bản tới.

### 4. Google DeepMind ra mắt Gemini Decision 2: mô hình ra quyết định đa phương thức
- **Nguồn:** [Google DeepMind / Gemini Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) (15/12/2026)

Google DeepMind giới thiệu **Gemini Decision 2** trên Google AI Studio và Gemini for business — một mô hình chuyên biệt cho bài toán ra quyết định thay vì sinh văn bản từng từ. Mô hình nhận đầu vào đa phương thức gốc (văn bản, ảnh, âm thanh, video, PDF tối đa 256K token) cùng danh sách câu hỏi cố định (yes/no, trắc nghiệm, chấm điểm rubric) và trả về trực tiếp xác suất cho từng lựa chọn trong một bước. Gemini Decision 2 đạt **79 điểm** (đồng hạng nhất trên *Artificial Analysis Decision Index*, tăng 13 điểm), giảm độ trễ API xuống **120–170 ms** với mức giá **$0.10 / 1 triệu input token** và **$0 output token**. Trong thực tế, API này (đã xử lý hơn 30 tỷ quyết định từ tháng trước) được dùng để định tuyến agent, kiểm tra giao diện trước khi click, chấm điểm tuân thủ tài liệu dài và tái xếp hạng (reranking) trong hệ thống RAG.

### 5. Tâm sự kỹ sư DeepSeek V4.1: Viết kernel GPU và nỗi lo bị chính AI thay thế
- **Nguồn:** [Fred Gao — Inside the Mind of a DeepSeek Engineer](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) (HN Front Page)

Bài viết dịch và phân tích hồi ký cuối năm 2026 của Liu — cựu đội trưởng đội siêu máy tính Weiming (ĐH Bắc Kinh), kỹ sư gia nhập DeepSeek từ tháng 4/2025 và phụ trách kernel Attention chính cho **DeepSeek V4.1**. Liu cho biết nửa đầu năm 2026 anh đạt đỉnh cao nghề nghiệp khi tối ưu Core Attention trên NVIDIA và đẩy hiệu suất tensor unit trên nền tảng Huawei vượt **98%**, nhưng sang nửa cuối năm thì "cơn sóng thần AI" bắt đầu tự thiết kế và viết chính các kernel đó. Phản biện lại "Thuyết Ngủ Lớn" (*Big Sleep Theory* — quan điểm cho rằng AI tiến nhanh quá thì nên nghỉ ngơi chờ mô hình mới làm hết), anh nhận định tự cải tiến đệ quy (RSI) sẽ dần loại con người khỏi vòng lặp phát triển AI, nhưng nếu ngừng làm hôm nay thì mô hình tương lai sẽ không xuất hiện. Liu chọn ở lại DeepSeek vì tin tưởng mô hình mã nguồn mở sẽ phục vụ đại chúng tốt hơn là để các công ty mã nguồn đóng độc quyền công nghệ.

### 6. Meta FAIR phát hành Stem Fission: mô hình tách nguồn âm nhạc mã nguồn mở SOTA
- **Nguồn:** [GitHub: facebookresearch/stem-fission](https://github.com/facebookresearch/stem-fission) (arXiv:2612.27694)

Nhóm nghiên cứu của Meta (`facebookresearch`) vừa công bố **Stem Fission**, mô hình tách nguồn âm nhạc (music source separation) đạt chuẩn state-of-the-art, cho phép tách một bản nhạc thành 4 track riêng biệt (`vocals`, `drums`, `bass`, `other`) với trọng số phát hành theo giấy phép **MIT** trên Hugging Face. Bộ mô hình gồm 3 biến thể: `v1-Large` (1,034 tỷ tham số, 4,1 GB, 7 GB vRAM bf16 — được người nghe đánh giá chất lượng ngang bản thu gốc), `v1-Small` (444 triệu tham số, 1,8 GB, 4 GB vRAM — chạy nhanh hơn khoảng **40 lần** cho phần cứng phổ thông/on-device), và `dereverb-v1-Large` (909 triệu tham số) chuyên khử vang cho giọng hát. Kho mã nguồn cung cấp sẵn bộ suy luận tham chiếu bằng Python qua CLI và API, đồng thời gợi ý cộng đồng có thể tối ưu tốc độ hơn nữa bằng kernel tùy biến.

### 7. 40C3: Khai thác toàn chuỗi từ xa thiết bị đầu cuối Starlink không cần chạm phần cứng
- **Nguồn:** [40th Chaos Communication Congress (40C3)](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) (27/12/2026)

Tại hội nghị bảo mật **40C3**, hai nhà nghiên cứu `0x6fe1be2` và `berndoJ` đã trình diễn chuỗi khai thác từ xa đầu tiên nhắm vào thiết bị đầu cuối Starlink User Terminal ("the Dish") mà không cần tiếp xúc vật lý như phương pháp chích xung điện áp (voltage glitching) của ĐH KU Leuven trước đây. Chỉ cần truy cập vào mạng nội bộ (LAN) của thiết bị, nhóm nghiên cứu đã vượt qua hàng rào bảo vệ nhiều lớp của SpaceX gồm Secure Boot, bề mặt tấn công thu hẹp và sandbox AppArmor. Họ trích xuất firmware từ chip eMMC để giả lập, tìm ra lỗ hổng thực thi mã từ xa (RCE), phát triển kỹ thuật khai thác mới cho bộ cấp phát `mallocng` của thư viện `musl`, vượt ASLR để nạp mã trong bộ nhớ và cuối cùng khai thác lỗi kernel để thoát AppArmor giành quyền root tuyệt đối. Nhóm đã báo cáo lỗ hổng có trách nhiệm để SpaceX triển khai các bản vá bảo vệ hệ thống.

---

### Xu hướng đáng chú ý (Phân tích liên kết ngang)

- **AI đang phá vỡ chu kỳ phòng thủ – tấn công truyền thống của hạ tầng mở:** Từ việc OpenSSH 10.7 phải chuyển sang phát hành dày đặc hơn vì AI tìm lỗi ngang ngửa tốc độ hacker, đến nghi vấn kẻ tấn công dùng AI để khai thác zero-day trên Ansible Galaxy với tốc độ bất thường, năng lực quét lỗ hổng tự động bằng AI đang rút ngắn "thời gian vàng" để các đội bảo trì hạ tầng phản ứng.
- **Khủng hoảng niềm tin khi AI client kiêm vai trò kiểm soát gian lận:** Vụ mô-đun ẩn *Umber Finch* trong Claude Desktop cho thấy ranh giới mong manh giữa bảo vệ hệ thống (chống reseller/farm) và xâm phạm quyền riêng tư trên máy người dùng; trong bối cảnh các nhà phát triển có nhiều lựa chọn thay thế (như Gemini, DeepSeek hay mô hình mở), chỉ một sai lầm về minh bạch telemetry có thể kích hoạt làn sóng tẩy chay tức thì.
- **Tối ưu suy luận chuyên biệt và tự động hóa kỹ thuật lõi:** Gemini Decision 2 chứng minh xu hướng tách tác vụ định tuyến/chấm điểm khỏi các LLM sinh văn bản đắt đỏ để đưa độ trễ về mức ~120–170 ms ($0 output token). Cùng lúc, việc AI bắt đầu tự viết kernel GPU (như chia sẻ từ kỹ sư DeepSeek V4.1) cho thấy chính lớp hạ tầng tối ưu hóa AI cũng đang bước vào giai đoạn tự cải tiến đệ quy.
- **Ranh giới bảo mật phần cứng – mạng nội bộ bị thu hẹp:** Khi Starlink User Terminal bị chiếm quyền root hoàn toàn chỉ qua mạng LAN (bài báo cáo 40C3) và các kho tự động hóa như Ansible Galaxy bị xuyên thủng, giả định "an toàn bên trong mạng nội bộ hoặc qua version pinning" không còn đủ vững nếu thiếu kiểm chứng tính toàn vẹn đầu-cuối.

## Phần 2 — 5 bài trending trên XDA Developers

> **Cách lấy:** lượt AGY đọc trực tiếp XDA bị timeout (`curl: (28)`) nên AGY chuyển sang kết quả tìm kiếm + daily.dev và tự ghi "chưa đối chiếu bài gốc" (bản dự phòng: `xda-trending-2026-12-29.agy-fallback.md`). Trợ lý sau đó lấy được trang chủ XDA và 5 bài gốc bằng web_extract, nên danh sách dưới đây là 5 bài đầu trong feed "latest" của trang chủ, **đã đọc nội dung đầy đủ từng bài**. Thứ tự = thứ tự trên trang chủ XDA lúc 08:1x.

### 1. I changed one setting on my Samsung phone, and now it barely loses battery overnight
- **Ngày trên feed:** nằm trong mục "latest" của trang chủ XDA lúc 29/12/2026 08:1x (chưa lấy được timestamp đăng cụ thể)
- **Link:** https://www.xda-developers.com/changed-one-setting-on-samsung-phone-it-barely-loses-battery-overnight/
- **Tóm tắt:** Tác giả mất 12–15% pin Galaxy S25 Ultra mỗi đêm dù máy chỉ nằm trên bàn ngủ, nhưng tưởng đó là "quirk" của Android. Hoá ra thứ ông bỏ qua là **Sleep mode** trong Modes and Routines — vào Other actions bật Power saving tự động, tắt Always On Display và đổi performance profile sang Light (ưu tiên pin/nhiệt thay vì tốc độ). Điểm hay: thay vì đặt lịch cố định, ông chọn "Turn on automatically → Sleeping" để điện thoại tự kích hoạt Sleep mode khi **Galaxy Watch** phát hiện đã ngủ. Kết quả: mức hao ban đêm giảm còn 2–3% (từ 30% sáng dậy còn ~27–28%), đủ dùng cho một buổi chạy bộ sáng; ai không có Galaxy Watch vẫn làm được bằng widget Modes and Routines bấm tay.

### 2. I can't use CAD, so I gave Claude my caliper measurements and printed what it designed
- **Ngày trên feed:** nằm trong mục "latest" của trang chủ XDA lúc 29/12/2026 08:1x (chưa lấy được timestamp đăng cụ thể)
- **Link:** https://www.xda-developers.com/cant-use-cad-so-gave-claude-caliper-measurements-printed-what-it-designed/
- **Tóm tắt:** Muốn in 3D đầu phun tưới cây cho mẹ nhưng chưa từng dùng CAD và không tìm được mẫu vừa đường ống, tác giả dùng skill **text-to-cad** của Claude (repo GitHub ~30K sao). Ông chỉ đo đường kính ngoài ống bằng thước kẹp (~20 mm) rồi để Claude thiết kế: một vòng test in 10 phút để canh khít, và đầu phun chính 50 mm với 79 lỗ 1,2 mm xếp 5 vòng, socket thu 20,7→20,4 mm để lắp chặt. Thực tế in ra lỗ nhỏ hơn bản vẽ nên tia nước yếu, ông phải khoan doa lại; bản v2 sửa bằng "một câu" — yêu cầu đầu phun vặn rời được, cổ dài, có vân cầm tay, và Claude tự nhớ lỗi cũ mà tăng lỗ lên 1,9 mm dù không được nhắc. Kết luận của tác giả: đủ tốt cho chi tiết chức năng (nắp, giá đỡ, vỏ ESP32) khi chấp nhận in lại 1–2 lần, còn hình khối hữu cơ/thẩm mỹ thì vẫn cần CAD thật.

### 3. Internet radio never went away, and my old stereo plays thousands of stations now
- **Ngày trên feed:** nằm trong mục "latest" của trang chủ XDA lúc 29/12/2026 08:1x (chưa lấy được timestamp đăng cụ thể)
- **Link:** https://www.xda-developers.com/internet-radio-never-went-away-and-my-old-stereo-plays-thousands-of-stations-now/
- **Tóm tắt:** Từ nhắc lại lịch sử SHOUTcast/Winamp 1998, tác giả chỉ ra internet radio vẫn sống và dùng được trên dàn âm thanh cũ: mạng Ethernet vào receiver + app **TuneIn** có sẵn (~10.000 đài miễn phí, có gói trả phí bỏ quảng cáo) là cách dễ nhất. Nếu receiver quá cũ thì lấy app từ điện thoại/TV box/Smart TV, hoặc chạy VLC trên PC theo đường **View → Playlist → Icecast Radio Directory** rồi nối 3.5 mm vào receiver; còn có SomaFM, RadioParadise (chọn được bitrate). Vì chất lượng đài nén khá kém, ông chữa bằng cách tự dựng "đài riêng": playlist nhạc lossless từ CD rip trên NAS, phát qua Jellyfin/Navidrome + front-end Jellybox, hoặc thêm trạm internet radio vào tab Radios của Navidrome; Raspberry Pi chạy LibreELEC + add-on Radio cũng thành máy phát radio nối vào stereo.

### 4. I checked what my "smart" plugs and bulb send to the internet, and they never stop talking
- **Ngày trên feed:** nằm trong mục "latest" của trang chủ XDA lúc 29/12/2026 08:1x (chưa lấy được timestamp đăng cụ thể)
- **Link:** https://www.xda-developers.com/checked-what-smart-plugs-bulb-send-to-internet-they-never-stop-talking/
- **Tóm tắt:** Kiểm tra 1 bóng đèn + 3 ổ cắm TP-Link Tapo trên log AdGuard Home, tác giả thấy chưa tới 1.000 truy vấn/7 ngày — quá "im" nên ông bắt gói tin tại access point bằng `tcpdump` 15 phút: hoá ra các thiết bị chỉ DNS-lookup **một lần** rồi giữ kết nối mở tới hai IP của TP-Link (Amazon cloud), check-in mỗi 55 giây (riêng ổ cắm đang tắt thì 200 giây) — tức ~5.100 kết nối/ngày, mỗi chiều 31 byte, nội dung mã hoá. Thử chặn hai domain `tplinknbu.com` và `tplinkcloud.com`: Home Assistant và Tapo app trong nhà vẫn chạy, nhưng Tapo app qua 4G và **Alexa thì chết**. Vì đã chuyển sang Home Assistant, tác giả quyết định giữ blocklist — chấp nhận mất Alexa để IoT không "nói chuyện" liên tục ra ngoài.

### 5. My favorite alternative to OneNote isn't Google Keep; it's something much simpler
- **Ngày trên feed:** nằm trong mục "latest" của trang chủ XDA lúc 29/12/2026 08:1x (chưa lấy được timestamp đăng cụ thể)
- **Link:** https://www.xda-developers.com/favorite-alternative-to-onenote-isnt-google-keep-something-much-simpler/
- **Tóm tắt:** Sau nhiều năm dùng OneNote rồi thấy giao diện rối và hay lỗi sync, tác giả thử Notion, Obsidian, Google Keep — đều quá phức tạp hoặc thiếu độ linh hoạt khi viết — và dừng ở **Standard Notes**: opensource, đa nền tảng (Windows/macOS/Linux/Android/iOS + web), giao diện tối giản, có Focus Mode và chế độ offline sync lại sau. Bản miễn phí chỉ plain-text; gói Productivity ($90/năm) mới có code editor, bảng tính, folder lồng nhau, Markdown/rich text. Lý do chính tác giả chọn là **mã hoá đầu-cuối** (notes được mã hoá trên máy trước khi upload) kèm 2FA, khoá note bằng mật khẩu; đánh đổi: mất mật khẩu thì mất dữ liệu vì hệ thống không giữ khoá. Hỗ trợ self-host server bằng Docker hoặc Home Server mode trên máy nội bộ; thiếu handwriting, layout tự do và collaboration.

## Phần 3 — Hacker News: E-commerce / Thiết kế đồ hoạ / Tạo video (24h)

Quét 1.058 story trong 24h qua (Algolia) — 11 ứng viên đúng chủ đề; sau khi lọc thủ công false positive (font làm cảnh/Vim.ttf, SVG demo, pixel-art game graphics trùng từ khóa "design"), chọn 3 bài đủ 3 nhóm: 1 e-commerce + 1 thiết kế đồ hoạ + 1 tạo video.

### 1. [E-commerce] Show HN: 46% of big US retailers block AI agents vs. 4% on Shopify (593 stores)
- **Tóm tắt:** BotFleaMarket công bố báo cáo quét 593 cửa hàng trực tuyến bằng một request HTTP dữ liệu thuần (self-identify `BotFleaMarketProber/1.0`) rồi ghi nhận việc bị từ chối: 154/593 (26%) chặn, 422 (71%) mở, 17 (3%) không phản hồi. Khác biệt lớn nhất nằm ở loại cửa hàng: 90/195 nhà bán lẻ lớn của Mỹ (46%) chặn, so với chỉ 8/224 cửa hàng Shopify Mỹ (4%) trong Tranco top 100k; theo hạng site thì 44% store trong top 20.000 chặn so với 16% ở dải 20.001–100.000. Bot wall phổ biến nhất là HTTP 403 không nhận dạng (66 store), Cloudflare Turnstile (39), DataDome (15), Cloudflare block page (12). Báo cáo còn nêu hai điểm đáng chú ý: 13 store trả 2xx kèm challenge thay vì trang thật (article.com, walmart.com, lowes.com… — client chỉ kiểm status code sẽ tưởng là "mở"), và 13 store công bố giao thức agent commerce (UCP/ACP/MCP) nhưng vẫn chặn probe (ikea.com, chewy.com, wayfair.com…). Nhóm tác giả nói rõ giới hạn: chỉ đo một kiểu request (browser thật/đối tác có thể khác), không đánh giá merchant vì chặn bot là lựa chọn hợp pháp, và danh sách không phải mẫu ngẫu nhiên. Bài đã đọc đầy đủ.
- **Score/comment:** 1đ · 1 comment
- **Link:** [Bài gốc](https://botfleamarket.com/reports/stores-blocking-ai-agents) · [HN](https://news.ycombinator.com/item?id=51086961)

### 2. [Thiết kế đồ hoạ / UI] When UI Design Cared
- **Tóm tắt:** João Faraco đọc lại case study 1996 của Kent Sullivan về quá trình thiết kế UI Windows 95 và dùng nó làm gương soi cho thiết kế hiện đại. Đội ~12 người (designer, graphic designer, usability tester, CS) làm việc theo vòng lặp thật: xác định 20 tác vụ người dùng làm nhiều nhất trên Windows 3.1, chạy lab study so sánh cũ/mới, ghi hàng trăm lỗi usability vào database có tracking (giải quyết 81%, sửa một phần 8%, để mở 11% vì giới hạn kỹ thuật). Taskbar ra đời từ dữ liệu: nâng cấp kiểu "tile" cho cửa sổ thu nhỏ thất bại, phát hiện vấn đề thật là cửa sổ không luôn hiển thị → thanh taskbar cố định, một nút một app. Tác giả đối chiếu với hiện tại: affordance bị bóc dần (bevel → phẳng, không chữ giải thích), iOS giấu scrollbar/tab bar, Force Touch là "ghost interaction", Windows 11 ép tài khoản Microsoft và nhét quảng cáo, Settings tách đôi Control Panel — tức tối ưu cho công ty thay vì người dùng. Ông lưu ý mất mát kỹ thuật: native control mất → theming hệ thống, tab order, screen reader, phím tắt đều vỡ; Electron/React khiến máy mạnh gấp nghìn lần mà UI vẫn chậm hơn Windows 95 trên 8MB RAM. Kết luận: thứ đáng học từ 1995 không phải hoài niệm mà là quy trình "continuous discovery" đo vấn đề trước khi giải. Bài đã đọc đầy đủ.
- **Score/comment:** 4đ · 0 comments
- **Link:** [Bài gốc](https://joaofaraco.com.br/en/articles/when-ui-design-actually-cared/) · [HN](https://news.ycombinator.com/item?id=51080842)

### 3. [Tạo video] Show HN: AI Video API Cost Calculator (Seedance 2.6 4K, Wan 3.0, Kling 4.5, H3)
- **Tóm tắt:** Công cụ web miễn phí của lxmone.xyz tính chi phí USD khi sinh video qua API cho 6 dòng model (Seedance 2.5/2.6, Wan 3.0, Kling 4.5, MiniMax H3, PixVerse V7, HappyWan), tham số là model · mức phân giải · độ dài clip (giây) · số clip/tháng, xuất "cost/clip" và tổng chi phí kèm cách tính (ví dụ đang hiển thị mặc định: per-second ở 360p → $0.177/clip, 100 clip = $17.70). Giá lấy live từ catalog của trang; trang chủ là một SPA nên phần extract tĩnh chỉ ra form + giá mặc định, không có bảng so sánh đầy đủ giữa các model. Đây là loại tool hữu ích cho việc chọn model video theo ngân sách trước khi gọi API. (Trang render bằng JS — số liệu cụ thể của từng model chưa đọc được, chỉ xác nhận được giao diện và số mặc định qua proxy đọc trang.)
- **Score/comment:** 12đ · 0 comments
- **Link:** [Bài gốc](https://lxmone.xyz/tools/ai-video-api-cost-calculator) · [HN](https://news.ycombinator.com/item?id=51086019)

## Phần 4 — GitHub trending top 3 (đã lọc trùng 3 bản tin gần nhất)

Đã bỏ qua 2 repo top đầu vì trùng bản tin 3 ngày gần nhất: 0x0funky/agent-sprite-forge (rank 1, đã đưa tin 27/12), Thysrael/Horizon (rank 2, đã đưa tin 26/12).

1. **[thisnick/agent-wechat](https://github.com/thisnick/agent-wechat)** — Client WeChat mã nguồn mở thay thế cho desktop, CLI, API & AI agent (OpenClaw): gửi/nhận tin nhắn theo cách lập trình được, dùng cho agent tự động hoá chat. · Rust · ★ 3.549 · +841 hôm nay (rank 3) · [link](https://github.com/thisnick/agent-wechat)
2. **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** — "Autonomous Hacking Agent for Red Team": agent tự động hành xử như attacker trong bài tập red-team (recon/pentest), nhóm bảo mật phát triển. · Python · ★ 28.279 · +1.546 hôm nay (rank 4) · [link](https://github.com/BitterSecurity/Decepticon)
3. **[NVIDIA/warp](https://github.com/NVIDIA/warp)** — Framework Python của NVIDIA để viết kernel mô phỏng GPU-accelerated (robotics, ML, simulation khác), biên dịch JIT xuống CUDA. · Python · ★ 8.696 · +680 hôm nay (rank 5) · [link](https://github.com/NVIDIA/warp)
