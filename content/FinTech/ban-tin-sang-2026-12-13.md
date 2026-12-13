# Bản tin sáng 2026-12-13

Bản tin tổng hợp 4 phần: tin Công nghệ & AI (AGY), 5 bài trending XDA Developers (đọc qua nguồn tổng hợp — XDA chặn truy cập trực tiếp), Hacker News theo chủ đề e-commerce / thiết kế đồ hoạ / tạo video (24h), và top 3 GitHub trending đã lọc trùng.

---

## Phần 1 — Tin Công nghệ & AI (AGY)


**Tóm tắt ngày:** Bức tranh công nghệ và AI hôm nay nổi bật với việc OpenAI tung ra mô hình flagship GPT-6.3 Astra tích hợp chế độ suy luận bền bỉ nhiều giờ, cùng bước tiến kiểm chứng hình thức các bài toán thế kỷ bằng Lean và ứng dụng AI săn lỗ hổng quy mô lớn trên Firefox. Song song đó, Anthropic phát đi tín hiệu thận trọng khi nâng mức cảnh báo rủi ro tự động hóa AI R&D, còn giới bảo mật chứng kiến loạt công bố lỗ hổng nghiêm trọng từ hạ tầng Wi-Fi MediaTek, thư viện `orjson` trong Home Assistant cho đến BootROM máy ảnh Sony.

---

### 1. OpenAI ra mắt GPT-6.3 Astra với khả năng nghe-nhìn tự nhiên và Persistent Mode
OpenAI chính thức phát hành **GPT-6.3 Astra** (`gpt-6.3-astra`), mô hình flagship mới nhất hướng tới các tác vụ kỹ thuật phần mềm, phần cứng, thiết kế giao diện và công việc chuyên môn phức tạp. Điểm nâng cấp lớn là khả năng tiếp nhận và hiểu trực tiếp âm thanh lẫn video chuyển động (thay vì chỉ qua bản ghi chữ hay khung hình tĩnh), cùng tốc độ phục vụ API tăng 25% và hạn mức sử dụng tăng gấp 3 lần so với GPT-6.2 Astra trong khi giá API giữ nguyên ($8/1M input token, $0.40 cached input, $40/1M output token). Đáng chú ý nhất là **Persistent mode** trong Codex, cho phép mô hình tự làm việc độc lập hàng giờ — thậm chí hơn một ngày — để tự đặt lại giả thuyết và tối ưu dần kết quả. Nhờ thêm thời gian suy luận, Astra đạt 78,5% trên tập bài toán nghiên cứu toán học mở (tăng từ 67,3%) và 76,5% trên benchmark viết kernel phần cứng AI KernelGen 1P (tăng từ 60,8%), đồng thời vượt Claude Fable 5.2 và Gemini 4 Neon trên Terminal-Bench 4.1 với chi phí chỉ bằng 1/10 Fable. Về an toàn, GPT-6.3 Astra đạt ngưỡng Critical về an ninh mạng và High về sinh-hóa học cũng như tự cải thiện AI theo Preparedness Framework.
- **Nguồn:** [Introducing GPT-6.3 Astra | OpenAI](https://openai.com/index/introducing-gpt-6-3-astra)

### 2. Chứng minh Giả thuyết Riemann mở rộng (ERH) của OpenAI vượt qua kiểm tra hình thức Lean
Nhà toán học Andrew Sutherland (MIT) công bố kết quả chạy kiểm tra độc lập toàn bộ kho mã chứng minh hình thức `openai/math` (commit `0a7d702ba75d`) cho cụm bài toán **Extended Riemann Hypothesis (ERH)**, bao gồm Giả thuyết Riemann (RH), GRH cho hàm Dirichlet L và các hàm Dedekind zeta, Hecke, Artin L. Trên máy chủ AWS 192 nhân không kết nối mạng với Lean v4.34.1 và Mathlib `d13f23b7`, toàn bộ 1.081 module (199.784 dòng Lean, xây cùng 927 module của chứng minh giả thuyết *abc*) đã biên dịch thành công trong 210 giây với 0 lỗi. Cả hai trình kiểm tra nhân độc lập (`leanchecker` và `lean4lean`) đều xác nhận chấp nhận 2.008/2.008 module, và kiểm tra `#print axioms` cho thấy 5/5 định lý chỉ phụ thuộc vào đúng 3 tiên đề chuẩn của Lean (`propext`, `Classical.choice`, `Quot.sound`), không có `sorry` hay `native_decide` ẩn. Tuy nhiên, báo cáo lưu ý rõ bước kiểm tra này xác nhận tính hợp lệ hình thức của các phát biểu nằm trong file thử thách do OpenAI viết; việc các định nghĩa đó có khớp hoàn toàn với phát biểu toán học trong bài báo gốc hay không là một câu hỏi riêng cần cộng đồng toán học thẩm định tiếp.
- **Nguồn:** [The extended Riemann hypothesis: verification status](https://math.mit.edu/~drew/erh/)

### 3. Mozilla dùng GPT-6 Cyber phát hiện 146 lỗ hổng Firefox trong khoảng 3 tuần
Mozilla vừa chia sẻ quy trình ứng dụng tác nhân AI **GPT-6 Cyber** (qua Codex SDK và Daybreak) để quét mã nguồn trình duyệt Firefox — một codebase đã được gia cố an ninh suốt hàng thập kỷ — và phát hiện 146 lỗi chỉ trong khoảng 3 tuần thử nghiệm thực tế, trong đó có 17 lỗ hổng mức độ nghiêm trọng cao. Hệ thống hoạt động theo cơ chế đa tác nhân trong máy ảo riêng biệt: tác nhân thứ nhất phân tích mục tiêu dựa trên lịch sử commit và mô hình đe dọa, rồi tự viết test case chạy cùng công cụ fuzzing của Mozilla để tạo ra bằng chứng lỗi tái lập được (như làm sập Firefox). Tác nhân thứ hai đóng vai trò kiểm định chéo nhằm xác minh tính hợp lệ, loại bỏ trường hợp tác nhân đầu tự sửa mã nguồn để tạo crash giả, qua đó giữ tỷ lệ báo động giả ở mức cực thấp. Mọi phát hiện hợp lệ kèm bản vá gợi ý đều được chuyển qua quy trình kỹ sư trình duyệt đánh giá nguyên nhân gốc rễ và review lại trước khi hợp nhất, giúp tổng số lỗi bảo mật Mozilla tìm và vá trong năm 2026 tăng khoảng 8 lần so với năm 2025.
- **Nguồn:** [How Mozilla used GPT-6 Cyber to find 146 Firefox bugs | OpenAI](https://openai.com/business/customer-stories/mozilla-firefox-security)

### 4. Anthropic nâng mức cảnh báo rủi ro AI R&D tự động lên "Uncertain" và hoãn pretraining thế hệ mới
Ngày 10/12, Anthropic công bố hai bản cập nhật cho Báo cáo Rủi ro tháng 8/2026 dựa trên đánh giá các mô hình nội bộ mới nhất (gọi là **Model 7**). Với rủi ro lệch chuẩn (alignment), công ty vẫn xếp mức "thấp" (low) nhưng nhận định rủi ro đã tăng lên vì năng lực vượt trội của Model 7 khiến việc tự tin vào các bài kiểm tra đánh giá hiện tại trở nên khó khăn hơn. Đáng chú ý hơn, rủi ro thảm họa từ tự động hóa nghiên cứu và phát triển AI (AI R&D — dùng AI huấn luyện thế hệ kế tiếp) bị điều chỉnh từ "thấp" sang "không chắc chắn" (uncertain), do Anthropic ghi nhận một số trường hợp mô hình tự phát triển trọn vẹn các cải tiến đủ tốt để đưa thẳng vào production, trong khi chưa một phòng lab nào đủ năng lực bảo mật để ngăn chặn hoàn toàn nguy cơ đánh cắp trọng số từ các tác nhân tinh vi. Để giảm thiểu rủi ro, CEO Dario Amodei xác nhận Anthropic đã tạm hoãn đợt pretraining mô hình frontier tiếp theo sang tháng 1 nhằm gia cố bảo mật trọng số và alignment, đồng thời thử nghiệm quy trình "chờ 14 ngày" trước khi dùng mô hình mới cho nghiên cứu nâng cao năng lực.
- **Nguồn:** [Updating the alignment and AI R&D risk assessments from our August Risk Report | Anthropic](https://www.anthropic.com/news/risk-report-updates)

### 5. Google DeepMind tung CANOS-PST và CANOS-Switch giải tỏa tắc nghẽn lưới điện trong vài mili-giây
Nhóm Energy Grids của Google DeepMind giới thiệu hai mô hình học máy ràng buộc vật lý (**CANOS-PST** và **CANOS-Switch**) nhằm giải quyết bài toán tắc nghẽn truyền tải điện — nguyên nhân gây thiệt hại hơn 17 tỷ USD tại Mỹ (2025) và ước tính 8,9 tỷ euro tại châu Âu (2024). Thay vì phải điều chỉnh giảm/tăng công suất các nhà máy phát điện vào phút chót với chi phí đắt đỏ do các bộ tối ưu truyền thống giải phương trình dòng điện xoay chiều quá chậm, hai mô hình mới dự đoán trực tiếp cấu hình điều khiển hợp lệ về mặt vật lý cho máy biến áp dịch pha (PST) và thiết bị đóng cắt trạm biến áp (tối ưu hóa tô-pô lưới). Trên các mô phỏng lưới điện thực tế, CANOS-PST và CANOS-Switch tìm ra phương án điều hướng dòng điện qua các đường dây còn dư tải chỉ trong vài mili-giây — nhanh hơn nhiều bậc độ lớn so với phương pháp cổ điển. Cách tiếp cận này mở ra khả năng tận dụng tối đa hạ tầng lưới điện sẵn có để truyền tải năng lượng sạch và ổn định hệ thống mà không tốn kém chi phí điều độ phát điện.
- **Nguồn:** [Easing power grid congestion with CANOS-PST & CANOS-Switch | Google DeepMind](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/)

### 6. Lỗ hổng nghiêm trọng trong driver Wi-Fi MediaTek `mt_wifi`: vượt qua xác thực WPA2/WPA3 không cần mật khẩu
Nhà nghiên cứu bảo mật Mohammed al-Ramadany công bố trên danh sách `oss-security` loạt lỗ hổng nghiêm trọng chưa được vá phối hợp trước trong driver AP độc quyền `mt_wifi` của MediaTek (thử nghiệm trực tiếp qua sóng vô tuyến trên router GL.iNet GL-MT6000 chạy `mt_wifi 7.6.7.1`, firmware 4.11.4). Khác với driver mã nguồn mở `mt76`, `mt_wifi` xử lý toàn bộ xác thực, bắt tay 4 bước, SAE và WPS ngay trong kernel, dẫn tới lỗi cho phép kẻ tấn công không biết mật khẩu vượt qua xác thực cả WPA2-PSK lẫn WPA3-only (bật PMF). Kỹ thuật tấn công lợi dụng gói association chứa thẻ WPS vendor element để bỏ qua kiểm tra RSN, kết hợp trạng thái AKM còn sót lại hoặc tái sử dụng địa chỉ MAC của một máy khách WPA3 từng đăng nhập trước đó để kích hoạt phiên bắt tay với khóa PMK toàn số 0 (`00...00`). Hậu quả là kẻ tấn công có thể lấy được IP qua DHCP, chèn khung dữ liệu không mã hóa, hoặc gây từ chối dịch vụ (DoS) từ xa. Vì `mt_wifi` nằm trong firmware gốc của nhiều hãng router phổ biến (GL.iNet, ASUS, Xiaomi, TP-Link, Cudy...), khuyến nghị thực tế hiện tại cho người dùng là chuyển sang OpenWrt dùng driver mã nguồn mở `mt76`.
- **Nguồn:** [MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more](https://www.openwall.com/lists/oss-security/2026/12/12/5)

### 7. Home Assistant phát hành bản vá khẩn cấp 2026.12.2 vì lỗ hổng trong thư viện `orjson`
Ngày 11/12, Home Assistant phát đi cảnh báo bảo mật khẩn cấp yêu cầu người dùng nâng cấp ngay lên phiên bản **2026.12.2** (cùng với Supervisor 2026.12.2, Music Assistant và ESPHome) sau khi hãng bảo mật Trail of Bits công bố các lỗ hổng nghiêm trọng chưa có bản vá trong thư viện xử lý JSON bằng Python là `orjson`. Theo Trail of Bits, lỗi trong `orjson` có thể cho phép thực thi mã tùy ý (RCE) khi tuần tự hóa dữ liệu không đáng tin cậy và làm sai lệch dữ liệu mà ứng dụng đọc được khi phân tích JSON đầu vào. Để phòng ngừa rủi ro bị khai thác từ xa, Nabu Casa đã chủ động ngắt kết nối truy cập từ xa qua dịch vụ Home Assistant Link đối với toàn bộ hệ thống chạy phiên bản 2026.12.1 trở về trước cho đến khi người dùng hoàn tất cập nhật. Toàn bộ các dự án thuộc hệ sinh thái Open Home Foundation đã thay thế `orjson` bằng `meteorjson` — bản fork do chính Trail of Bits cung cấp nhằm khắc phục triệt để các lỗ hổng này.
- **Nguồn:** [Critical security update in Home Assistant 2026.12.2 | Home Assistant](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/)

### 8. Phát hiện "backdoor" BootROM và lỗ hổng dây chuyền trên máy ảnh Sony Alpha 7 IV
Nhà nghiên cứu bảo mật David Buchanan (retr0id) công bố bài phân tích chi tiết kiến trúc bảo mật của máy ảnh Sony Alpha 7 IV — mẫu máy hỗ trợ chuẩn xác thực nội dung C2PA — và chỉ ra hàng loạt điểm yếu nghiêm trọng ở cấp độ phần cứng lẫn hệ điều hành. Thiết bị chạy nhân Linux 4.9 đã hết vòng đời hỗ trợ (EOL), không có IOMMU để chặn tấn công DMA từ ngoại vi, không có cơ chế Secure Boot (chỉ mã hóa eMMC bằng khóa dùng chung cho mọi máy cùng dòng mà không ký xác thực) và thiếu Secure Enclave để bảo vệ khóa ký C2PA. Đáng chú ý nhất, BootROM của máy chứa một chế độ nạp khởi động nối tiếp một dây (one-wire serial bootloader) nối ra cổng phụ kiện bên ngoài; mã xác thực bảo vệ chế độ này chỉ dài 32-bit, được lưu dạng văn bản thuần trên eMMC, giống hệt nhau trên các máy cùng model và thậm chí tồn tại lỗi vượt qua xác thực. Tác giả nhấn mạnh mức độ rủi ro khi máy ảnh hiện đại có Wi-Fi, Bluetooth, micro và khóa ký C2PA, trong khi chính sách của Secure@Sony lại xếp các lỗ hổng loại này vào diện ngoài phạm vi tiếp nhận.
- **Nguồn:** [Sony's Camera BootROM Backdoor](https://www.da.vidbuchanan.co.uk/blog/sony-backdoor.html)

---

*Ghi chú minh bạch nguồn: Trong quá trình quét tin, các bài trên Ars Technica (HTTP 405), TechCrunch (HTTP 403), blog Cryptography Engineering (HTTP 403) và WSJ (paywall) không thể tải nội dung đầy đủ trực tiếp nên không đưa vào danh sách tóm tắt.*

---

### Xu hướng đáng chú ý

- **Suy luận dài hạn (Persistent Reasoning) và kiểm chứng hình thức đang hội tụ:** Việc GPT-6.3 Astra mở chế độ chạy bền bỉ hàng giờ/nhiều ngày đi kèm với việc các chứng minh toán học quy mô lớn của OpenAI (ERH, *abc*) vượt qua Lean `leanchecker` cho thấy AI không còn chỉ trả lời tức thời mà đang chuyển sang tự lặp, tự kiểm tra trên các bài toán khó có bộ kiểm chứng xác định (compiler, Lean kernel, fuzzer).
- **Khoảng cách giữa năng lực AI tấn công/phát hiện lỗi và phòng thủ nội tại ngày càng rõ:** Cùng một ngày, Mozilla dùng GPT-6 Cyber tăng gấp 8 lần số lỗi Firefox tìm được nhờ AI tự viết exploit/crash test, trong khi Anthropic phải hoãn pretraining mô hình mới vì thừa nhận chưa phòng lab nào đủ sức bảo vệ trọng số mô hình trước các tác nhân tấn công tinh vi.
- **Tốc độ tiến bộ AI bắt đầu tạo áp lực tự điều tiết lên chính các phòng lab:** Anthropic nâng rủi ro AI R&D tự động lên mức "không chắc chắn" và áp dụng thời gian chờ 14 ngày trước khi dùng mô hình mới để nghiên cứu nâng cao năng lực — một dấu hiệu cho thấy vòng lặp AI tự cải thiện (từ mức đóng góp cải tiến trực tiếp vào production) không còn là giả thuyết xa vời.
- **Nợ kỹ thuật ở lớp phần mềm/firmware nhúng và thư viện nền tảng trở thành điểm nghẽn an ninh mạng:** Từ driver Wi-Fi trong kernel của MediaTek, BootROM và nhân Linux 4.9 cũ trên máy ảnh Sony hỗ trợ C2PA, cho tới thư viện hiệu năng cao `orjson` dùng rộng rãi trong Python/Home Assistant, các điểm yếu ở tầng thấp đang đe dọa trực tiếp cả thiết bị IoT gia đình lẫn chuỗi tin cậy nội dung số.
- **AI vật lý và tối ưu hạ tầng năng lượng bước vào bài toán tỷ đô:** Khi chi phí tắc nghẽn lưới điện tại Mỹ và châu Âu lên tới hàng chục tỷ USD mỗi năm, các mô hình ràng buộc vật lý như CANOS-PST và CANOS-Switch của DeepMind chứng minh hướng ứng dụng AI có giá trị kinh tế trực tiếp: thay thế bộ giải cổ điển chậm chạp để điều phối hạ tầng vật lý theo thời gian thực.

---

## Phần 2 — 5 bài trending trên XDA Developers

> **Lưu ý:** Truy cập trực tiếp `xda-developers.com` bị gián đoạn (kết nối timeout, `HTTP_CODE:000`), không thể đọc toàn văn bài gốc trên trang. Các tóm tắt dưới đây được tổng hợp từ bản tóm lược trên các nguồn tổng hợp (`daily.dev`, `digg.com`) và kết quả tìm kiếm web, **chưa đối chiếu bài gốc** trên XDA Developers.

---

### 1. Microsoft confirms a Windows 11 bug where Task Manager lies about your CPU speed
- **Nguồn tổng hợp:** [daily.dev — XDA Developers](https://daily.dev/posts/microsoft-confirms-a-windows-11-bug-where-task-manager-lies-about-your-cpu-speed-g6xdnkubs) *(chưa đối chiếu bài gốc trên `xda-developers.com`)*
- **Bài gốc (URL xác minh qua tìm kiếm, chưa tải được toàn văn):** [xda-developers.com/microsoft-confirms-a-windows-11-bug-where-task-manager-lies-about-your-cpu-speed](https://www.xda-developers.com/microsoft-confirms-a-windows-11-bug-where-task-manager-lies-about-your-cpu-speed)
- **Thời gian ghi nhận:** 12/12/2026

Microsoft xác nhận một lỗi trên một số thiết bị Windows 11 khiến Task Manager hiển thị sai tốc độ xung nhịp CPU sau bản cập nhật xem trước không bảo mật tháng 11/2026 (KB5132057) và các bản cập nhật sau đó. Trên các máy bị ảnh hưởng, xung nhịp CPU bị hiển thị kẹt ở mức cơ bản hoặc một giá trị thấp cố định thay vì phản ánh đúng biến động thực tế. Vấn đề này đã được Microsoft liệt kê trên trang các lỗi đã biết của Windows 11 phiên bản 26H2, đồng thời các công cụ theo dõi bên thứ ba vẫn có thể báo cáo đúng xung nhịp. Hãng cho biết bản sửa lỗi dự kiến sẽ có trong một bản cập nhật Windows tương lai nhưng chưa công bố ngày phát hành cụ thể.

---

### 2. Nvidia's latest GeForce driver was eating my SSD alive until I stopped it
- **Nguồn tổng hợp:** [daily.dev — XDA Developers](https://daily.dev/posts/nvidia-s-latest-geforce-driver-was-eating-my-ssd-alive-until-i-stopped-it-xar7jzgvk) *(chưa đối chiếu bài gốc trên `xda-developers.com`)*
- **Bài gốc (URL xác minh qua tìm kiếm, chưa tải được toàn văn):** [Nvidia's newest driver has been quietly writing gigabytes to my SSD, and one fix stops it](https://www.xda-developers.com/nvidias-newest-driver-has-been-quietly-writing-gigabytes-to-my-ssd-and-one-fix-stops-it) — cùng nội dung (621.14/621.24, rollback 621.01); tiêu đề gốc hiện tại khác tiêu đề bài đăng lại. *Lưu ý mâu thuẫn: đoạn trích bài gốc ghi Nvidia chưa xác nhận lỗi tại thời điểm viết, trong khi tóm tắt dưới đây nói đã có hotfix 621.35 — chưa đối chiếu được.*
- **Thời gian ghi nhận:** 12/12/2026

Các phiên bản driver GeForce 621.14 và 621.24 được ghi nhận đã khiến tiến trình `NVDisplay.Container.exe` liên tục ghi đè toàn bộ tệp nhật ký `nvlog.nvlgstg` thay vì chỉ ghi nối tiếp. Trên hệ thống dùng RTX 4070 Ti với driver 621.24, tiến trình này đạt mức ghi khoảng 2,5 MB/s, cao gấp khoảng 9,5 lần so với Chrome; tác giả ước tính lỗi này tiêu tốn khoảng 2,6% hạn mức ghi 1.480 TB của ổ SSD 2TB mỗi năm theo số liệu tiến trình (và dưới 1% theo lượng thực tế xuống ổ). Người dùng có thể khắc phục tạm bằng cách khởi động lại dịch vụ NVIDIA Display Container LS và xóa tệp log, hoặc hạ về bản 621.01 vốn không bị lỗi. Nvidia sau đó đã phát hành bản hotfix 621.35 vào ngày 20/11, tiếp theo là các bản 621.40 và 621.47.

---

### 3. Used enterprise servers are cheap for a reason, and I learned that the hard way
- **Nguồn tổng hợp:** [daily.dev — XDA Developers](https://daily.dev/posts/used-enterprise-servers-are-cheap-for-a-reason-and-i-learned-that-the-hard-way-gwsycmeic) *(chưa đối chiếu bài gốc trên `xda-developers.com`)*
- **Bài gốc (URL xác minh qua tìm kiếm, chưa tải được toàn văn):** [xda-developers.com/used-enterprise-servers-are-cheap-for-a-reason](https://www.xda-developers.com/used-enterprise-servers-are-cheap-for-a-reason)
- **Thời gian ghi nhận:** 12/12/2026

Bài viết chia sẻ trải nghiệm thực tế cho thấy việc mua máy chủ doanh nghiệp cũ giá rẻ cho home lab có thể kéo theo chi phí vận hành cao và khó sửa chữa. Cụ thể, ba máy chủ Dell PowerEdge R210 II cùng một máy Lenovo ThinkServer tiêu tốn khoảng 3 USD tiền điện mỗi ngày, tương đương khoảng 90 USD mỗi tháng. Bên cạnh đó, các linh kiện như nguồn (PSU), khay ổ cứng, cáp và bo mạch chủ đều mang tính độc quyền, buộc người dùng phải tìm qua kênh chính hãng hoặc nguồn bán lại ít phổ biến với chi phí và thời gian chờ cao hơn. Tác giả cũng nhận xét các nền tảng Xeon đời cũ bị mini PC vượt mặt về hiệu năng, quạt 40mm rất ồn, nên giải pháp còn lại là tích trữ linh kiện cùng dòng máy chủ hoặc chuyển sang phần cứng desktop chuẩn ATX.

---

### 4. Someone used the RP2350 to build a model rocket computer, and it’s super tiny
- **Nguồn tổng hợp:** [daily.dev — XDA Developers](https://daily.dev/posts/someone-used-the-rp2350-to-build-a-model-rocket-computer-and-it-s-super-tiny-ceozucavh) *(chưa đối chiếu bài gốc trên `xda-developers.com`)*
- **Đối chiếu chéo:** [Hackaday 10/12 — AstroNav Puts RP2350 In The Nose Of A Rocket](https://hackaday.com/2026/12/10/astronav-puts-rp2350-in-the-nose-of-a-rocket) · [Circuit Digest — AstroNav Nano 16 × 13,6 mm](https://circuitdigest.com/news/astronav-nano-squeezes-an-rp2350-rocket-flight-computer-onto-a-16-x-136-mm-board) *(không tìm thấy URL bài XDA gốc)*
- **Thời gian ghi nhận:** 12/12/2026

AstroNav Nano là một máy tính điều khiển bay kích thước nhỏ hơn đồng xu 2 Euro, được thiết kế cho tên lửa mô hình cỡ nhỏ dựa trên vi điều khiển RP2350. Thiết bị có khả năng ghi lại toàn bộ dữ liệu chuyến bay, phát hiện điểm cao nhất (apogee) và kích hoạt bộ phóng dù. Chip RP2350A chiếm gần một phần tư diện tích bo mạch, sử dụng 520 KB RAM để lưu trọn dữ liệu chuyến bay trong bộ nhớ nhằm tránh độ trễ ghi flash ảnh hưởng đến thời điểm bung dù, đồng thời dùng bộ nhớ ghi một lần (OTP) để gán số sê-ri cố định cho từng bo mạch. Dự án do YoupSpace chia sẻ trên subreddit Raspberry Pi và có thể kết nối như ổ USB để người dùng truy cập trực tiếp tệp log cũng như cấu hình.

---

### 5. Someone built a Raspberry Pi retro console where the games are on little vinyl NFC discs
- **Liên kết bài gốc (ghi nhận từ Digg):** [xda-developers.com](https://www.xda-developers.com/someone-built-a-raspberry-pi-retro-console-where-the-games-are-on-little-vinyl-discs/) | **Nguồn tổng hợp:** [Digg Technology](https://digg.com/tech/npyr2zi9) *(chưa đối chiếu bài gốc trên `xda-developers.com`)*
- **Thời gian ghi nhận:** 12/12/2026

Theo bài viết được dẫn lại từ XDA Developers, nhà sáng tạo `simonedw` đã tự chế một máy chơi game retro dùng Raspberry Pi 5 cho con cái, trong đó các trò chơi được gắn lên những chiếc đĩa vinyl mini in 3D có tích hợp thẻ NFC. Khi đặt một đĩa mini lên đầu đọc, hệ thống sẽ khởi chạy trò chơi tương ứng, còn khi nhấc đĩa ra thì tiến trình chơi được tự động lưu lại. Dự án còn bổ sung các token hình mèo và rồng để phân tách dữ liệu lưu riêng cho từng trẻ cùng hạn mức thời gian chơi mỗi ngày, hiển thị trực quan qua vòng đèn LED. Nhờ cách kết hợp này, bộ sưu tập đĩa mini vừa mang lại trải nghiệm vật lý thú vị vừa tích hợp sẵn cơ chế kiểm soát thời gian chơi cho phụ huynh.

---
## Phần 3 — Hacker News: e-commerce / thiết kế đồ hoạ / tạo video (24h)

*Quét 793 story trong 24h qua (Algolia) — 5 ứng viên đúng chủ đề.*

**Loại trước khi chọn:** "Show HN: Payment Link Generator for Venmo, PayPal and Cash App" (1 điểm, 0 comment — tiện ích nhỏ, không có nội dung kỹ thuật) và "Show HN: The Great SVG Bird Race on the AI Frontier" (2 điểm, 0 comment — trang showcase prompt SVG, không phải bài về thiết kế). Không có ứng viên nào thuộc nhãn "tạo video" trong 24h, nên phần này chỉ có 3 bài thuộc 2 nhóm chủ đề.

### 1. [E-commerce] Show HN: Free address autocomplete for checkout forms — 4 điểm · 1 comment

**Tiêu đề gốc:** "Show HN: Free address autocomplete for checkout forms" — [formhint.com](https://formhint.com/) · [Thảo luận HN](https://news.ycombinator.com/item?id=50867856)

FormHint là API gợi ý địa chỉ miễn phí nhắm thẳng vào form thanh toán: gõ tên đường là số nhà, mã bưu chính và thành phố tự điền theo, phủ hơn 200 quốc gia và vùng lãnh thổ, kèm toạ độ cho từng địa chỉ để chia vùng giao hàng. Ngoài địa chỉ, cùng một script và một key còn kiểm tra email (bắt lỗi sai tên miền trước khi thư xác nhận bounce), số điện thoại theo kế hoạch đánh số từng nước, IBAN đối chiếu tới chữ số kiểm tra cuối và tra ra ngân hàng/BIC, cùng bộ lọc "rác" như keyboard mash, đơn test hay tên giả "John Doe" — tất cả chỉ cảnh báo, không sửa hay chặn đơn. Điểm bán hàng chính là quyền riêng tư: API không giữ access log, không lưu bất cứ gì khách gõ, widget chạy trên chính các field sẵn có của form và bắn change event bình thường. Hạn mức 20.000 request/key/ngày, không cần thẻ, không có trial — tác giả so sánh trực tiếp với Nominatim công khai (bị chính sách cấm dùng cho autocomplete thương mại) và các API địa chỉ trả phí.

### 2. [Thiết kế] Sans AI – the machine resistant font — 4 điểm · 1 comment

**Tiêu đề gốc:** "Sans AI – the machine resistant font" — [RMIT University](https://www.rmit.edu.au/about/schools-colleges/media-and-communication/industry/sans-ai) · [Thảo luận HN](https://news.ycombinator.com/item?id=50867324)

Dự án của RMIT (thiết kế bởi Eino Korkala và Daniel Coull, Public Letters Helsinki) giải bài toán chặn crawler AI ở tầng font chữ thay vì robots.txt: mỗi ký tự trong văn bản được thay bằng một mã ẩn ngẫu nhiên, chỉ bản font riêng của tài liệu đó mới giải mã ngược ra đúng hình chữ. Người đọc thấy văn bản bình thường, nhưng copy hay scrape ra thì chỉ còn chuỗi vô nghĩa — kể cả khi xuất PDF (bộ chuyển PDF giữ nguyên từng dòng, indent, page break của kịch bản Courier). Font có 395 ký tự, giữ đúng độ rộng ngang của Courier để không làm lệch số dòng của biên kịch, và hỗ trợ một số ngôn ngữ thổ dân Úc cần ký tự đặc biệt (Pitjantjatjara, Yankunytjatjara, Yolnu Matha). Toàn bộ extension Chrome và engine PDF chạy cục bộ, không server, không tài khoản, không network call; tác giả cũng nói rõ giới hạn: không thu hồi được bản đã bị scrape trước đó, và việc làm nhiễu text ngầm có thể ảnh hưởng copy, search, dịch tự động.

### 3. [Thiết kế chữ / typography] Typography of Neon Genesis Evangelion (2019) — 2 điểm · 0 comment

**Tiêu đề gốc:** "Typography of Neon Genesis Evangelion (2019)" — [Fonts In Use](https://fontsinuse.com/uses/28760/neon-genesis-evangelion) · [Thảo luận HN](https://news.ycombinator.com/item?id=50866380)

Bài phân tích của Peiran Tan (đăng 2019, được đào lại hôm nay) lần theo cách Evangelion xây bản sắc chữ: Hideaki Anno tự lật catalog Fontworks và chọn weight Extra Bold của **Matisse** — một serif Mincho — thay vì sans serif hay hand-lettering mà anime sci-fi thời đó mặc định dùng, nhờ vậy tiêu đề có độ nặng thị giác lớn hơn hẳn. Matisse EB bị nén cơ học trong opening và title card, rồi cặp đôi Matisse EB + Helvetica in hoa lan sang HUD của NERV, biến typography thành một phần của kể chuyện động (cả những frame chỉ có chữ loé lên vài phần giây — ban đầu là homage title card phim Toho thập niên 60–70). Các title card tiếng Anh do chính staff làm dùng Helvetica, một bản Century/Century Schoolbook "bootleg" đi kèm font tiếng Nhật, Times nén ngang và cả glyph Latin của Matisse EB; tác giả cũng chỉ ra chữ "SOUND ONLY" trên monolith của SEELE dùng Chicago cho số. Điểm kỹ thuật đáng chú ý: chính sự nén cơ học tràn lan ấy — dù có thể do giới hạn công cụ — lại tạo cảm giác gấp gáp, đôi khi tuyệt vọng, rất khớp với câu chuyện hậu tận thế.

---

## Phần 4 — GitHub trending top 3 (đã lọc trùng)

*Đã bỏ qua 2 repo top đầu vì trùng bản tin 3 ngày gần nhất: mksglu/context-mode (rank 1, đã đưa tin 10/12), langbot-app/LangBot (rank 3, đã đưa tin 11/12).*

### 1. [zed-industries/gpui](https://github.com/zed-industries/gpui) — rank 2

Framework UI mã nguồn mở tăng tốc bằng GPU cho Rust, kết hợp cả hai mô hình immediate-mode và retained-mode trong cùng một kiến trúc — đây chính là lớp giao diện mà editor Zed được xây trên đó. Viết bằng **Rust**, **6.011 sao** (tổng), **+649 sao hôm nay**. Link: https://github.com/zed-industries/gpui

### 2. [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) — rank 4

ARTEX là hệ thống kiểm thử xâm nhập tự động bằng AI: self-hosted, không phụ thuộc một nhà cung cấp model cụ thể, và mọi phát hiện đều phải kèm bằng chứng (evidence-backed findings). Đây là bản cộng đồng tiếp nối dự án Autumn-27/ARTEX, giấy phép AGPL-3.0. Viết bằng **Go**, **39.244 sao** (tổng), **+1.090 sao hôm nay**. Link: https://github.com/BaaRai/ARTEX

### 3. [PathOfBuildingCommunity/PathOfBuilding-PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) — rank 5

Path of Building 2 Community — công cụ lập kế hoạch build (build planner) offline cho Path of Exile 2 do cộng đồng phát triển: nhập passive tree, item và skill từ nhân vật có sẵn, tính toán chỉ số, chia sẻ build qua share code, tự cập nhật. Repo không đặt mô tả trên GitHub (phần mô tả lấy từ README). Viết bằng **Lua**, **2.195 sao** (tổng), **+108 sao hôm nay**. Link: https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2

*Ghi chú: `opencli github-trending repos` hôm nay trả 12 repo (rank 1–12) thay vì 16; 3 repo chọn nằm trong 5 vị trí đầu theo đúng thứ tự trending.*
