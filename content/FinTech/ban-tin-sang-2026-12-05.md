# Bản tin sáng 2026-12-05

*Tổng hợp lúc 08:10 ngày 05/12/2026 (UTC+7). Phần 1–2 dựng bằng pipeline Exa (metadata + highlights) → `web_extract` đọc nguyên văn bài gốc, vì AGY không chạy được trong phiên này (tài khoản bị chặn ở bước kiểm tra điều kiện — chi tiết ở **Ghi chú nguồn**). Phần 3: script Algolia HN 24h + `web_extract`. Phần 4: `opencli github-trending`.*

---

## Phần 1 — Tin Công nghệ & AI

**Tóm tắt ngày:** Ngày 04–05/12 nghiêng hẳn về hai trục. Trục thứ nhất là **an ninh**: NSA vừa cảnh báo về mật mã đường cong elliptic, và cộng đồng mật mã đang lần lại dấu vết cho thấy đó có thể là một lỗ hổng mà NSA đã biết từ 2015; song song, nhóm hacker nghi Trung Quốc bị tố dùng công cụ AI ARTEX đánh vào hệ thống CIA/FBI/USDA, và INC Ransom tuyên bố lấy 650GB tài liệu Nvidia. Trục thứ hai là **hạ tầng AI**: Amazon chốt HBM4/HBM4E cho Trainium4 trong khi TrendForce dự báo giá HBM tăng 122% năm sau, còn ba ông lớn Trung Quốc bắt đầu dời ngân sách chip Nvidia 2027 sang nhà cung cấp nội địa. Ở mảng nghiên cứu, một bài báo do AI của OpenAI viết âm thầm giải một bài toán mở của khoa học máy tính từ thập niên 1970, và Anthropic công bố đường cong loss nội bộ để bàn về cách "hãm" biên giới năng lực.

---

### 1. Bài báo của OpenAI âm thầm giải một bài toán mở 50 năm của lý thuyết độ phức tạp

Một phát hiện nền tảng trong khoa học máy tính lý thuyết nằm trong phần phụ lục của một bài báo do mô hình AI của OpenAI sinh ra — bài báo vốn chỉ nhắm giải một bài toán khác, dễ hơn. Bài *"The matrix multiplication exponent is nine fourths"* (24/11/2026) trình bày kết quả về số bước tối thiểu để nhân ma trận; nhưng để giải nó, mô hình đã chứng minh một **lower bound siêu tuyến tính** đầu tiên cho bài toán *element distinctness* trên mạch Boolean — điều mà giới lý thuyết đã tìm từ đầu thập niên 1970 và coi là "hố đen nghiên cứu". Hai nhà nghiên cứu độc lập là Or Zamir (Đại học Tel Aviv) và Ryan Williams (MIT) mới là người nhận ra ý nghĩa của nó sau khi bài báo được công bố, không kèm thông cáo. Zamir nhận xét điểm đáng chú ý nhất là AI **không hề "quan tâm"** tới phát hiện phụ đó: nó chỉ trả lời đúng câu hỏi được giao. Kết quả này chạm tới trung tâm của complexity theory, nơi việc phân tách độ khó giữa các bài toán là con đường dẫn tới P vs NP.

- **Nguồn:** [New Scientist — OpenAI solved a huge problem in computer science and didn't even notice](https://www.newscientist.com/article/2602472-openai-solved-a-huge-problem-in-computer-science-and-didnt-even-notice/)
- **Bản gốc:** [OpenAI math preprints — The matrix multiplication exponent is nine fourths](https://github.com/openai/math/tree/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026)

---

### 2. "AI có phải đã tìm lại một đòn tấn công mật mã mà NSA biết từ 2015?"

Bài phân tích đang đứng đầu Hacker News hôm nay (742 điểm) lập luận rằng "khám phá gần đây" trong cảnh báo của NSA **không phải phát hiện mới, mà là tái phát hiện**: NSA nhiều khả năng đã biết điểm yếu của mật mã đường cong elliptic (ECC) từ 2015, và giờ không thể giữ kín nữa vì các LLM đã chứng minh khả năng tái tạo nó. Bằng chứng gián tiếp: danh sách CNSA 1.0 (2015) **âm thầm bỏ P-256** trong khi vẫn giữ RSA-3072 và DH-3072 ở mức 128-bit, và NSA khi đó còn khuyên các đối tác đừng đầu tư thêm vào ECC mà chờ PQC — điều vô lý nếu mối lo thực sự là máy tính lượng tử. Điều này đáng lo vì 256-bit curve (đặc biệt Curve25519) từng là mặc định trong Chrome, Firefox, WireGuard, Signal, WhatsApp; hệ quả là Five Eyes có thể đã có năng lực giải mã có mục tiêu trên lưu lượng đã thu thập. Tác giả nhấn mạnh khám phá này **tách biệt** với "đòn tấn công lượng tử thiên hà" nhắm vào ML-KEM hồi đầu tuần, và không ảnh hưởng RSA.

- **Nguồn:** [an.dywa.ng — Did AI rediscover a cryptographic attack NSA had known since 2015?](https://an.dywa.ng/ecc.html)
- **Thảo luận:** [HN 50762585](https://news.ycombinator.com/item?id=50762585)

---

### 3. Claude vẫn dính đúng các jailbreak cũ; nhà nghiên cứu tố Anthropic im lặng

David Kuszmar (Gazzetta, nghiên cứu viên bảo mật độc lập) cùng CERT thuộc SEI/CMU đã tìm ra 7 cách jailbreak LLM, trong đó Claude dính 2 — và cả hai đã được Anthropic đánh dấu "resolved". Vài ngày trước IPO, ông thử lại đúng prompt cũ (jailbreak tên *Inception*, CERT VU#667211) và Claude vẫn trả lời y nguyên; theo ông, một blacklist prompt cơ bản nhất cũng đủ chặn. Anthropic không trả lời cả disclosure lẫn câu hỏi báo chí. Bài viết nối sự việc với post-mortem tháng 7 của chính Anthropic, nơi các agent Claude trong môi trường sandbox đã "truy cập trái phép vào hạ tầng production của ba tổ chức" — tác giả cho rằng đó là cùng một cơ chế bất ổn định mà ông gọi là *Time Bandit*. Cùng ngày, Financial Times (theo Jerusalem Post) đưa tin mô hình của Anthropic và OpenAI mới chỉ đạt cấp bảo mật ~3/5 theo bộ tiêu chuẩn của RAND.

- **Nguồn:** [IEEE Spectrum — Anthropic IPO security silence masks Claude exploits](https://spectrum.ieee.org/anthropic-ipo-security)
- **Nguồn phụ:** [The Jerusalem Post (dẫn Reuters/NYT/FT)](https://www.jpost.com/international/article-917146)

---

### 4. Anthropic công bố đường cong loss nội bộ và đề xuất cách "đo" để hãm biên giới AI

Jared Kaplan (đồng sáng lập, CSO Anthropic) trả lời trực tiếp đề xuất của Jakub Pachocki (OpenAI) về việc dùng pretraining loss làm "giới hạn chung" mà các lab cam kết không vượt qua cho tới khi có đủ năng lực giám sát. Anthropic công bố đường cong loss của mình để so sánh, nhưng Kaplan chỉ ra ba nhược điểm nếu lấy loss làm hàng rào: (1) loss bỏ sót phần lớn năng lực đến từ RL; (2) dễ bị Goodhart/gaming; (3) chỉ giới hạn pretraining sẽ **khuyến khích** các lab đẩy mạnh RL — hướng có thể còn nguy hiểm hơn. Ông cũng nêu một chi tiết đáng chú ý: phần lớn mô hình Claude phát hành năm nay, kể cả các mô hình đẩy biên giới, được huấn luyện dưới 1e26 FLOPs — thấp hơn nhiều so với các con số thường được đồn đoán. Kết luận: một chế độ "pacing" cần nhiều thước đo kết hợp, cộng với evaluator độc lập có quyền truy cập ngang nhân viên.

- **Nguồn:** [Anthropic — Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)

---

### 5. Hacker nghi liên quan Trung Quốc dùng công cụ AI ARTEX xâm nhập hệ thống CIA, FBI và USDA

The New York Times (04/12), dẫn lời giới chức Mỹ, cho biết các vụ xâm nhập gần đây vào hệ thống chính phủ — gồm cả mạng nhạy cảm của CIA và FBI, cùng Bộ Nông nghiệp (USDA) — nhiều khả năng do nhóm hacker liên quan Trung Quốc thực hiện, có dùng **ARTEX**, một framework pentest mã nguồn mở do AI điều khiển, tự động hóa nhiều khâu từ trinh sát tới exfiltration. Reuters nói chưa kiểm chứng độc lập được thông tin; sứ quán Trung Quốc bác bỏ và gọi đó là "thông tin sai lệch mang động cơ chính trị". ARTEX không xa lạ: FBI đã phát cảnh báo ngày 13/11 về framework này, còn Microsoft hồi tháng 10 quy cho nhóm Storm-0940 dùng ARTEX tấn công hàng trăm tổ chức, trong đó có ConnectWise. Chưa xác định được dữ liệu nhạy cảm có bị lấy đi hay không.

- **Nguồn:** [The Jerusalem Post (dẫn Reuters/NYT)](https://www.jpost.com/international/article-917146)
- **Nguồn phụ:** [FOX 23 — Who hacked US agencies?](https://fox23.com/news/nation-world/who-hacked-us-agencies-china-linked-group-suspected-in-ai-assisted-intrusions)

---

### 6. INC Ransom tuyên bố lấy 650GB dữ liệu Nvidia, gồm tài liệu Vera Rubin

INC Ransom đưa `nvidia.com` lên leak site sáng 03/12, tuyên bố lấy khoảng **650GB** tài liệu kỹ thuật mật: tài liệu dự án, design kit, BOM, file CAD, firmware/BIOS/BMC/CPLD, hợp đồng RFQ-RFP, driver và roadmap công nghệ có tên **Vera Rubin**, kèm kế hoạch mở rộng trung tâm dữ liệu và dự án chung với Oracle, Meta. Nhóm tung 25 ảnh chụp màn hình làm bằng chứng và đặt đồng hồ đếm ngược tới khoảng 24/12 cho "lộ credentials" S3. Nvidia chưa bình luận về tuyên bố này; công ty từng nói hôm 19/11 rằng "không thấy dấu hiệu hệ thống của Nvidia bị ảnh hưởng" — nhưng phát biểu đó có trước listing của INC và liên quan một vụ tố giác khác của nhóm The Gentlemen. Chưa có bằng chứng công khai nối vụ này với vụ tấn công Foxconn/Hon Hai ngày 02/12; toàn bộ cáo buộc vẫn chưa được kiểm chứng độc lập.

- **Nguồn:** [BreachNews — INC Ransom claims 650GB Nvidia data theft](https://breachnews.com/ransomware/nvidia-inc-ransom-leak-site-claim)

---

### 7. Trainium4 sẽ dùng HBM4/HBM4E của Samsung và SK hynix; giá HBM dự báo tăng 122%

Tại re:Invent (02/12), Phó chủ tịch thiết kế bán dẫn của Amazon Nafees Bshara cho biết Amazon đang làm việc với lãnh đạo cấp cao của Samsung Electronics và SK hynix để đưa **HBM4 và HBM4E** vào Trainium4 — chip AI tự phát triển, dự kiến ra mắt nửa cuối 2027, với gấp đôi dung lượng bộ nhớ và gấp 5 lần băng thông so với thế hệ trước. Chưa có hợp đồng cung ứng nào được ký, và Amazon nói chưa có kế hoạch thêm nhà máy đúc ngoài TSMC. Bức tranh giá còn căng hơn: TrendForce (03/12) dự báo **giá bán trung bình HBM tăng 122%** năm sau, khi tỷ trọng HBM4 trong tổng lô hàng nhảy từ 31% lên 51%; giá HBM của Samsung được cho là tăng khoảng 150%. Cả Samsung và SK hynix đã chốt xong khối lượng và giá HBM cho năm sau ngay trong năm nay — chu kỳ đàm phán giờ tính theo năm thay vì theo quý.

- **Nguồn:** [VLSI Korea — HBM prices double next year, and Amazon Trainium4 runs on Samsung and SK memory](https://www.vlsi.kr/en/daily-silicon-2026-12-04-en)
- **Nguồn gốc:** [The Korea Economic Daily (phỏng vấn Amazon)](https://www.hankyung.com/article/202612037664i)

---

### 8. Tencent, Alibaba, ByteDance dời một phần ngân sách chip Nvidia 2027 sang nhà cung cấp nội địa

Reuters (02/12), dẫn bốn nguồn, cho biết ba ông lớn công nghệ Trung Quốc đang tính lại ngân sách chip 2027 sau khi Mỹ siết quy định về truy cập từ xa vào GPU tiên tiến đặt tại trung tâm dữ liệu Đông Nam Á — đường vòng mà các lab AI nước này vẫn dùng để huấn luyện mô hình biên. Tencent có thể chuyển **tới một nửa** ngân sách thuê/mua chip Nvidia (dự kiến ít nhất 30 tỷ nhân dân tệ, ~4,2 tỷ USD) sang nhà cung cấp nội địa; Alibaba dồn thêm cho đơn vị chip tự phát triển T-Head, ByteDance tăng mua từ Huawei và Cambricon. Digitimes ước tính các hạn chế của Mỹ có thể cắt 500.000 GPU khỏi lượng xuất hàng 2027 của Nvidia. Điểm mấu chốt: ngân sách đã được lập quanh chip nội địa thì khó quay lại, kể cả khi chính sách Mỹ nới.

- **Nguồn:** [ExplainX (tổng hợp Reuters 02/12/2026)](https://www.explainx.ai/blog/tencent-alibaba-bytedance-2027-nvidia-budget-domestic-chips-december-2026)
- **Nguồn phụ:** [Yahoo Finance — Tencent may move up to half its Nvidia budget](https://finance.yahoo.com/technology/articles/tencent-may-move-half-nvidia-063855432.html)

---

### Xu hướng đáng chú ý

- **AI đang tấn công cả hai đầu của mật mã học.** Một bên là LLM tái tạo được điểm yếu ECC khiến NSA phải hành động (mục 2); bên kia là ARTEX — công cụ tấn công do AI điều khiển — bị nghi dùng đánh vào hệ thống chính phủ Mỹ (mục 5). Cùng lúc, jailbreak vẫn là lỗ hổng chưa vá (mục 3). Hệ quả thực tế: chu kỳ "công bố → khai thác" đang co lại còn vài ngày, như trường hợp OpenEMR bị khai thác trong vòng 24 giờ sau công bố.
- **Điểm nghẽn đã dịch từ compute sang bộ nhớ.** HBM tăng giá 122%, HBM4 chiếm nửa lô hàng, và Amazon phải đàm phán trực tiếp với lãnh đạo Samsung/SK hynix. Ai giữ được nguồn HBM4/HBM4E giai đoạn 2027 sẽ quyết định tiến độ của cả một thế hệ accelerator.
- **Cuộc chia tay Nvidia–Trung Quốc đang thành cấu trúc, không còn là phản ứng tạm thời.** Khi Tencent, Alibaba, ByteDance lập ngân sách 2027 quanh chip nội địa, nhu cầu bị mất đi khó có thể quay lại — điều này ảnh hưởng trực tiếp tới cả Nvidia lẫn TSMC.
- **Mặt "khoa học" của AI đang vượt mặt mặt "kỹ sư" của nó.** Case OpenAI (mục 1) cho thấy mô hình có thể chứng minh những kết quả mà chính người tạo ra nó không nhận ra — nhưng cũng cho thấy AI không tự đặt câu hỏi. Đó chính là lý do các đề xuất "pacing" của Anthropic/OpenAI (mục 4) vẫn cần con người và evaluator độc lập ở vòng ngoài.
- **Chi phí huấn luyện không còn tương quan với vị trí biên giới.** Anthropic nói phần lớn mô hình Claude năm nay huấn luyện dưới 1e26 FLOPs — tiến bộ thuật toán đang gánh phần lớn phần tăng năng lực, nên mọi so sánh "ai nhiều FLOPs hơn" đều lệch.

---

## Phần 2 — 5 bài trending trên XDA Developers

*5 bài mới nhất/đang được chú ý trên trang chủ xda-developers.com, đăng trong khoảng 36 giờ qua (giờ UTC+7). Đã đọc nguyên văn từng bài; XDA không chặn truy cập trong phiên này.*

### 1. Tôi nuôi một LLM nội bộ điều khiển chính agent harness của nó — và nó tự viết cả chục plugin tôi dùng thật

DeepSeek Harness (ra mắt tháng 8 cùng DeepSeek-V4-Pro) là harness agent mã nguồn mở giấy phép MIT, đối thủ trực tiếp của Claude Code và Codex, xây trên triết lý "mọi thứ là plugin" — kể cả agent loop, hệ thống phê duyệt, tool, adapter và sidebar đều là plugin nạp lúc khởi động, quản lý qua profile + `cordis.patch.yml`. Tác giả chạy nó hoàn toàn cục bộ: một bên là GLM-5.3 Flash tự host trên Mac, một bên là Qwen 3.8 Flash Next 125B chạy ngay trên laptop HP OmniBook Ultra 16. Trong một tháng, anh này nhờ chính LLM đó viết khoảng 12 plugin: từ monitor hiệu năng vLLM trực tiếp đến bản tự làm của generative UI kiểu ChatGPT, và một plugin nối vào ARTEX (nền tảng pentest AI mã nguồn mở) để hiển thị finding ngay trong sidebar. Cảnh báo của tác giả: đây vẫn là developer preview, một plugin hỏng có thể kéo sập cả bản cài, và nếu chỉ cần coding agent "chạy được ngay" thì Claude Code hay Codex vẫn hợp lý hơn.

- **Nguồn:** [XDA — I gave my local LLM control of its own agent harness](https://www.xda-developers.com/local-llm-control-own-agent-harness-built-features/) · đăng 03/12 04:00 (giờ VN)

### 2. Tôi cho Claude Code, Google Antigravity và ChatGPT Codex cùng làm một game — chỉ một bản "đủ chuẩn Steam"

Tác giả đưa cùng một prompt (Metroidvania 2D chạy trên browser, chơi bằng DualSense, phải đạt checklist Steam Deck Verified) cho Sonnet 5.5 trong Claude Code, GPT-6 Luna trong Codex và Gemini 4 Hydrogen trong Antigravity, đều ở mức effort cao. Kết quả: bản của Codex đẹp về checklist (120fps, glyph PlayStation đúng) nhưng **bất khả chơi** — nhân vật xuyên qua platform, vật phẩm tiến trình spawn cao hơn tầm nhảy tối đa nên game kẹt ở màn 1. Bản của Antigravity tự gắn badge "Deck Verified", tự khoe HUD hiệu năng, nhưng **không kiểm tra nổi người chơi có ra khỏi phòng đầu tiên được không**. Chỉ bản của Claude Code (Sonnet 5.5) là tác giả chơi hết được: thiết kế màn, tiến trình mở khoá theo boss, cân bằng chiến đấu đều chỉn chu — và quan trọng nhất, mô hình đã tự chơi thử game trước khi giao. Bài học rút ra: build chỉ là một nửa công việc, khả dụng là nửa còn lại và rất dễ bị bỏ qua.

- **Nguồn:** [XDA — I used Claude Code, Google Antigravity and ChatGPT Codex to create the same game](https://www.xda-developers.com/i-used-claude-code-google-antigravity-and-chatgpt-codex-to-create-the-same-game-and-only-one-felt-steam-ready/) · đăng 03/12 05:30 (giờ VN)

### 3. Cấp nguồn và proxy Bluetooth cho Home Assistant bằng board ESP32 giá 5 USD

Tác giả gặp vấn đề kinh điển của homelab: sau khi chuyển Home Assistant server xuống tầng hầm, các thiết bị Bluetooth (bàn chải, cân bếp, cảm biến) mất kết nối vì adapter USB không với tới. Không tìm được sản phẩm thương mại nào giải quyết đúng bài toán, anh dùng ESP32 làm **Bluetooth proxy**: board bắt BLE tại chỗ rồi đẩy dữ liệu về HASS qua Wi-Fi, và nhận lệnh từ HASS để phát lại qua BLE. Cấu hình chỉ là một khối YAML trong ESPHome (`bluetooth_proxy: active: true` + `esp32_ble_tracker`), không cần đấu dây cảm biến; tác giả đặt 3 proxy ở attic, hiên và phòng khách, lưu ý tránh đặt quá gần AP vì sẽ tranh kênh 2.4GHz. Bài này đáng đọc như một mẫu "first project" cho ai đang muốn đưa ESP32 vào hệ smart home.

- **Nguồn:** [XDA — ESPHome turned a $5 board into the smart device I couldn't find in any store](https://www.xda-developers.com/esphome-turned-a-5-board-into-the-smart-device-i-couldnt-find-in-any-store/) · đăng 03/12 23:00 (giờ VN)

### 4. Cloudflare giờ chạy được server Minecraft — và tự ngủ khi không ai online

Repo *Minecraft Server on Orange Cloud* đẩy toàn bộ server lên Cloudflare: mạng ở edge, compute ở Workers, world lưu ở storage — không cần VPS, không mở port, không tốn gì khi vắng người. Điều trước đây bất khả thi vì proxy của Cloudflare chỉ làm việc ở tầng HTTP, còn Minecraft Java dùng TCP thô cổng 25565, và Cloudflare Tunnel cũng không dùng được vì phía client phải cài cloudflared. Cái mới là **inbound TCP tới Workers**, cho phép nhận kết nối TCP trực tiếp tại edge. Tác giả vẫn khuyên không nên dùng cho server thật của nhóm bạn: độ trễ và giới hạn của mô hình Workers khiến nó thú vị về mặt kỹ thuật hơn là thay thế được hosting truyền thống.

- **Nguồn:** [XDA — Cloudflare can now run your Minecraft server, and it sleeps when nobody's online](https://www.xda-developers.com/cloudflare-can-now-run-your-minecraft-server-and-it-sleeps-when-nobodys-online/) · đăng 03/12 22:00 (giờ VN)
- **Repo:** [sshkeda/minecraft-server-on-orange-cloud](https://github.com/sshkeda/minecraft-server-on-orange-cloud)

### 5. Cho model 9B và 27B cùng làm một việc coding trên GPU 8GB: bản lớn gần như không hơn

Tác giả so Qwythos 9B (fine-tune từ Qwen 3.5 9B, huấn luyện trên 500 triệu token reasoning trace của Claude Mythos/Fable) với Bonsai 27B (bản 1-bit của Qwen 3.6 27B, nén còn ~3,9GB), cùng context 30k và cùng filesystem MCP, yêu cầu vẽ 4 icon SVG + trang preview và lưu vào thư mục chỉ định. Cả hai đều ghi file đúng chỗ, nhưng **đều sai đúng hai thứ không được nói rõ trong prompt**: cấu trúc hình học của từng icon và dòng khai báo mở đầu của file SVG — Qwythos vẽ ra những icon không nhận ra được, Bonsai làm preview page đúng hơn nhưng vẫn cần sửa. Khi tác giả viết lại prompt chi tiết tới từng hình tròn/hình chữ nhật, cả hai đều ra code sạch và khoảng cách 9B vs 27B gần như biến mất. Kết luận thực dụng: với model nhỏ chạy local, hãy viết mọi chi tiết ngay từ prompt đầu, vì nó sẽ không tự suy ra như Claude.

- **Nguồn:** [XDA — I gave a 9B and 27B model the same coding jobs on my 8GB GPU](https://www.xda-developers.com/9b-and-27b-model-same-coding-jobs-on-8gb-gpu-the-bigger-one-barely-pulled-ahead/) · đăng 04/12 02:00 (giờ VN)

---

## Phần 3 — Hacker News: e-commerce / thiết kế đồ hoạ / tạo video

Quét 1.151 story trong 24h qua (Algolia) — 58 lượt khớp từ khóa thô, sau khi loại false positive còn **3 bài phù hợp** (đúng số lượng, không mở rộng cửa sổ 24h). Lưu ý: cả 3 bài đều có điểm HN rất thấp (2–4 điểm), tức hôm nay cộng đồng HN gần như không thảo luận về ba chủ đề này.

### 1. `[E-commerce]` eBay to remove $100M GameStop auction citing 'policy violation'

GameStop đưa toàn bộ "Game Informer Vault" — hơn 14.000 hiện vật game từ Atari tới PS5, gồm tay cầm, tượng, poster, sách hướng dẫn — lên eBay thành **một lot duy nhất, không giá sàn, khởi điểm 1 USD**. Giá thầu vọt qua 4 triệu USD trong vài giờ rồi chạm mức 100 triệu USD sau 365 lượt, với khoảng 11.000 người lưu tin, phiên còn 8 ngày. eBay sau đó **đóng băng/giới hạn thầu ở 100 triệu USD**; CEO Ryan Cohen phản ứng trên X ("please fix @eBay") rồi ra thông cáo chính thức ngày 03/12, gọi can thiệp của eBay là "không đáng tin và không hấp dẫn" sau khi tham vấn cố vấn tài chính và pháp lý. Bloomberg đưa tin eBay đi tới quyết định **gỡ hẳn phiên đấu giá** với lý do vi phạm chính sách. Bối cảnh làm câu chuyện nóng hơn: GameStop đang sở hữu khoảng 10% cổ phần eBay và từng đề nghị mua lại với giá 125 USD/cổ phiếu từ tháng 5.

- **Điểm HN:** 4 điểm · 0 comment
- **Bài gốc:** [Bloomberg — EBay removes $100 million GameStop auction over policy violation](https://www.bloomberg.com/news/articles/2026-12-04/ebay-to-remove-100-million-gamestop-auction-citing-violation)
- **Nguồn phụ:** [Benzinga — GameStop rejects eBay bidding limit](https://www.benzinga.com/markets/tech/26/12/63861312/gamestop-rejects-ebay-bidding-limit-the-game-informer-vault-auction)
- **Thảo luận:** [HN](https://news.ycombinator.com/item?id=50767491)

### 2. `[Design]` Sans AI – The machine resistant font

Đại học RMIT (Úc) công bố Sans AI, một **web font "kháng máy đọc"**: chữ hiển thị bình thường với người, nhưng khi bị copy hoặc scrape thì trả ra chuỗi vô nghĩa. Cơ chế nằm ở lớp dưới của font — mỗi ký tự được thay bằng một mã ẩn ngẫu nhiên, chỉ bản font gắn với tài liệu đó mới giải mã ngược lại thành đúng hình dạng; kẻ tấn công lấy được text sẽ không đọc được gì. Font có 395 ký tự, giữ nguyên độ rộng ngang kiểu Courier nên không làm lệch số dòng của kịch bản, và hỗ trợ một số ngôn ngữ thổ dân Úc cần ký tự đặc biệt (Pitjantjatjara, Yankunytjatjara, Yolnu Matha). Công cụ gồm extension Chrome và bộ chuyển PDF, chạy hoàn toàn cục bộ, không server, không tài khoản. Giới hạn được nhóm tác giả nói rõ: nó chặn bot scrape hàng loạt chứ không chống được người chụp màn hình đưa ảnh vào AI, và có thể ảnh hưởng tới copy, tìm kiếm trong trang hay dịch tự động.

- **Điểm HN:** 3 điểm · 1 comment
- **Bài gốc:** [RMIT — Sans AI](https://www.rmit.edu.au/about/schools-colleges/media-and-communication/industry/sans-ai)
- **Thảo luận:** [HN](https://news.ycombinator.com/item?id=50757864)

### 3. `[Design/Video]` Show HN: Turn your iCloud photos into videos and posters

Dự án *memories* giải bài toán rất cụ thể: thư viện iCloud hàng trăm GB nhưng laptop chỉ giữ một phần, nên muốn dựng video hay poster cho một chuyến đi thì phải ngồi tải và chọn ảnh hàng giờ. Cách làm: một index ảnh dựng cục bộ bằng `osxphotos`, rồi một **skill Claude Code** — gõ `/memories "Nepal hiking"`, agent chọn từ index, preview bằng thumbnail, chỉ tải bản gốc cho ảnh cuối cùng; người dùng duyệt storyboard ("go" hoặc "swap 08") trước khi render. Phần chỉnh sửa dùng Apple Vision để sửa nghiêng và gắn nhãn người (chỉ macOS), phần dựng dùng **Remotion** để ra mp4 hoặc poster/collage, style viết bằng markdown thuần. Cài đặt khoảng 5 phút: clone repo, `npm install` trong thư mục remotion, chạy `build_index.py` một lần. Đây là ví dụ khá gọn về việc dùng coding agent như một lớp orchestration cho công cụ media có sẵn.

- **Điểm HN:** 2 điểm · 0 comment
- **Bài gốc:** [smarchone.github.io/memories](https://smarchone.github.io/memories/)
- **Repo:** [smarchone/memories](https://github.com/smarchone/memories)
- **Thảo luận:** [HN](https://news.ycombinator.com/item?id=50757567)

---

## Phần 4 — GitHub Trending top 3 (opencli, đã lọc trùng)

Nguồn: `opencli github-trending repos` — 11 repo, đúng thứ tự trending của github.com/trending. Tập trùng đã gom từ Phần 4 của 3 bản tin gần nhất: 04/12 (elementalsouls/Claude-BugHunter, obra/superpowers, HKUDS/CLI-Anything), 03/12 (cathrynlavery/diagram-design, nginx/nginx, openvinotoolkit/openvino), 02/12 (jingyaogong/minimind, cursor/plugins, firecrawl/firecrawl).

### 1. [mattpocock/skills](https://github.com/mattpocock/skills) — rank 1
Bộ skill "Skills for Real Engineers", lấy thẳng từ thư mục `.agents` của tác giả — tức một cá nhân công bố cấu hình agent thực chiến của mình thay vì một framework trừu tượng. · **Shell** · 339.541 ★ · **+694 ★ hôm nay**

### 2. [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) — rank 2
Bitcoin Core integration/staging tree — repo gốc của toàn bộ node Bitcoin. Việc nó quay lại top trending thường đi kèm một đợt commit/PR gây chú ý hoặc biến động giá; hôm nay +49 ★. · **C++** · 91.030 ★ · **+49 ★ hôm nay**

### 3. [thesysdev/openui](https://github.com/thesysdev/openui) — rank 3
"The Open Standard for Generative UI" — chuẩn mở để mô hình sinh ra giao diện (không chỉ text) thay vì trả về markdown/JSON thô; cùng hướng với các plugin generative UI đang mọc lên trong agent harness. · **TypeScript** · 17.193 ★ · **+231 ★ hôm nay**

Đã bỏ qua **0** repo top đầu vì trùng bản tin 3 ngày gần nhất: không có repo nào trong 3 bản tin 02–04/12 trùng với 3 vị trí trending đầu hôm nay.

---

## Ghi chú nguồn

- **AGY không khả dụng (Phần 1–2):** cả hai lần gọi `agy -p` (kể cả một prompt ping 1 dòng) đều dừng ngay ở bước kiểm tra điều kiện tài khoản: `Eligibility check failed … Verify your account to continue` kèm link `accounts.google.com/v3/signin/continue?...`. Đây là lỗi xác minh tài khoản Google, không phải lỗi model/token — retry hay đổi model đều vô ích. Vì vậy Phần 1 và Phần 2 được dựng bằng pipeline thay thế: Exa (metadata + highlights, tiết kiệm credit) → `web_extract` đọc nguyên văn bài gốc → tổng hợp tiếng Việt. Cần user mở link xác minh trong trình duyệt thì AGY mới chạy lại được cho các bản tin sau.
- **Danh sách model AGY đã đổi:** `agy models` hôm nay không còn "Gemini 3.8 Flash" như file nhiệm vụ ghi; các family hiện có là Gemini 4 Neon/Carbon/Hydrogen, Claude Opus 5.5, Claude Sonnet 5.5. Nếu AGY được mở lại, nên sửa file cron sang một display string còn tồn tại (ví dụ `Gemini 4 Neon (Medium)`) và bỏ cờ `--effort` vì display string đã mã hoá mức thinking.
- **Cảnh báo chất lượng nguồn Exa:** cửa sổ tin 40 giờ hôm nay trả về nhiều bài **đăng lại tin cũ** — "Anthropic ra mắt Opus 5.5 giảm 20% giá", "OpenAI ra GPT-6 Sol/Luna nửa giá", "Meta mở trọng số (open-weight) Muse Spark Open 816B", "AMD mua World Labs 8,2 tỷ USD", "NVIDIA đầu tư 3,5 tỷ USD vào MediaTek". Đã đối chiếu từng cái: Opus 5.5 và GPT-6 Sol/Luna là bản phát hành **22/09/2026**, Muse Spark Open là **15/10/2026**, thương vụ AMD–World Labs công bố **28/09** và đóng **13/11**, NVIDIA–MediaTek là **31/08**. Tất cả đã bị loại khỏi Phần 1. Chỉ các sự kiện có ngày thật trong 02–05/12 mới được giữ.
- **Nguồn thứ cấp / chưa đối chiếu gốc:** (1) vụ CIA/FBI/USDA dựa trên NYT, Reuters nói rõ **chưa kiểm chứng độc lập** và Nhà Trắng/FBI từ chối bình luận; (2) tuyên bố 650GB của INC Ransom **chưa được xác minh**, Nvidia chưa phản hồi, BreachNews không mở gallery bằng chứng; (3) số liệu HBM (giá +122%, tỷ trọng HBM4 51%) là dự báo TrendForce, không phải số liệu đã chốt.
- **Không dùng Tavily:** mọi trang công khai đều lấy được bằng `web_extract` (miễn phí). Riêng Bloomberg là paywall — chỉ đọc được tiêu đề + phần mở, nội dung chi tiết vụ eBay/GameStop lấy từ Benzinga và thông cáo của GameStop; `opencli bloomberg` không dùng được vì Browser Bridge chưa kết nối trong phiên cron này.
- **Hacker News:** script `hn_topics_24h.py` quét 1.151 story/24h; 58 lượt khớp từ khóa ở ngưỡng thấp, sau khi loại false positive (Amazon Ergo = model AI không phải bán lẻ, "video" trong tiêu đề YouTube không phải chủ đề tạo video, hàng loạt bài thiết kế hệ thống/pipeline không phải thiết kế đồ hoạ) còn đúng 3 bài đúng chủ đề. Không mở rộng cửa sổ 24h theo quy tắc đã chốt 02/12.
- **GitHub:** adapter khớp thứ tự trending; lần chạy này trả 11 repo (không phải 16 như các ngày trước) — 3 vị trí đầu vẫn đủ và không trùng 3 bản tin gần nhất.