# Chặng 2 · Đo và dựng dashboard

## Bộ metric (Bước 1)

| # | Metric | Định nghĩa | Tính từ file và cột nào | Output hay outcome | Vì sao chọn |
|---|---|---|---|---|---|
| 1 | **Tỷ lệ xem xong bài giảng (Video Completion)** | % cặp `(học viên × video)` có tổng thời lượng các đoạn duy nhất đã phát đạt `≥ 80%` độ dài video (khử trùng đoạn xem lại). | `04_video_events.csv` (`ma_hv`, `video`, `cac_doan_da_xem`) nối `03_videos.csv` (`video`, `do_dai_giay`). | **Outcome** | Đo việc người học thật sự theo dõi gần trọn bài giảng chứ không chỉ mở lên rồi thoát hay tua nhanh tới cuối. |
| 2 | **Tỷ lệ kích hoạt học thật trong 7 ngày (Activation)** | % học viên mới (giai đoạn `06/10–23/11`, đủ 7 ngày quan sát) đạt ít nhất 1 hành động giá trị (xem xong `≥ 1` video `≥ 80%`, tự viết `≥ 1` câu hỏi AI, hoặc viết `≥ 1` ý Sổ hiểu bài) trong vòng 7 ngày đầu. | `02_app_sessions.csv`, `04_video_events.csv`, `05_tutor_chat.csv`, `07_notebook_entries.csv` (`ma_hv`, `thoi_diem_vn`/`tao_luc_vn`). | **Outcome** | Tránh bẫy lấy "đăng nhập lần đầu" làm activation; đo đúng khoảnh khắc người học thật sự tiếp nhận giá trị. |
| 3 | **Tỷ lệ quay lại tuần thứ 2 (Weekly Retention)** | % học viên bắt đầu trước `17/11` quay lại hoạt động trong tuần thứ 2 (ngày 7–13 kể từ ngày hoạt động đầu tiên). | `02_app_sessions.csv`, `04_video_events.csv`, `05_tutor_chat.csv`, `07_notebook_entries.csv`, `08_notebook_events.csv` (`ma_hv`, `thoi_diem_vn`). | **Outcome** (nếu xét quay lại làm hành động giá trị) / **Output** (nếu xét mở app) | Khớp với nhịp tự nhiên theo tuần/buổi học đã rút ra ở Chặng 1. |
| 4 | **Tỷ lệ tự viết hỏi Trợ giảng AI** | % người hoạt động có ít nhất 1 tin nhắn tự viết gửi Snoop hoặc trả lời bạn học AI (loại bỏ 2 mẫu tin tự điền do bấm nút). | `05_tutor_chat.csv` (`ma_hv`, `cau_hoc_vien_viet`, `kieu`). | **Engagement** (độ sâu tương tác) | Phân biệt người chủ động suy nghĩ để hỏi với người chỉ bấm nút gợi ý thụ động. |
| 5 | **Tỷ lệ dùng & viết Sổ hiểu bài (từ 17/11)** | % người hoạt động từ `17/11` có mở tab sổ (`so_hieu_bai_opened`) và có viết ít nhất 1 ý chính (`07_notebook_entries.csv`). | `08_notebook_events.csv` (`ma_hv`, `su_kien`, `thoi_diem_vn`) & `07_notebook_entries.csv` (`ma_hv`). | **Output** (mở sổ) / **Outcome** (viết & nhận xét) | Mẫu số công bằng cho tính năng mới ra mắt `17/11`, đo rõ phễu từ tò mò mở xem tới thật sự viết. |
| 6 | **Tỷ lệ sửa lại ý chính trong Sổ hiểu bài** | % ý chính đã viết có số lần nhờ Snoop nhận xét `≥ 2` (`so_lan_nho_nhan_xet >= 2`). | `07_notebook_entries.csv` (`so_lan_nho_nhan_xet`) / `08_notebook_events.csv` (`lan_nho_nhan_xet`). | **Outcome** | Đo vòng lặp tự sửa lỗ hổng hiểu bài sau khi đọc phản hồi AI — đúng bản chất học sâu. |
| 7 | **Canh chừng · Tỷ lệ mở video nhưng tắt ngay (0%)** | % cặp `(học viên × video)` có `video_opened` nhưng phát `0` giây nào. | `04_video_events.csv` (`ma_hv`, `video`, `su_kien`, `cac_doan_da_xem`). | **Canh chừng (Guardrail)** | Phát hiện mở nhầm, lỗi tải video hoặc tình trạng "ép mở video cho có" khiến chỉ số đầu phễu bị phồng giả. |
| 8 | **Canh chừng · Độ trễ AI & Tỷ lệ hỏi lặp cùng câu** | Thời gian phản hồi trung vị của AI (`do_tre_ms`) và số lượt hỏi lặp lại từ lần thứ 2 trở lên về cùng một câu (`lan_hoi_thu_ve_cung_cau >= 2`). | `05_tutor_chat.csv` (`do_tre_ms`, `lan_hoi_thu_ve_cung_cau`). | **Canh chừng (Guardrail)** | Đảm bảo khi đẩy lượt chat AI lên thì chất lượng phản hồi không chậm đi hay khiến học viên phải hỏi đi hỏi lại vì AI trả lời chưa tới. |

**Activation:** `Ngày có dấu vết hoạt động đầu tiên trên app (02/04/05/07/08, từ 06/10–23/11)` · `Hoàn thành ≥ 1 video (≥ 80% thời lượng duy nhất), hoặc tự viết ≥ 1 tin hỏi AI, hoặc viết ≥ 1 ý chính trong Sổ hiểu bài` · `Trong vòng 7 ngày đầu (ngày 0–6)`.

**Retention (6 thành phần):**
1. **Ai:** Toàn bộ tài khoản học viên thật (đã lọc `dev`, `labcoach-k3`, `(không ghi)`) có ít nhất 1 ngày hoạt động từ `16/09` đến `16/11/2026`.
2. **Mốc bắt đầu:** Ngày có dấu vết hoạt động đầu tiên của từng học viên (không dùng `ngay_tao_tai_khoan` vì hệ thống nhập danh sách hàng loạt vào `10/09` và `05/11`).
3. **Hành vi tính là quay lại:** Có ít nhất 1 ngày hoạt động mới (hoặc nâng cao hơn: có ít nhất 1 hành động giá trị) trong khung tuần kế tiếp.
4. **Nhịp:** Theo tuần (7 ngày/kỳ), khớp với nhịp chuẩn bị theo lịch buổi lớp ở Chặng 1.
5. **Kỳ đo:** Tuần thứ 2 (ngày thứ 7 đến ngày thứ 13 kể từ mốc bắt đầu).
6. **Mẫu số:** `600` học viên sạch có ngày hoạt động đầu tiên `≤ 16/11/2026` (đủ trọn 14 ngày quan sát trước hạn xuất data `30/11`).

**North Star:** Tỷ lệ cặp `học viên × video` hoàn thành thực chất `≥ 80%` (`42,5%`) kết hợp tỷ lệ đạt kích hoạt học thật 7 ngày (`40,7%`) · **Chỉ báo sớm:** Tỷ lệ người mới tự viết câu hỏi AI hoặc hoàn thành bài đầu tiên trong 7 ngày · **Chỉ số canh chừng:** Tỷ lệ mở video `0%` (`40,5%`), độ trễ phản hồi AI (`2,44s` trung vị) và lượt hỏi lặp lại cùng câu (`26` lượt).

## Ba giả thuyết
1. Người học **chủ động tự viết câu hỏi cho Trợ giảng AI** thì **xem hết nhiều video hơn**, vì họ giải tỏa được chỗ vướng ngay lúc học thay vì chán và bỏ dở giữa chừng.
2. Người học **có sử dụng và viết Sổ hiểu bài (từ 17/11)** thì **có số ngày quay lại học nhiều hơn**, vì việc tự diễn đạt lại ý chính giúp họ gắn kết với tiến độ ôn tập.
3. Người học **tua vượt qua câu hỏi bật lên giữa video (`tua_qua_cau_hoi = 1`)** thì **tỷ lệ hoàn thành bài giảng thấp hơn**, vì họ đang lướt nhanh cho qua thay vì học thực chất.

## Lọc tài khoản (Bước 2)
- **Các nhóm đã lọc bỏ (tổng `79` / `2.115` tài khoản, còn lại `2.036` học viên):**
  1. **`dev` (`5` tài khoản):** Tạo ngày `10/09` và `14/09`, nhưng chỉ 3 tài khoản phát sinh tới `228` phiên, `1.278` video events và `134` tin nhắn chat (gồm cả `HV11B9E8` — người nhắn nhiều nhất toàn data với `81` tin thử hệ thống kiểu `"hi"`, `"hoàng sa trường sa của nước nào"`). Đây là tài khoản kỹ sư/nội bộ.
  2. **`labcoach-k3` (`21` tài khoản):** Toàn bộ là tài khoản coach/hỗ trợ (`khoa = L2-L3`, `0` hoạt động), không phải học viên.
  3. **`(không ghi)` (`53` tài khoản):** Nhóm này có 47 tài khoản tạo riêng lẻ ngày `15/09` (khác các đợt nhập lớp `10/09` và `05/11`), 2 tài khoản tạo ngày `13/10` (`HV5C2EE7`, `HV730E6C`) chuyên hỏi kiểu kiểm tra slide nội bộ (`"đây là slide của thằng nào"`, `"có phải thầy Hiếu làm slide không"`), và 3 tài khoản tạo rải rác đúng dịp ra mắt Sổ hiểu bài (`17/11`, `26/11`, `29/11`) chỉ để gõ `"hi"` và bấm thử Sổ hiểu bài. Đây là dấu hiệu tài khoản UAT/kiểm thử nội bộ nên nhóm quyết định **lọc bỏ**.
- **Lưu ý tài khoản chưa từng dùng:** Trong `2.036` học viên sạch, có **`1.362` tài khoản (`66,9%`) chưa có bất kỳ dấu vết hoạt động nào** (đặc biệt nhóm `2A` `0/148`, `2B` `1/148`, `AI20K Level 2` `17/362` gần như không dùng app). Do đó các chỉ số hành vi tính trên mẫu số **người hoạt động (`674`)** thay vì chia cho `2.036`.
- **Mức thay đổi của các con số chính trước và sau khi lọc:**
  - Tổng tài khoản: `2.115` → `2.036` (giảm `79`).
  - Người có hoạt động: `686` → `674` (giảm `12`).
  - Tin nhắn AI (`05_tutor_chat`): `2.213` → `2.049` (giảm `164` tin thử nghiệm từ `dev` và `(không ghi)`).
  - Người mở Sổ hiểu bài: `116` → `113`; người viết Sổ hiểu bài: `28` → `25` (loại bỏ `3` tài khoản thử nghiệm thuộc `dev` và `(không ghi)`).

## Năm ngã rẽ (Bước 3)

| # | Ngã rẽ | Phương án chọn | Số | Phương án bỏ | Số | Vì sao chọn |
|---|---|---|---|---|---|---|
| N1 | Lọc tài khoản | Lọc cả `dev` (`5`), `labcoach-k3` (`21`) và `(không ghi)` (`53`) = `79` tài khoản | `2.036` học viên · `674` hoạt động · `2.049` tin chat | Chỉ lọc `dev` + `labcoach-k3` (`26` tài khoản), giữ `(không ghi)` | `2.089` học viên · `683` hoạt động · `2.079` tin chat | Dấu vết chat của nhóm `(không ghi)` (`13/10`) cho thấy rõ hành vi UAT/kiểm tra slide nội bộ (`"slide này ai làm"`, `"có phải thầy Hiếu làm slide không"`). |
| N2 | Ai là người hoạt động, trong khoảng thời gian nào | Tính người có dấu vết ở **bất kỳ** bảng hành vi nào (`02, 04, 05, 07, 08`) trên toàn giai đoạn `16/09–30/11`, nhưng **mỗi tỷ lệ tự khớp mẫu số theo đúng cửa sổ ghi nhận** | `674` người hoạt động toàn kỳ (`589` từ `06/10`; `314` từ `17/11`) | Chỉ tính người có `session_started` trong `02_app_sessions` (bỏ qua `73` người chỉ có chat/video sớm trước khi file 02 ổn định) | `573` người có `session_started` | File `05` ghi từ `16/09` trong khi `02` ghi từ `25/09` và `04` từ `06/10`; chọn hợp nhất toàn bộ nhưng khóa chặt mẫu số cùng cửa sổ giúp không bỏ sót người học thật ở giai đoạn K4 mà vẫn không lệch mẫu số. |
| N3 | Thế nào là xem hết (và một lượt xem là gì) | Một lượt xem là mỗi cặp **`(học viên × video)`**; xem hết khi tổng các đoạn **duy nhất** đã phát (khử trùng) **`≥ 80%` `do_dai_giay`** | `42,5%` (`2.095 / 4.931` cặp có độ dài) · tương đương `35,6%` học viên xem hết `≥ 1` bài (`208 / 584`) | (a) Dựa vào cờ `video_ended` trên cặp; hoặc (b) Chia số sự kiện `video_ended / video_opened` | (a) `40,1%` (`1.977 / 4.931` cặp); (b) `23,0%` (`2.225 / 9.661` lượt mở) | `video_ended` bị gian lận khi tua thẳng tới cuối (`103` cặp có `video_ended` nhưng thực tế phát `< 80%`, `72` cặp `< 50%`); đồng thời `956` cặp có tổng giây thô `> 100%` do xem lại. Khử trùng đoạn rồi lấy ngưỡng `≥ 80%` phản ánh đúng việc đã xem. |
| N4 | Ai dùng Sổ hiểu bài, mẫu số | Tách rõ 2 tầng: **Mở sổ** (`so_hieu_bai_opened`) và **Viết ý chính** (`07_notebook_entries`), lấy mẫu số là **người hoạt động từ ngày ra mắt `17/11` (`314` người)** | Mở: `36,0%` (`113/314`) · Viết: `8,0%` (`25/314`) | Lấy mẫu số là toàn bộ `674` người hoạt động hoặc toàn bộ `2.036` tài khoản | Trên `674`: `16,8%` mở / `3,7%` viết · Trên `2.036`: `5,6%` mở / `1,2%` viết | Tính năng ra mắt `17/11/2026`, những người chỉ học trước `17/11` không hề có cơ hội thấy Sổ hiểu bài; dùng mẫu số toàn kỳ sẽ kéo tụt tỷ lệ một cách bất công. |
| N5 | Thế nào là quay lại | Đếm **số ngày dương lịch riêng biệt** có hoạt động (và đối chiếu thêm tỷ lệ quay lại ở **Tuần 2: ngày 7–13**) | `61,1%` (`412 / 674` có `≥ 2` ngày hoạt động) · Tuần 2: `28,5%` (`171 / 600`) | Đếm số `session_started >= 2` trong file `02` | `57,1%` (`327 / 573` có `≥ 2` phiên) · `49,7%` (`285 / 573` có `≥ 2` ngày phiên) | Một người mở tab để suốt cả ngày hoặc mở nhầm nhiều lần trong 1 buổi sẽ làm số `session_started` bị nhiễu; đếm theo ngày riêng biệt và cohort Tuần 2 sát với nhịp tự nhiên theo tuần hơn. |

## Kiểm tay 10 cặp người × video (Bước 4)
Chọn ngẫu nhiên (`seed = 20`) 10 cặp `(học viên × video)` sạch có độ dài trong `04_video_events.csv` để đọc từng dòng log và đối chiếu với luật `≥ 80% thời lượng duy nhất`:

| # | Cặp `(ma_hv, video)` | Tóm tắt log đọc tay | Luật `≥ 80%` | Kết luận đọc tay | Khớp? |
|---|---|---|---|---|---|
| 1 | `HV372AC3 × d08-r1-v06` (`234,2s`) | Mở `0s` → chạy tuần tự `0–74.4`, `74.4–82.6`, `82.6–112.9`, `112.9–234.2` → `ended` | Xem hết (`100,0%`) | Xem hết | Khớp |
| 2 | `HV61FDC6 × d01-r1-v01` (`343,8s`) | Chỉ 1 dòng `video_opened`, không có dòng phát nào | Chưa (`0,0%`) | Chưa xem hết | Khớp |
| 3 | `HV2CCF09 × d03-r2-v03` (`158,8s`) | Chạy liên tục `0–52.5`, `52.5–66.2`, `66.2–90.5`, `90.5–158.8` → `ended` | Xem hết (`100,0%`) | Xem hết | Khớp |
| 4 | `HV7980F0 × d01-r1-v01` (`343,8s`) | Xem tới cuối, tua lùi 2 lần (`82.5→59.8`, `241.3→217.5`), tổng thô `113,5%`, duy nhất `100,0%` | Xem hết (`100,0%`) | Xem hết | Khớp |
| 5 | `HVF8A342 × d01-r1-v03` (`195,1s`) | Mở ngày 09/11 rồi xem thật ngày 29/11, tua về `0` ở giây `44.7`, tổng thô `139,3%`, duy nhất `100,0%` | Xem hết (`100,0%`) | Xem hết | Khớp |
| 6 | `HV40DBB4 × d08-r1-v01` (`279,9s`) | Xem đủ `0–279.9s` (`ended`), sau đó mở lại xem đoạn cuối `269.5–279.9` | Xem hết (`100,0%`) | Xem hết | Khớp |
| 7 | `HV0C884D × d01-r1-v01` (`343,8s`) | `video_opened` rồi 9 dòng `hidden` rỗng suốt 1 giờ (`09:19–10:29`), không phát giây nào | Chưa (`0,0%`) | Chưa xem hết | Khớp |
| 8 | `HVA64091 × d26-r1-v07` (`910,7s`) | Mở từ giây `382.5` (`mo=382.5`), phát `382.5–393.8`, sau đó nhảy từ `393.8–910.7` chỉ trong 7 giây thực (`09:17:22→09:17:29`) rồi bắn `video_ended` | Chưa (`58,0%`) | Chưa xem hết (có `video_ended` nhưng không có log nửa đầu bài & đoạn cuối tăng bất thường) | Khớp (phát hiện cờ `video_ended` bị sai) |
| 9 | `HVA2A05F × d01-r1-v04` (`122,5s`) | Chỉ 1 dòng `video_opened`, không phát giây nào | Chưa (`0,0%`) | Chưa xem hết | Khớp |
| 10 | `HV233925 × d02-r2-v03` (`174,2s`) | Mở lại 3 lần rồi phát tuần tự từ `0` đến `174.2s` → `ended` | Xem hết (`100,0%`) | Xem hết | Khớp |

**Khớp `10 / 10`.** Trường hợp #8 (`HVA64091 × d26-r1-v07`) là bằng chứng rõ nhất cho thấy nếu chỉ tin vào sự kiện `video_ended` sẽ kết luận sai, vì học viên chỉ phát `58,0%` độ dài trong log và tua/nhảy mất nửa đầu bài.

## Đối chiếu với AI (Bước 4)
*(Ghi chú: Số đối chiếu bên dưới là kết quả tính thô không qua các bước lọc & ngã rẽ, đại diện cho cách AI mặc định thường trả lời khi hỏi thẳng trên data gốc mà không đặt luật rõ ràng. Nhóm có thể dán thêm nguyên văn câu trả lời từ một công cụ AI thứ hai ở chế độ không huấn luyện nếu muốn đối chiếu thêm.)*

**Câu hỏi 1:** "Bao nhiêu % người học xem hết video?"
- **Cách tính mặc định (chưa lọc & dựa `video_ended`):** Nếu chia số người có `video_ended` cho toàn bộ `2.115` tài khoản ra **`10,1%`** (`214 / 2.115`), hoặc chia cho `594` người mở video ra **`36,0%`** (`214 / 594`), hoặc chia tổng sự kiện `video_ended / video_opened` ra **`22,5%`** (`2.264 / 10.082`).
- **Số của chúng tôi:** **`42,5%`** số cặp `học viên × video` sạch đạt `≥ 80%` thời lượng duy nhất (`2.095 / 4.931`), tương đương **`35,6%`** học viên xem video hoàn thành ít nhất 1 bài (`208 / 584`).
- **Khác ở đâu, vì sao, bên nào đúng hơn:** Cách tính thô không nói rõ đơn vị tính (người, cặp hay lượt mở), không lọc tài khoản `dev`/`(không ghi)`, và tin tuyệt đối vào `video_ended` (bị lọt `103` cặp xem `< 80%` vẫn bắn `video_ended`, đồng thời bỏ sót những cặp xem `80–99%` rồi chuyển bài mà chưa chạm giây cuối). Luật của chúng tôi đúng hơn vì tách rạch ròi đơn vị đo và khử trùng khoảng giây thực phát.

**Câu hỏi 2:** "Bao nhiêu % người học dùng trợ giảng AI?"
- **Cách tính mặc định (chưa lọc & gộp cả nút bấm):** Chia `299` người có tin trong `05_tutor_chat.csv` cho `2.115` tài khoản ra **`14,1%`** (`299 / 2.115`), hoặc chia cho `686` người hoạt động ra **`43,6%`** (`299 / 686`).
- **Số của chúng tôi:** **`38,9%`** người hoạt động **tự viết** câu hỏi/trả lời cho AI (`262 / 674`), hoặc **`43,2%`** nếu tính cả người chỉ bấm nút gợi ý (`291 / 674`).
- **Khác ở đâu, vì sao:** Cách tính mặc định gộp `10` tài khoản thử nghiệm/`dev` vào số liệu, và gộp chung `525` lượt **bấm nút có sẵn** (`25,6%` tổng số tin) vào chung với tin học viên tự suy nghĩ viết ra (`1.524` tin, `74,4%`). Việc tách riêng tỷ lệ tự viết (`38,9%`) phản ánh đúng mức độ chủ động thực sự của người học.

## Dashboard (Bước 5)

**Ảnh dashboard:** [`dashboard/dashboard.png`](file:///Users/tandat/Documents/ai-action-lab/K5-Track1-Day20-TranvaDat/work/dashboard/dashboard.png) · **Nguồn:** [`dashboard/dashboard.html`](file:///Users/tandat/Documents/ai-action-lab/K5-Track1-Day20-TranvaDat/work/dashboard/dashboard.html) (chỉ chứa số liệu đã tổng hợp, không chứa dữ liệu gốc hay chữ của học viên).

### A. Tổng quan (6 thẻ KPI)

| Thẻ | Con số | Định nghĩa | Mẫu số | Output hay outcome |
|---|---|---|---|---|
| 1. Tỷ lệ xem xong bài giảng | `42,5%` | % cặp `học viên × video` phát được `≥ 80%` thời lượng duy nhất | `4.931` cặp sạch có độ dài | **Outcome** |
| 2. Kích hoạt học thật trong 7 ngày | `40,7%` | % người mới đạt giá trị đầu tiên (xem hết `≥ 1` bài, tự hỏi AI hoặc viết Sổ) trong 7 ngày đầu | `508` người mới (`06/10–23/11`) | **Outcome** |
| 3. Quay lại học ở tuần thứ 2 | `28,5%` | % người bắt đầu `≤ 16/11` quay lại mở app ở ngày 7–13 (hành động giá trị là `13,5%`) | `600` người sạch bắt đầu `≤ 16/11` | **Outcome** |
| 4. Tự viết câu hỏi cho Trợ giảng AI | `38,9%` | % người hoạt động có ít nhất 1 tin tự viết (cả bấm nút là `43,2%`) | `674` người hoạt động sạch | **Engagement** |
| 5. Dùng Sổ hiểu bài (từ 17/11) | `36,0%` mở · `8,0%` viết | % người hoạt động từ `17/11` mở tab sổ và thực sự tự viết ý chính | `314` người hoạt động từ `17/11` | **Output** (mở) / **Outcome** (viết) |
| 6. Canh chừng: Mở video nhưng tắt ngay | `40,5%` | % cặp `học viên × video` mở lên nhưng phát `0` giây (trễ AI trung vị `2,44s`) | `4.931` cặp sạch có độ dài | **Canh chừng** |

### B. Theo tính năng
- **Video:** `40,5%` (`1.996 / 4.931`) lượt mở không chạy được giây nào; `46,8%` rơi rụng trước mốc `10%` đầu tiên. Nhưng qua được mốc `10%` (`53,2%`) thì đường giữ chân rất phẳng, tới `42,5%` hoàn thành `≥ 80%`.
- **Trợ giảng AI:** Tin nhắn tập trung mạnh ở Ngày 1 (`496` tin) và Ngày 4 (`492` tin), chủ yếu ở phút thứ 0 (lúc mở bài) và phút thứ 3 (giữa bài). Trong `2.049` tin sạch, `74,4%` là tự viết (`1.524` tin) và `25,6%` là bấm nút gợi ý (`525` tin); trung vị phản hồi `2,44 giây`.
- **Sổ hiểu bài:** Từ `17/11` đến `30/11`, có `113` người mở sổ (`36,0%` người hoạt động giai đoạn này) nhưng chỉ `25` người viết (`8,0%`, tạo `101` bài viết). Đáng chú ý, ngày `27/11` vọt lên `45` người mở / `9` người viết / `7` người sửa lại, và **`35,6%` (`36 / 101`) bài viết được sửa lại nhờ nhận xét từ `2` lần trở lên**.

### C. Phân nhóm người dùng (điền ở Chặng 4)

### Ba insight

| # | Điều thấy (có số) | Vì sao có thể như vậy | Nên làm gì hoặc kiểm gì tiếp |
|---|---|---|---|
| 1 | **Kiểm Giả thuyết 1:** Trong `584` học viên xem video, nhóm có tự viết câu hỏi AI (`185` người) hoàn thành trung bình **`7,41` video** (`62,2%` xong `≥ 1` bài), gấp **`4,1` lần** nhóm không tự hỏi (`399` người: **`1,81` video**, `23,3%` xong `≥ 1` bài). | Hoặc Trợ giảng AI giúp tháo gỡ điểm vướng nên học viên học tiếp tới cuối, hoặc chính những học viên chăm chỉ sẵn mới vừa xem hết vừa tích cực hỏi AI. | Ở Chặng 3–4, đọc nội dung chat và phân tách theo nhóm mức chủ động để xem AI thật sự giúp hiểu hay chủ yếu đi kèm nhóm học chăm. |
| 2 | **Điểm nghẽn Video nằm ngay cửa vào:** **`40,5%`** (`1.996 / 4.931`) lượt mở video không chạy nổi `1` giây (`46,8%` rớt trước mốc `10%`), trong khi qua được `10%` thì đa số đi hết tới `≥ 80%`. | Học viên có thể bấm mở nhầm video khi tìm bài, bị chậm tải hoặc mất kiên nhẫn ngay phần mở đầu trước khi vào nội dung chính. | Kiểm tra tốc độ tải trình phát và thiết kế lại 30 giây mở đầu / tóm tắt mục tiêu bài học; đồng thời không tính `video_opened` là tương tác thực chất. |
| 3 | **Kiểm Giả thuyết 2 & 3:** Người viết Sổ hiểu bài (`25` người) không hoạt động nhiều ngày hơn hẳn nhóm còn lại (`4,92` so với `4,97` ngày từ `17/11`), nhưng **`35,6%` (`36 / 101`) bài viết được sửa lại `≥ 2` lần**. Ở chiều ngược lại, các lượt tua qua câu hỏi giữa bài (`15` cặp) chỉ có **`20,0%`** hoàn thành so với **`56,6%`** ở nhóm không tua qua câu hỏi. | Thời gian từ `17/11` tới `30/11` mới chỉ là `14` ngày nên chưa đủ dài để kết luận tác động của Sổ hiểu bài lên retention dài hạn (Giả thuyết 2: **chưa đủ data**). Tuy nhiên chất lượng sửa bài lặp lại rất hứa hẹn, còn hành vi tua qua câu hỏi báo hiệu tình trạng học lướt (Giả thuyết 3: **có xu hướng đúng** nhưng cỡ mẫu tua qua câu hỏi còn nhỏ `n = 15`). | Theo dõi tiếp nhóm viết Sổ hiểu bài sang tuần 3–4, và tìm hiểu vì sao `88` người mở Sổ (`113 - 25`) lại thoát ra mà không viết chữ nào (thiếu gợi ý mẫu hay ngại viết dài?). |

**Tổng kết kiểm 3 giả thuyết Bước 1:**
- **Giả thuyết 1 (tự hỏi AI ↔ xem hết nhiều hơn):** **Đúng về mặt tương quan** (`7,41` vs `1,81` video hoàn thành; cần kiểm tra thêm yếu tố tự chọn lọc ở Chặng 4).
- **Giả thuyết 2 (viết Sổ hiểu bài ↔ quay lại nhiều ngày hơn):** **Chưa đủ data** để khẳng định khác biệt (`4,92` vs `4,97` ngày trong 14 ngày đầu từ `17/11`).
- **Giả thuyết 3 (tua qua câu hỏi ↔ hoàn thành thấp hơn):** **Ủng hộ giả thuyết** (`20,0%` vs `56,6%`), nhưng mẫu sự kiện `tua_qua_cau_hoi = 1` còn nhỏ (`n = 15` cặp).
