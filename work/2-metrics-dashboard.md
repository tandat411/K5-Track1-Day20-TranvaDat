# Chặng 2 · Đo và dựng dashboard

## Bộ metric (Bước 1)

| # | Metric | Định nghĩa | Tính từ file và cột nào | Output hay outcome | Vì sao chọn |
|---|---|---|---|---|---|
| 1 | **Tỷ lệ Học sâu kết hợp Video + AI/Sổ** *(North Star)* | % người học hoạt động trong khung chung (06/10–30/11) vừa xem trọn thực chất ≥1 video (≥80% độ dài duy nhất) **vừa** có tương tác chủ động (≥1 tin AI tự viết không bấm nút **hoặc** ≥1 ý viết trong Sổ hiểu bài). | `02_app_sessions.csv`, `04_video_events.csv` (`cac_doan_da_xem`), `03_videos.csv` (`do_dai_giay`), `05_tutor_chat.csv` (`cau_hoc_vien_viet`), `07_notebook_entries.csv` | **Outcome** | Gắn trực tiếp câu hỏi của sếp: không chỉ vào mở app mà thực sự hoàn thành bài giảng và có bằng chứng xử lý kiến thức chủ động. |
| 2 | **Tỷ lệ Activation trong 7 ngày đầu** *(Chỉ báo sớm)* | % người học sạch mới vào app lần đầu (từ 06/10) hoàn thành thực chất ≥1 video (≥80% độ dài duy nhất) hoặc viết ≥1 ý trong Sổ hiểu bài trong vòng 7 ngày kể từ ngày hoạt động đầu tiên. | `02_app_sessions.csv`, `04_video_events.csv` (`thoi_diem_vn`, `cac_doan_da_xem`), `03_videos.csv` (`do_dai_giay`), `07_notebook_entries.csv` (`tao_luc_vn`) | **Outcome** | Chỉ báo sớm dự báo giữ chân cực mạnh (nhóm Activated có W1 Retention 56,1% vs 22,0% nhóm chưa đạt). |
| 3 | **Tỷ lệ Hoàn thành Video thực chất** *(Tính năng Video · Độ sâu)* | % cặp `người × video` (có `do_dai_giay`) đạt tổng các đoạn duy nhất đã phát (sau khi gộp đoạn chồng lấn) ≥ 80% `do_dai_giay` (kèm chỉ số người học hoàn thành ≥1 video). | `04_video_events.csv` (`ma_hv`, `video`, `cac_doan_da_xem`), `03_videos.csv` (`do_dai_giay`) | **Outcome** | Khắc phục hai lỗi của `video_ended` (tua thẳng tới cuối vẫn kích hoạt) và cộng thô (tính trùng đoạn tua lại làm vượt 100%). |
| 4 | **Tỷ lệ Dùng Trợ giảng AI tự viết** *(Tính năng Trợ giảng AI · Độ rộng)* | % người học hoạt động trong khung chung (06/10–30/11) gửi ≥1 tin nhắn tự viết trong `05_tutor_chat.csv` (đã tách riêng 3 dạng tin bấm nút tự điền). | `05_tutor_chat.csv` (`ma_hv`, `thoi_diem_vn`, `cau_hoc_vien_viet`), mẫu số từ tập hoạt động khung chung | **Output** *(tiệm cận outcome sau khi gắn nhãn ở Chặng 3)* | Đo mức chủ động dùng AI thực tế, tránh bị thổi phồng bởi lượt bấm nút gợi ý trên slide hoặc câu sai. |
| 5 | **Tỷ lệ Chuyển đổi & Viết Sổ hiểu bài** *(Tính năng Sổ hiểu bài · Độ sâu)* | % người học hoạt động từ ngày ra mắt sổ (17/11–30/11) viết ≥1 ý chính (kèm phễu Mở sổ → Viết → Viết lại nhờ nhận xét ≥2 lần). | `07_notebook_entries.csv` (`ma_hv`, `so_lan_nho_nhan_xet`), `08_notebook_events.csv` (`su_kien`), mẫu số người hoạt động ≥17/11 | **Outcome** | Tự diễn đạt bằng lời mình và sửa theo nhận xét của Snoop là bằng chứng gần nhất của "hiểu bài" (active recall). |
| 6 | **Retention Tuần 1 (W1)** *(Giữ chân · Tần suất theo nhịp)* | % người học hoạt động (ngày đầu tiên ≤ 23/11) có quay lại học ít nhất 1 ngày khác trong khung Ngày 7–13 kể từ ngày hoạt động đầu tiên. | `02_app_sessions.csv`, `04_video_events.csv`, `05_tutor_chat.csv`, `07_notebook_entries.csv`, `08_notebook_events.csv` (`ma_hv`, `thoi_diem_vn`/`tao_luc_vn`) | **Outcome** | Khớp với kết luận nhịp theo tuần/buổi học ở Chặng 1, tránh đánh giá sai người học chỉ vào 2–3 buổi/tuần. |
| 7 | **Tỷ lệ Tin AI tự điền từ nút bấm** *(Chỉ số canh chừng 1)* | % tin nhắn trong `05_tutor_chat.csv` (khung ≥06/10) sinh từ 3 mẫu nút tự điền (`giải thích giúp mình đoạn này...`, `Vì sao mình chọn sai câu này?`, `Mình chưa rõ ý...`). | `05_tutor_chat.csv` (`cau_hoc_vien_viet`, `thoi_diem_vn`) | **Output (Guardrail)** | Canh chừng việc đội sản phẩm đẩy chỉ số "số người dùng AI" bằng cách thêm nút gợi ý dễ bấm mà không tăng tư duy chủ động. |
| 8 | **Tỷ lệ `video_ended` giả & Độ trễ AI** *(Chỉ số canh chừng 2)* | (a) % cặp có `video_ended` nhưng đoạn duy nhất <80% (tua thẳng cuối); (b) Độ trễ phản hồi AI trung vị (`do_tre_ms`, p90). | `04_video_events.csv` (`su_kien`, `cac_doan_da_xem`), `03_videos.csv`, `05_tutor_chat.csv` (`do_tre_ms`) | **Output (Guardrail)** | Phát hiện hành vi đối phó (tua video lấy tích xanh) và kiểm soát chất lượng trải nghiệm kỹ thuật của AI. |

**Activation:**
- **Sự kiện bắt đầu:** Ngày đầu tiên tài khoản học viên sạch phát sinh bất kỳ dấu vết hoạt động nào trong khung chuẩn từ `06/10/2026` *(không dùng `ngay_tao_tai_khoan` vì >2.000 tài khoản được nhập hàng loạt ngày 10/09 và 05/11 trước khi người học mở app)*.
- **Sự kiện activation:** Hoàn thành thực chất ít nhất **1 video** (tổng đoạn duy nhất ≥ 80% `do_dai_giay`) **hoặc** viết ít nhất **1 ý chính** được Snoop nhận xét trong **Sổ hiểu bài**.
- **Khung thời gian:** Trong vòng **7 ngày** kể từ ngày hoạt động đầu tiên (Ngày 0 đến Ngày +6, khớp nhịp 1 tuần học đầu tiên).

**Retention (6 thành phần):**
1. **Ai:** Tài khoản học viên sạch (đã loại `dev`, `labcoach-k3`, `(không ghi)`) có phát sinh hoạt động từ `06/10/2026` và có ngày hoạt động đầu tiên ≤ `23/11/2026` (đủ cửa sổ quan sát trọn tuần tiếp theo trước hạn xuất data `30/11/2026`).
2. **Mốc bắt đầu:** Ngày hoạt động đầu tiên của người học trên app (Ngày 0).
3. **Hành vi tính là quay lại:** Có ít nhất 1 dấu vết học tập/sử dụng app ở bất kỳ file hành vi nào (`02`, `04`, `05`, `07`, `08`) vào một **ngày khác** nằm trong kỳ đo (không chỉ đếm `session_started` vì nhiều người giữ nguyên tab qua nhiều ngày).
4. **Nhịp:** Theo **tuần học** (7 ngày/kỳ), phù hợp với kết luận nhịp tự nhiên ở Chặng 1.
5. **Kỳ đo:** **Tuần 1 (W1: Ngày +7 đến Ngày +13)** làm chuẩn chính; theo dõi thêm **Tuần 2 (W2: Ngày +14 đến Ngày +20)** trên nhóm có ngày đầu ≤ `16/11/2026`.
6. **Mẫu số:** Toàn bộ học viên sạch thuộc cohort đủ cửa sổ quan sát (**N = 534** cho W1; **N = 515** cho W2).

**North Star:** Tỷ lệ Học sâu kết hợp Video + AI/Sổ (**19,4%**, 114/589) · **Chỉ báo sớm:** Tỷ lệ Activation 7 ngày đầu (**32,8%**, 193/589) · **Chỉ số canh chừng:** Tỷ lệ tin AI tự điền từ nút bấm (**32,5%**, 532/1.636), tỷ lệ `video_ended` giả (<80% duy nhất: **4,4%**, 87/1.977), độ trễ AI trung vị (**2,44 giây**).

## Ba giả thuyết
1. **H1 (Trợ giảng AI ↔ Hoàn thành & Giữ chân):** Người học có tự đặt câu hỏi/trao đổi với trợ giảng AI thì có tỷ lệ xem hết video và quay lại ở Tuần 1 cao hơn nhóm không dùng AI, vì họ chủ động gỡ được chỗ vướng ngay lúc học thay vì bỏ dở bài giảng.
2. **H2 (Sổ hiểu bài ↔ Độ sâu học tập):** Người học viết lại ý chính trong Sổ hiểu bài (từ 17/11) thì có tỷ lệ hoàn thành video cao hơn nhóm chỉ mở xem sổ hoặc không dùng sổ, vì việc tự tóm tắt buộc người học phải theo dõi kỹ nội dung bài.
3. **H3 (Bạn học AI ↔ Tương tác thảo luận):** Vì 4 bạn học AI chủ động lên tiếng theo mốc video (có khi hỏi ngược), phần lớn người học thấy lời bạn học AI sẽ bấm trả lời họ ít nhất một lần để thảo luận bài học.

## Lọc tài khoản (Bước 2)
Trong `01_learners.csv` có **2.115 tài khoản**. Chúng tôi kiểm tra cả cột `nhom_lop`, `khoa`, `ngay_tao_tai_khoan` lẫn hành vi thực tế ở các file log và quyết định **loại 79 tài khoản** không thuộc lớp học viên chính thức:
- **`dev` (5 tài khoản, 3 hoạt động):** Tài khoản kỹ sư nội bộ (`HV11B9E8`, `HV3A97C8`, `HVE51EB5`). Chỉ riêng 3 người này đã tạo tới **134/2.213 tin chat (6,1%)**, 228 sự kiện phiên và 1.278 sự kiện video — trong đó `HV11B9E8` (81 tin) đứng Top 1 chat toàn hệ thống và `HV3A97C8` (53 tin, 23 sự kiện sổ) thử nghiệm từ 16/09 tới 26/11.
- **`labcoach-k3` (21 tài khoản, 0 hoạt động):** Nhóm coach/trợ giảng khoá 3, không phải học viên.
- **`(không ghi)` (53 tài khoản, 9 hoạt động):** Không thuộc lớp/khoá nào (`khoa` trống), nhiều tài khoản có dấu hiệu UAT/test tạo nhỏ giọt đúng ngày phát hành hoặc hành vi bất thường — ví dụ `HVA13D3D` tạo đúng ngày ra mắt Sổ hiểu bài `17/11`, nhắn 1 tin 1 từ và viết ngay 1 bản ghi sổ lúc 10:06 sáng 17/11; `HV730E6C` tạo ngày `13/10` gửi 13 tin chat với độ dài trung vị chỉ **1 từ**.

**Phát hiện quan trọng về tài khoản chưa từng dùng:** Trong **2.036 tài khoản học viên sạch** còn lại, có tới **1.362 tài khoản (66,9%) chưa từng có bất kỳ dấu vết nào** — tập trung ở các lớp nhập danh sách hàng loạt nhưng gần như chưa triển khai Preclass: `2A` (0/148 hoạt động), `2B` (1/148, chưa xem video nào), `AI20K Level 2` (17/362 = 4,7%), so với `AI20K Level 3-4` (487/721 = **67,5%** hoạt động). Vì vậy, mọi tỷ lệ tính năng đều **không lấy mẫu số 2.036 tổng tài khoản** mà lấy mẫu số **người học đã thực sự hoạt động cùng khung thời gian**.

**Số liệu thay đổi sau khi lọc 79 tài khoản (so với chưa lọc 2.115):**
- Tổng tài khoản: `2.115` → **`2.036`** (-79) · Người có hoạt động toàn kỳ: `686` → **`674`** (-12)
- Tổng tin chat (`05_tutor_chat`): `2.213` → **`2.049`** (-164 tin, giảm **7,4%**) · Người viết Sổ hiểu bài (`07`): `28` → **`25`** (-3 người, giảm **10,7%**)
- Tổng sự kiện video (`04_video_events`): `47.673` → **`46.204`** (-1.469 sự kiện)

*(Nếu chỉ lọc `dev` + `labcoach-k3` và giữ `(không ghi)`: 2.089 tài khoản, 683 người hoạt động, 2.079 tin chat, 27 người viết sổ.)*

## Năm ngã rẽ (Bước 3)

| # | Ngã rẽ | Phương án chọn | Số | Phương án bỏ | Số | Vì sao chọn |
|---|---|---|---|---|---|---|
| **N1** | **Lọc tài khoản** | Loại **79 tài khoản** gồm `dev` (5), `labcoach-k3` (21) và `(không ghi)` (53) → còn **2.036** học viên lớp chính thức. | **674** người hoạt động toàn kỳ · **2.049** tin chat · **25** người viết sổ | Giữ toàn bộ 2.115 tài khoản *(hoặc chỉ lọc `dev` + `labcoach-k3`, giữ `(không ghi)` = 2.089)*. | Không lọc: **686** hoạt động · **2.213** tin chat · **28** viết sổ *(giữ `(không ghi)`: 683 / 2.079 / 27)* | 3 tài khoản `dev` chiếm tới 6,1% tổng tin chat; nhóm `(không ghi)` lẫn tài khoản UAT tạo đúng ngày launch 17/11 (`HVA13D3D`) và chat 1 từ (`HV730E6C`). Loại sạch giúp số phản ánh đúng học viên thật. |
| **N2** | **Ai là người hoạt động, trong khoảng thời gian nào** | Khung thời gian chung **06/10–30/11/2026** (khi cả file `02`, `04`, `05` đều đã ghi log), tính người có dấu vết ở bất kỳ file hành vi nào trong khung này. | **589** người hoạt động (`02`: 589, `04`: 584, `05`: 205; **0** người chỉ có chat mà thiếu session) | Toàn bộ thời gian **16/09–30/11/2026** trên mọi file. | **674** người hoạt động (gồm **73 người** chỉ có ở `05_tutor_chat` trước 25/09, chưa hề có log ở file `02`/`04`) | Các file bắt đầu ghi lệch tới 20 ngày (`05` từ 16/09 vs `04` từ 06/10). Dùng khung toàn kỳ sẽ đẩy 73 người tháng 9 vào mẫu số chung dù file video chưa ghi, làm sai lệch mọi tỷ lệ so sánh chéo tính năng. |
| **N3** | **Thế nào là xem hết (và một lượt xem là gì)** | Đơn vị: **cặp `người × video`** có `do_dai_giay` (4.931 cặp; tách riêng 31 cặp của 6 video thiếu độ dài). Luật xong: tổng đoạn **duy nhất** đã phát (sau khi gộp đoạn trùng) **≥ 80%** `do_dai_giay`. | **42,5%** số cặp (2.095/4.931) · **35,6%** người xem video hoàn thành ≥1 bài (208/584) | (a) Dùng `video_ended` theo cặp; (b) Cộng thô không khử trùng lặp ≥80%; (c) Chia `video_ended / video_opened`. | (a) `video_ended`: **40,1%** cặp (1.977/4.931) · **36,0%** người (210/584); (b) Cộng thô: **43,4%** cặp (948 cặp >100%!); (c) Theo lượt mở: **23,0%** (2.225/9.661) | 1 người mở cùng video trung bình 1,95 lần nên chia theo `video_opened` bị kéo tụt giả. `video_ended` bị 2 lỗi ngược nhau: **87 cặp** tua thẳng tới cuối (<80% duy nhất, 61 cặp <50%) vẫn ghi `ended`, còn **205 cặp** xem ≥80% nhưng đóng trước giây cuối. Cộng thô làm **19,2% cặp vượt 100%**. Gộp đoạn duy nhất ≥80% sát thực tế học nhất. |
| **N4** | **Ai dùng Sổ hiểu bài, mẫu số** | Tính **viết ≥1 ý chính** (`07_notebook_entries.csv`) làm hành vi dùng thật, chia cho **314 người học sạch có hoạt động từ 17/11–30/11** (ngày sổ ra mắt). | **8,0%** viết sổ (25/314) · **36,0%** mở sổ (113/314) · Chuyển đổi Mở→Viết **22,1%** | (a) Lấy "mở tab sổ" làm dùng thật; (b) Chia 25 người viết cho toàn bộ 2.036 tài khoản hoặc 674 người hoạt động toàn kỳ. | (a) Mở sổ: **36,0%** (113/314); (b) Chia 2.036 tài khoản: **1,23%**; chia 674 toàn kỳ: **3,7%** | Sổ hiểu bài mới ra mắt `17/11`: chia cho người chỉ học trước `17/11` là bất công (mẫu số sai thời điểm). Còn tính "mở tab" sẽ thổi phồng gấp **4,5 lần** vì 78% người mở chỉ ghé nhìn giao diện rồi đóng mà chưa viết gì. |
| **N5** | **Thế nào là quay lại** | Đếm **số ngày hoạt động duy nhất ≥ 2 ngày** trên mọi log (06/10–30/11); với Retention dùng **W1 Retention (quay lại trong Ngày 7–13)** theo nhịp tuần học. | **67,9%** hoạt động ≥2 ngày khác nhau (400/589) · **W1 Retention = 33,5%** (179/534) | Đếm **số phiên `session_started` ≥ 2** trong `02_app_sessions.csv`. | **55,5%** có ≥2 phiên (327/589) | Đếm `session_started` bỏ sót tới **95 người** học nhiều ngày khác nhau nhưng giữ nguyên tab (chỉ phát sinh 1 `session_started`), đồng thời tính nhầm **22 người** mở-đóng app 2 lần trong cùng 1 ngày duy nhất là "quay lại". |

## Kiểm tay 10 cặp người × video (Bước 4)
Chọn ngẫu nhiên 10 cặp `người × video` từ tập học viên sạch (`random_state=42`), đọc từng dòng sự kiện trong `04_video_events.csv` để tự kết luận độc lập rồi so với luật `đoạn duy nhất ≥ 80%`:

| # | Cặp `ma_hv × video` | Độ dài | Tóm tắt dấu vết đọc tay trong `04_video_events.csv` | Đoạn duy nhất (Đoạn thô) | `video_ended` | Kết luận tay | Luật `≥80%` | Khớp? |
|---|---|---:|---|---:|:---:|:---:|:---:|:---:|
| 1 | `HVEFB0C8 × d04-v01-four-part-prompt` | 462,4s | Chỉ 1 dòng `video_opened` (`mo_tu=0.0`), không có flush nào. | 0,0% (0,0%) | Không | Chưa xem hết | Không | Khớp |
| 2 | `HV17810A × d01-r1-v01` | 343,8s | Chỉ 1 dòng `video_opened` (`mo_tu=0.0`), thoát ngay. | 0,0% (0,0%) | Không | Chưa xem hết | Không | Khớp |
| 3 | `HV365409 × d09-r2-v01` | 262,2s | Mở `0.0`, xem liền mạch `0-211.8` (pause) rồi `211.8-262.2` (ended). | 100,0% (100,0%) | Có | Xem hết | Có | Khớp |
| 4 | `HVD7AC99 × d08-r1-v03` | 220,3s | Xem `0-154.4`, tua lùi `154.4→143.3`, xem `154.4-178.4`, mở lại tua tới `154.4` xem hết `154.4-220.3`. | **100,0%** (**110,9%**) | Có | Xem hết | Có | Khớp |
| 5 | `HV292CB1 × d03-r2-v05` | 197,9s | Mở ở `mo_tu=145.5`, 3 lần flush rỗng (`pause`/`hidden`), 2 giờ sau mở lại `0.0` không flush. | 0,0% (0,0%) | Không | Chưa xem hết *(ghi chú)* | Không | Khớp |
| 6 | `HV91EA4D × d08-r1-v01` | 279,9s | Xem đủ 6 đoạn nối nhau `0→279.9` trong 18 phút, có 3 lần `hidden` (chuyển tab). | 100,0% (100,0%) | Có | Xem hết *(ghi chú)* | Có | Khớp |
| 7 | `HV9334A1 × d01-r1-v02` | 369,8s | Mở `0.0`, xem đúng `0-34s` rồi chuyển tab (`hidden`) và rời đi. | 9,2% (9,2%) | Không | Chưa xem hết | Không | Khớp |
| 8 | `HV365409 × d06-r1-v04` | 212,9s | Mở `0.0`, xem `0-160.4` (pause) rồi `160.4-212.9` (ended). | 100,0% (100,0%) | Có | Xem hết | Có | Khớp |
| 9 | `HV07B86D × d01-r1-v05` | 276,8s | Chỉ 1 dòng `video_opened` (`mo_tu=0.0`), không phát. | 0,0% (0,0%) | Không | Chưa xem hết | Không | Khớp |
| 10 | `HV197BB0 × d13-r1-v01` | 292,0s | Chỉ 1 dòng `video_opened` (`mo_tu=0.0`), không phát. | 0,0% (0,0%) | Không | Chưa xem hết | Không | Khớp |

**Khớp 10 / 10.** Ba trường hợp đặc biệt rút ra khi đọc tay từng dòng:
- **Cặp #4 (`HVD7AC99`):** Minh chứng trực tiếp vì sao phải khử trùng lặp — nếu cộng thô ra **110,9%** vì đoạn `154.4–178.4` bị phát 2 lần sau khi đóng mở lại video; luật gộp đoạn của nhóm chuẩn hoá đúng về **100,0%**.
- **Cặp #5 (`HV292CB1`):** Mở video ở `mo_tu=145.5` (tức trình phát nhớ vị trí cũ ở phút 2:25) nhưng không có dòng flush nào trước đó trong log → phát hiện khả năng sót log ở phiên cũ hoặc người học mở lại từ bookmark rồi bỏ đi mà không bấm phát.
- **Cặp #6 (`HV91EA4D`):** Luật đánh là xem hết (100% đoạn duy nhất), nhưng đọc tay thấy người học chuyển tab (`hidden`) 3 lần và mất 18 phút cho video 4,6 phút — nhắc ta rằng ngay cả luật chuẩn cũng chỉ đo "đã phát đủ", chưa loại được hoàn toàn trường hợp xem phân tán/chạy nền.

## Đối chiếu với AI (Bước 4)

*(Thử nghiệm đối chiếu độc lập: đưa nguyên 2 câu hỏi kèm thư mục `data/` cho một phiên AI tách biệt không biết 5 ngã rẽ của nhóm.)*

### **Câu hỏi 1:** "Bao nhiêu % người học xem hết video?"
- **Câu trả lời của AI (dán nguyên):**
  > Dưới đây là kết quả tính trực tiếp từ thư mục `data/` (lưu ý `01_learners.csv` có 2.115 tài khoản tạo hàng loạt, nhưng chỉ **686** tài khoản từng phát sinh log hoạt động và **594** tài khoản có log xem video từ 06/10/2026):
  >
  > ### 1. Bao nhiêu % người học xem hết video?
  > - **Theo tỷ lệ người học xem hết ít nhất 1 video (tính trên 594 người có mở video):**
  >   - Có sự kiện `video_ended`: **36,03%** (214 / 594; tính trên 686 người có log là **31,20%**, trên 2.115 tài khoản là **10,12%**).
  >   - Xem thực tế ≥ 90% thời lượng (cộng gộp các đoạn không trùng trong `cac_doan_da_xem` chia cho `do_dai_giay`): **33,50%** (199 / 594; tính trên 686 người có log là **29,01%**, trên 2.115 tài khoản là **9,41%**). *(Có 20 người chỉ kích hoạt `video_ended` nhờ tua mà chưa xem đủ 80% thời lượng; 194 người vừa có `video_ended` vừa xem ≥ 90% = **32,66%**).*
  > - **Nếu tính theo lượt mở video (`(ma_hv, video)`):**
  >   - **39,52%** lượt mở video chạy tới `video_ended` (2.001 / 5.063 cặp); **40,56%** lượt có độ dài hợp lệ đạt ≥ 90% thời lượng (2.040 / 5.030 cặp).
  > - **Xem hết toàn bộ video đã mở:** chỉ **0,84%** (5 / 594) theo `video_ended` và **0,51%** (3 / 594) theo ngưỡng ≥ 90%.

- **Số của chúng tôi:** **42,5%** cặp `người × video` (2.095 / 4.931 cặp có độ dài) và **35,6%** người học xem video (208 / 584 người hoàn thành ≥1 video thực chất theo ngưỡng ≥80% đoạn duy nhất trên tập sạch).
- **Khác ở đâu, vì sao, bên nào đúng hơn theo tiêu chí nào:**
  1. **AI quên lọc tài khoản `dev`, `labcoach-k3`, `(không ghi)`:** AI giữ nguyên 594 người / 5.030 cặp có độ dài (lẫn 10 tài khoản dev & `(không ghi)` với gần 100 cặp video test), trong khi tập sạch là **584 người / 4.931 cặp**.
  2. **Khác ngưỡng hoàn thành (90% vs 80%):** AI chọn ngưỡng 90% (ra 33,50% người / 40,56% cặp) mà không nêu lý do sản phẩm. Trên thực tế dùng thử Preclass ở Chặng 1, phần cuối slide/video thường là đoạn tổng kết ngắn hoặc chuyển phần nên nhiều người học xong ý chính ở mốc 80–89% đã bấm *Chuyển phần tiếp theo*. Ngưỡng **80%** sát hành vi học thật hơn.
  3. **AI liệt kê dàn trải 10 con số nhưng không chốt quyết định:** Điểm cộng của AI là biết gộp đoạn trùng và phát hiện bẫy tua tới `video_ended`, nhưng **số của nhóm đúng và hữu dụng hơn cho ra quyết định** vì đã làm sạch tài khoản nội bộ, thống nhất 1 mẫu số cùng khung thời gian và bảo vệ được lý do chọn ngưỡng 80%.

### **Câu hỏi 2:** "Bao nhiêu % người học dùng trợ giảng AI?"
- **Câu trả lời của AI (dán nguyên):**
  > ### 2. Bao nhiêu % người học dùng trợ giảng AI?
  > - **Chủ động nhắn/hỏi trợ giảng AI (`05_tutor_chat.csv`, ghi từ 16/09):**
  >   - **43,59%** người học có hoạt động (299 / 686; trên 2.115 tài khoản là **14,14%**). *(Trong đó 269 người tự gõ ít nhất 1 câu, 30 người chỉ bấm nút gợi ý sẵn).*
  >   - Nếu tính cả nhờ Snoop nhận xét trong Sổ hiểu bài (`07_notebook_entries.csv` / `08_notebook_events.csv`, từ 17/11): **44,02%** người hoạt động (302 / 686; trên 2.115 tài khoản là **14,28%**).
  > - **So cùng giai đoạn có log video (từ 06/10/2026 trở đi):**
  >   - Trong 594 người xem video, có **37,04%** (220 / 594) nhắn trong `05_tutor_chat.csv` (toàn giai đoạn sau 06/10 là 210 / 599 người hoạt động = **35,06%**, hoặc **35,56%** nếu gộp thêm Snoop Sổ hiểu bài).
  > - **Nếu tính cả hiển thị thụ động của bạn học AI khi xem video (`06_ai_classmate_messages.csv`):**
  >   - **58,45%** người hoạt động (401 / 686) từng thấy tin bạn học AI; tổng số người có ít nhất 1 chạm AI (chat, nhận xét Sổ hiểu bài hoặc thấy tin bạn học AI) là **70,55%** (484 / 686; **22,88%** trên 2.115 tài khoản).

- **Số của chúng tôi:** **29,0%** người học hoạt động khung chung (171 / 589 người tự viết ≥1 tin trong `05_tutor_chat.csv`, khung 06/10–30/11); hoặc **34,8%** (205 / 589) nếu tính cả người chỉ bấm nút gợi ý tự điền.
- **Khác ở đâu, vì sao:**
  1. **AI rơi đúng bẫy lệch mốc thời gian ở con số tiêu đề (43,59%):** AI lấy 299 người trong `05_tutor_chat` (bắt đầu ghi từ **16/09**) chia cho 686 người có log — trong đó có tới 73 người của đợt tháng 9 chỉ xuất hiện ở file chat do file session/video chưa bắt đầu ghi! Điều này thổi phồng tỷ lệ dùng AI lên tới **43,59%** (cao hơn **+14,6 điểm %** so với **29,0%** người học sạch tự viết cùng khung 06/10–30/11).
  2. **AI vẫn dính lỗi giao tập sai thời điểm ở dòng 37,04% (220/594):** Trong 594 người xem video sau 06/10, AI giao với toàn bộ file `05_tutor_chat` (tính cả tin chat tháng 9 của họ) nên ra 220 người, dù thực tế số người nhắn tin sau 06/10 trên tập chưa lọc chỉ là 210 (và tập sạch là **205**).
  3. **Quên lọc tài khoản `dev`/`(không ghi)` và bỏ sót mẫu nút thứ 3:** AI không lọc 8 tài khoản dev/`(không ghi)` có chat, và chỉ biết 2 mẫu nút bấm trong tài liệu mà chưa phát hiện mẫu nút thứ 3 (`Mình chưa rõ ý...` từ Sổ hiểu bài — 6 tin). Do đó con số **29,0% (tự viết) / 34,8% (gồm nút bấm)** trên mẫu số **589** của nhóm chặt chẽ và trung thực hơn hẳn khi báo cáo sếp.

## Dashboard (Bước 5)

**Ảnh dashboard:** [`dashboard/dashboard.png`](dashboard/dashboard.png) · **Nguồn:** [`dashboard/index.html`](dashboard/index.html) *(chỉ chứa các bảng số liệu đã tổng hợp, không dán data gốc hay chữ của người học)*.

### A. Tổng quan (6 thẻ KPI)

| Thẻ | Con số | Định nghĩa | Mẫu số | Output hay outcome |
|---|---|---|---|---|
| **1. Học sâu kết hợp Video + AI/Sổ** *(North Star)* | **19,4%** (114 người) | Người học vừa hoàn thành thực chất ≥1 video (≥80% duy nhất) vừa tự hỏi AI hoặc viết ≥1 ý Sổ hiểu bài. | 589 người học sạch hoạt động (06/10–30/11) | **Outcome** |
| **2. Activation 7 ngày đầu** *(Chỉ báo sớm)* | **32,8%** (193 người) | Người học hoàn thành ≥1 video (≥80%) hoặc viết ≥1 ý Sổ trong 7 ngày từ ngày hoạt động đầu *(nhóm Activated có W1 Retention 56,1% vs 22,0%)*. | 589 người học sạch hoạt động (06/10–30/11) | **Outcome** |
| **3. Retention Tuần 1 (W1)** | **33,5%** (179 người) | Người học quay lại ít nhất 1 ngày khác trong Ngày 7–13 kể từ ngày đầu *(W2 giữ ổn định ở 32,0% = 165/515)*. | 534 người học sạch có ngày đầu ≤ 23/11 | **Outcome** |
| **4. Hoàn thành Video thực chất** | **42,5%** cặp · **35,6%** người | Cặp `người × video` đạt ≥80% độ dài duy nhất (2.095/4.931); tỷ lệ người xem xong ≥1 bài (208/584). | 4.931 cặp có độ dài (584 người xem, 06/10–30/11) | **Outcome** |
| **5. Dùng Trợ giảng AI tự viết** | **29,0%** (171 người) | Người học tự gõ ≥1 câu hỏi/trả lời trong chat AI *(34,8% = 205 người nếu tính cả tin bấm nút tự điền)*. | 589 người học sạch hoạt động (06/10–30/11) | **Output** |
| **6. Tỷ lệ tin AI tự điền (nút bấm)** *(Guardrail)* | **32,5%** (532 tin) | Tỷ lệ tin chat sinh từ bấm nút slide/câu sai/Sổ hiểu bài *(kèm 4,4% `video_ended` tua cuối <80%, độ trễ AI trung vị 2,44s)*. | 1.636 tin chat sạch (06/10–30/11) | **Output (Guardrail)** |

### B. Theo tính năng
- **Video (Biểu đồ đường tụt 0–100% độ dài, N = 4.931 cặp):** Điểm rơi chí tử nằm ngay **10% đầu tiên** — tụt thẳng từ **100% xuống 53,2%** (mất 2.309 cặp, phần lớn chỉ có `video_opened` với 0 giây đã xem). Nhưng một khi đã vượt qua 10%, đường tụt gần như phẳng: **79,9%** số cặp qua mốc 10% (2.095/2.622) tiếp tục xem trọn tới **≥ 80%**.
- **Trợ giảng AI & Bạn học AI (Biểu đồ bong bóng Ngày học × Phút video, 1.321 tin có vị trí):** Câu hỏi dồn mạnh vào **Ngày 1–4** và **phút 0–3** — riêng **Ngày 1 chiếm 30,3% tổng chat (496/1.636)**, với hai đỉnh nóng ở **Ngày 1 phút 3** (103 tin, trong đó 58 tin bấm nút slide) và **Ngày 1 phút 0** (97 tin, 94 tin tự viết — gồm nhiều tin chào thử `hi`/`hello`). Ở mảng Bạn học AI, 16.343 lời hiện ra nhưng chỉ thu về **167 lượt trả lời (1,02%)** từ 40 người (chủ yếu đáp Ducky 90 lượt & Naveen 67 lượt).
- **Sổ hiểu bài (Biểu đồ phễu theo ngày 17/11–30/11, N = 314 người hoạt động):** Từ ngày ra mắt có **113 người mở sổ (36,0%)**, nhưng chỉ **25 người viết ≥1 ý (8,0%, chuyển đổi 22,1%)**. Tuy nhiên nhóm đã viết lại gắn bó rất sâu: **16/25 người (64,0%)** sửa lại và nhờ Snoop nhận xét ≥2 lần. Đột biến ngày **27/11** (45 người mở / 9 người viết / 7 người sửa lại) rồi tụt ngay về 0 người viết hôm sau 28/11.

### C. Phân nhóm người dùng *(điền ở Chặng 4)*

### Ba insight

| # | Điều thấy (có số) | Vì sao có thể như vậy | Nên làm gì hoặc kiểm gì tiếp |
|---|---|---|---|
| **1** | **Nút thắt lớn nhất của Video nằm ngay 10% đầu (rơi 46,8%, tức 2.309/4.931 cặp), không phải ở giữa video** — vì sau mốc 10%, có tới **79,9%** (2.095/2.622) cặp xem trọn ≥80%. | Phần lớn sự kiện `video_opened` phát sinh ngay khi người học mở trang bài giảng hoặc bấm chuyển lướt giữa các video mà chưa bấm Play (khớp 5/10 cặp kiểm tay chỉ có 1 dòng `video_opened` và 0s phát), hoặc người học bị ngợp khi mới vào lớp mà chưa thấy lý do phải xem ngay. | (1) Kiểm tra kỹ thuật xem `video_opened` có đang tự bắn khi load iframe thay vì khi người dùng bấm Play; (2) Tối ưu trải nghiệm 30 giây đầu và bổ sung sự kiện `video_play_clicked` để tách "ghé xem tiêu đề" khỏi "bắt đầu xem". |
| **2** | **Người học tự chat với Trợ giảng AI hoàn thành video và quay lại cao vượt trội (kiểm chứng H1: ĐÚNG ở tương quan, nhưng cần lọc chất lượng ở Chặng 3):** Nhóm tự viết chat AI (N = 171) có tỷ lệ hoàn thành ≥1 video đạt **64,7%** (TB 8,01 video/người) và W1 Retention **51,0%**, gấp **3,5×** tỷ lệ xem hết video (18,4%) và **2,15×** W1 Retention (23,7%) của nhóm không chat (N = 384). Tuy nhiên **32,5%** tổng tin chat là bấm nút tự điền, còn Bạn học AI tự lên tiếng có tỷ lệ được đáp lại chỉ **1,02%** (167/16.343 lời — **bác bỏ H3**). | Tương quan mạnh ở H1 có hai khả năng: (a) AI thực sự giúp gỡ vướng nên học tiếp được, **hoặc** (b) hiệu ứng tự chọn lọc — những người vốn chăm học mới vừa xem hết video vừa đặt câu hỏi. Với Bạn học AI, 16.343 tin tự hiện quá dày khiến người học xem như tiếng ồn nền (banner blindness) và bỏ qua. | Ở **Chặng 3**, gắn nhãn nội dung chat để tách câu hỏi hiểu bài thực sự khỏi câu chào thử (`hi`/`hello`) và tin bấm nút; ở sản phẩm, giảm tần suất lời bạn học AI thụ động và chỉ bật các câu hỏi ngược sắc bén kiểu Ducky/Naveen ở đúng mốc khó (phút 2–3). |
| **3** | **Sổ hiểu bài có "hố sâu chuyển đổi" Mở → Viết (113 mở → chỉ 25 viết = 22,1%; 8,0% người hoạt động ≥17/11), nhưng ai đã vượt qua rào cản viết thì tương tác rất sâu (64% = 16/25 viết lại ≥2 lần) và hoàn thành video cao hơn (64,0% vs 45,8% nhóm không dùng sổ — ủng hộ H2).** Ngoài ra ngày 27/11 tăng vọt 45 người mở / 9 người viết rồi hôm sau tụt về 0 người viết. | Rào cản tâm lý "trang giấy trắng" (ngại tự viết đoạn tóm tắt từ đầu, lại không tính điểm nên dễ đóng tab sau khi xem qua); chỉ khi có nhắc trực tiếp trên lớp/buổi học (như ngày 27/11) người học mới thử mở và viết. | Chèn lời nhắc viết 1 ý ngắn ngay tại thời điểm kết thúc phần video (thay vì ẩn ở tab phụ bên cạnh), thêm khung gợi ý câu mở đầu để hạ ma sát trang giấy trắng, và theo dõi tỷ lệ chuyển đổi Mở → Viết sau thay đổi. |

**Tổng kết kiểm chứng 3 giả thuyết ở Bước 1:**
- **H1 (Dùng AI ↔ Hoàn thành video & W1 Retention cao hơn):** **Khớp mạnh theo tương quan** (64,7% vs 18,4% xem xong ≥1 video; 51,0% vs 23,7% W1 Retention), nhưng chưa chứng minh được quan hệ nhân quả và cần Chặng 3–4 đọc nội dung chat để xác nhận họ thật sự hỏi sâu hay chỉ tự chọn lọc.
- **H2 (Viết Sổ hiểu bài ↔ Học sâu hơn):** **Có tín hiệu ủng hộ** (64,0% hoàn thành ≥1 video so với 53,4% chỉ mở sổ và 45,8% không dùng sổ; 64% người viết chịu sửa lại ≥2 lần), nhưng cỡ mẫu còn nhỏ (**N = 25**, mới ra mắt 2 tuần) nên cần tiếp tục theo dõi.
- **H3 (Phần lớn người thấy Bạn học AI sẽ trả lời ít nhất 1 lần):** **SAI** — chỉ **10,1% người thấy** (40/396) từng bấm trả lời và tỷ lệ phản hồi trên tổng lời hiện ra chỉ là **1,02%** (167/16.343).
