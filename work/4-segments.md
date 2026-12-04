# Chặng 4 · Phân nhóm, pro user, trả lời sếp

## Định nghĩa nhóm

Phạm vi phân nhóm áp dụng trên **N = 589 học viên sạch có hoạt động** trong cửa sổ chung `06/10–30/11/2026` (sau khi loại 79 tài khoản `dev` / `labcoach-k3` / `(không ghi)` từ tổng 2.115 tài khoản; 1.447 học viên sạch còn lại chưa có phiên hoạt động trong cửa sổ này). Các nhóm loại trừ lẫn nhau hoàn toàn (MECE), khớp tuyệt đối với Bảng 5 trên [`work/dashboard/index.html`](dashboard/index.html):

| Nhóm | Định nghĩa (tính được) | Số người | % trên người hoạt động (N=589) |
|---|---|---:|---:|
| **1. Học chủ động (Pro)** | Xem hết ≥ 1 video (≥ 80% thời lượng) **VÀ** (có ≥ 1 tin chat tự viết **HOẶC** ≥ 1 mục Sổ hiểu bài) | **114** | **19,4%** |
| **2. Học Video thuần túy** | Xem hết ≥ 1 video (≥ 80% thời lượng), **KHÔNG** có tin tự viết và **KHÔNG** ghi Sổ hiểu bài (có thể bấm nút gợi ý sẵn) | **94** | **16,0%** |
| **3. Thăm dò AI / Sổ** | Chưa xem hết video nào (0 video ≥ 80%), **NHƯNG** có ≥ 1 tin chat AI (bất kỳ) hoặc ≥ 1 mục Sổ hiểu bài | **69** | **11,7%** |
| **4. Ghé qua / Rơi rụng sớm** | Có mở app/video trong cửa sổ nhưng 0 video ≥ 80%, 0 tin chat AI và 0 mục Sổ hiểu bài | **312** | **53,0%** |
| **Tổng cộng** | Toàn bộ học viên sạch hoạt động trong cửa sổ `06/10–30/11/2026` | **589** | **100,0%** |

**Đã kiểm nhóm pro user không lẫn tài khoản test, UAT, nội bộ:**
- **Cách kiểm:** Đối chiếu toàn bộ 114 `ma_hv` của nhóm 1 với cột `nhom_lop` và `khoa` trong `01_learners.csv`, đồng thời kiểm tra nội dung hội thoại thực tế của 4 Pro user được chọn (`HVFE6ABE`, `HV2CCF09`, `HV4BC9CA`, `HV4EDC94`) để chắc chắn không có câu test hệ thống, không mang nhãn `dev`, `labcoach-k3`, hoặc `(không ghi)`.
- **Kết quả:** **0/114** tài khoản nội bộ/test lọt vào nhóm Pro. 100% nhóm Pro đều thuộc các lớp học viên thật (`AI20K`, `K4`, `L2-L3`, `1A–3B`); cả 4 Pro user đọc sâu đều thuộc lớp `AI20K Level 3-4` (tạo tài khoản ngày `05/11/2026`).

---

## So sánh ba tính năng giữa các nhóm

| Nhóm | Video (số video xem hết…) | Trợ giảng AI (tin tự viết, trả lời bạn học AI…) | Sổ hiểu bài (cửa sổ `17/11–30/11`) | Duy trì W1 & Tần suất |
|---|---|---|---|---|
| **1. Học chủ động (Pro)** (114) | TB **12,04** video ≥ 80% (trung vị **6,5**); mở rộng nhiều ngày học liên tiếp | TB **7,45** tin tự viết/người, **3,01** tin bấm nút, **1,40** lượt trả lời bạn học AI | **16** người viết (**85** mục ghi chép — chiếm **84,2%** tổng số mục của toàn tập sạch) | TB **6,49** ngày hoạt động; W1 Retention **64,2%** |
| **2. Học Video thuần túy** (94) | TB **7,68** video ≥ 80% (trung vị **3,0**) — vẫn học thật nhưng ít hơn nhóm Pro **36%** | **0** tin tự viết, **0** trả lời bạn học AI; chỉ có TB **1,79** tin bấm nút gợi ý | **0** người viết (0 mục) | TB **4,88** ngày hoạt động; W1 Retention **51,6%** |
| **3. Thăm dò AI / Sổ** (69) | **0** video ≥ 80% (thường mở video lướt hoặc vào thẳng ô chat/sổ) | TB **3,70** tin tự viết, **0,30** tin bấm nút, **0,10** trả lời bạn học AI | **9** người viết (**16** mục) — mở thử nhưng không giữ nhịp xem bài | TB **2,43** ngày hoạt động; W1 Retention **19,6%** |
| **4. Ghé qua / Rơi rụng sớm** (312) | **0** video ≥ 80% (rời đi trước khi chạm ngưỡng xem hết video đầu tiên) | **0** tin chat AI | **0** mục Sổ hiểu bài | TB **2,18** ngày hoạt động; W1 Retention **18,4%** |

---

## Chân dung 4 pro user (mỗi người đọc 2)

| Mã | Học lúc nào, bao lâu một lần | Hỏi gì, ở đâu | Nhãn A của các tin (bao nhiêu tin mỗi mức) | Sâu thật hay chỉ nhắn nhiều | Dùng AI để hiểu hay để lấy đáp án | Chấm 5 câu trả lời của AI | Người đọc |
|---|---|---|---|---|---|---|---|
| **`HVFE6ABE`** | **15 ngày** (`05/11–29/11`), rải đều sáng–trưa–tối (`7h–22h`); **53/57** video ≥ 80%; viết **19 mục Sổ hiểu bài** (29 lượt Snoop chấm, 9 mục sửa ≥ 2 lần, 2 mục ôn tập) | Học đều từ Ngày 1→11 (LLM, Agent, RAG, Eval, Guardrails). Vừa bấm nút slide/quiz sai, vừa tự hỏi gốc rễ khái niệm & tranh luận với bạn học AI | Tổng **51 tin**: `coc_loc` 0 · `ngoai_bai` 0 · `bam_nut` 32 · `dap_ngan` 1 · `tu_hoi` 8 · `hoi_sau` 4 · `neu_y_rieng` 6 *(≥ Mức 2: 18/51 = 35,3%)* | **Sâu thật.** Dù dùng nhiều nút slide (32 tin), luôn tự liên hệ ví dụ thật (`T00972`, `T01491`, `T01681`) và viết/sửa 19 mục Sổ hiểu bài | **Để hiểu.** Hỏi truy nguyên (*"tại sao tính tiền cả đầu vào và ra?"* `T01490`), tự đối chiếu mô hình tinh thần | **2/5 Tốt, 3/5 Lỗi nặng:** `T00904` (Tốt), `T01491` (Tốt, ví dụ rõ); **`T00833`** (Từ chối sai: báo bài chỉ giới thiệu lớp dù đang ở Ngày 2); **`T01707`** (Lạc ngữ cảnh: hỏi confusion matrix nhưng AI giải đáp án Quiz A/B); **`T01877`** (Lạc sang câu Sampling) | Mai Lâm Tấn Đạt |
| **`HV2CCF09`** | **5 ngày** (`07/11–18/11`), học tập trung chiều–đêm (`13h–23h`); **21/24** video ≥ 80%; **0** mục Sổ hiểu bài | Tập trung Ngày 3, 5, 8 (Agent, Eval/Production, Multi-agent). **30/38 tin (78,9%)** là trả lời bạn học AI (`video_discussion_reply`) | Tổng **38 tin**: `coc_loc` 0 · `ngoai_bai` 0 · `bam_nut` 0 · `dap_ngan` 13 · `tu_hoi` 2 · `hoi_sau` 2 · `neu_y_rieng` 21 *(≥ Mức 2: 25/38 = 65,8%; Mức 4: 55,3%!)* | **Rất sâu.** 0 lần bấm nút tự điền; lập luận có điều kiện rõ ràng (idempotency key `T01422`, rủi ro gửi email `T01441`, ngưỡng hoàn phí `T01004`) | **Để hiểu.** Dùng bạn học AI như đối tác phản biện Socratic để tự kiểm chứng kiến thức | **5/5 Tốt:** `T00981`, `T00994`, `T01004`, `T01422`, `T01441` — Snoop/bạn học AI đều ghi nhận đúng ý học viên, bổ sung chính xác khía cạnh thiếu và nối tiếp bằng câu hỏi đào sâu tự nhiên | Mai Lâm Tấn Đạt |
| **`HV4BC9CA`** | **4 ngày** (`12/11–30/11`), học sáng & tối (`8h–9h`, `18h`, `23h`); **4/6** video ≥ 80%; viết **5 mục Sổ hiểu bài** (10 lượt Snoop chấm, 4/5 mục sửa ≥ 2 lần) | Toàn bộ 26 tin & 5 mục Sổ dồn ở **Ngày 14** (Production Ops: 12-factor, p99, retry, canary, `pass^k`, traceparent), gồm 4 lượt làm Mini lab | Tổng **26 tin**: `coc_loc` 0 · `ngoai_bai` 0 · `bam_nut` 13 *(12 tin chép slide Luật 10)* · `dap_ngan` 1 · `tu_hoi` 6 · `hoi_sau` 5 · `neu_y_rieng` 1 *(≥ Mức 2: 12/26 = 46,2%)* | **Sâu có chọn lọc.** Copy câu slide để tra nhanh thuật ngữ lạ, sau đó tự hỏi đào sâu công thức `pass^k` (`T02204–05`) và tự tính toán trong Mini lab (`T02196–97`) | **Để hiểu, xen chút xin gợi ý lab.** Tự tính `(1+2)*10=30` (`T02196`), nhưng có dán lại đề lab ra ngoài (`T02202`) để xem đáp án trực tiếp | **4/5 Tốt, 1/5 Lộ đáp án:** `T02194` (Tốt), `T02196` (Rất tốt — gợi mở Socratic không lộ đáp án), `T02204` (Tốt), `T02206` (Tốt); **`T02202`** (Bị lách: dán lại đề lab ở ngoài chế độ `lab_chua_nop` thì Snoop trả thẳng đáp án) | Nguyễn Trần Tú Trân |
| **`HV4EDC94`** | **6 ngày** (`10/11–20/11`), học trưa & khuya (`13h–14h`, `21h–23h`); **18/24** video ≥ 80%; **0** mục Sổ hiểu bài | Học Ngày 3, 5, 8. Khởi đầu Ngày 3 bằng đối thoại sâu (8 tin đầu), nhưng từ nửa sau Ngày 3 → Ngày 5 → Ngày 8 chuyển sang bấm nút giải thích slide hàng loạt | Tổng **57 tin**: `coc_loc` 0 · `ngoai_bai` 0 · `bam_nut` 44 *(36 nút + 8 chép slide)* · `dap_ngan` 1 · `tu_hoi` 2 · `hoi_sau` 8 · `neu_y_rieng` 2 *(≥ Mức 2: 12/57 = 21,1%)* | **Nhắn nhiều hơn là sâu.** Tổng tin cao nhất (57 tin) nhưng **77,2%** là bấm nút/chép slide (riêng Ngày 8 là **15/15 tin** bấm nút liên tiếp, không hỏi nối tiếp) | **Chủ yếu tra cứu nhanh slide.** Đầu khoá hỏi để hiểu (`T01093–T01104`), về sau dùng AI như "từ điển tóm tắt slide" thay vì tự diễn đạt | **3/5 Tốt, 2/5 Lỗi:** `T01094` (Tốt), `T01119` (Tốt), `T01241` (Tốt); **`T01251`** (Lạc ngữ cảnh: hỏi tiếp *"giải thích luôn cho tôi"* về 4 thành phần UI nhưng AI nhảy sang 3 đòn bẩy niềm tin); **`T01602–T01613`** (10/12 câu bấm ngay trên slide Ngày 8 bị AI gắn mác *"ngoài bài giảng"*) | Nguyễn Trần Tú Trân |

---

## So với số đông

1. **Khác biệt lớn nhất không nằm ở "học nhiều giờ", mà ở việc biến xem video thụ động thành đối thoại kiểm chứng:** Nhóm số đông (53,0% Ghé qua + 16,0% Video thuần túy) xem video một chiều hoặc rời đi ngay trước khi hết video đầu tiên. Ngược lại, các Pro user thực sự sâu (`HVFE6ABE`, `HV2CCF09`, `HV4BC9CA`) đều tạo ra **vòng phản hồi**: họ tự diễn giải lại bằng ví dụ đời thật (`T00972`, `T01491`, `T01681`), tranh luận nhiều lượt với bạn học AI (`T01003–T01005`, `T01421–T01422`), hoặc viết rồi sửa Sổ hiểu bài ≥ 2 lần sau khi Snoop chấm (4/5 mục ở `HV4BC9CA`, 9/19 mục ở `HVFE6ABE`).
2. **Cách học sản phẩm có thể "dạy" cho số đông:**
   - **Thay nút "Giải thích slide" một chiều bằng chuỗi 2 bước:** Như trường hợp `HV4EDC94` cho thấy, nút bấm tự điền quá tiện dễ kéo người học rơi vào vòng lặp bấm liên tiếp 15 lần mà không động não. Sau khi Snoop giải thích xong 1 câu bấm nút, nên kèm ngay 1 câu hỏi kiểm chứng 1 dòng (*"Bạn thử cho 1 ví dụ ngắn áp dụng ý này?"*) để nâng người học từ Mức 1 (`bam_nut`) lên Mức 3–4 (`hoi_sau` / `neu_y_rieng`).
   - **Đẩy câu hỏi ngược của Bạn học AI (kiểu Ducky/Naveen) làm điểm chạm mặc định cuối video:** `HV2CCF09` không viết Sổ hiểu bài nhưng đạt tới **55,3% tin ở Mức 4 `neu_y_rieng`** chỉ nhờ trả lời bạn học AI — khớp với phát hiện mẫu 300 tin ở Chặng 3 (48,0% `video_discussion_reply` đạt Mức 4, gấp 22 lần chat thường).

---

## Insight (mỗi insight có ít nhất 2 mã tin từ 2 người khác nhau)

1. **Tổng số tin chat AI là chỉ số dễ gây ảo giác — cùng thuộc nhóm Pro, hành vi chênh lệch rất mạnh giữa "đối thoại kiến tạo" và "bấm nút hàng loạt":**
   - `HV2CCF09` chỉ nhắn 38 tin nhưng có **21 tin Mức 4 (`neu_y_rieng` = 55,3%)** và 0 tin bấm nút — tiêu biểu khi tự lập luận về khóa idempotency (*"dựa vào một key cho từng request"*, `T01422`) hay phân biệt rủi ro gửi email (*"gửi đi mà sai thì ko thể thu hồi"*, `T01441`). Tương tự, `HVFE6ABE` liên tục tự tạo phép ẩn dụ để kiểm chứng hiểu bài (*"ví agent card giống như thẻ sinh viên?"*, `T01681`; nhờ agent *"push file lên github"*, `T00972`).
   - Trái lại, `HV4EDC94` nhắn tới 57 tin (nhiều nhất trong 4 người) nhưng **44/57 tin (77,2%)** là bấm nút/chép slide (ví dụ chuỗi 15 tin bấm nút liên tiếp ở Ngày 8 từ `T01597` đến `T01613`). Tương tự, `HV4BC9CA` có 13/26 tin (50%) là bấm nút/chép câu hỏi từ slide (như `T02188`, `T02209`). Nếu chỉ tối ưu "số tin nhắn AI/người", sản phẩm sẽ vô tình thưởng cho hành vi bấm nút thụ động thay vì hiểu bài.

2. **Chất lượng RAG/ngữ cảnh của Trợ giảng Snoop đang có 2 lỗ hổng kỹ thuật ảnh hưởng trực tiếp tới chính nhóm Pro user trung thành nhất:**
   - **Lỗi lạc ngữ cảnh (Context drift) & từ chối sai:** Khi `HVFE6ABE` hỏi khái niệm thuần túy (*"confusion matrix được tính như thế nào?"*, `T01707`) hay hỏi về bài Ngày 1 (`T01877`), Snoop trả lời nhầm sang đáp án một câu Quiz khác; ở Ngày 2 (`T00833`), Snoop từ chối sai vì tưởng bài chỉ là giới thiệu lớp. Khi `HV4EDC94` hỏi nối tiếp (*"giải thích luôn cho tôi"*, `T01251`), Snoop cũng nhảy lạc sang chủ đề khác.
   - **Lỗi gắn nhãn "ngoài bài giảng" trên chính câu hỏi của slide:** Ở cả `HVFE6ABE` (`T01414`, `T01486`), `HV4EDC94` (`T01602`, `T01608`) và `HV4BC9CA` (`T02192`), học viên bấm hoặc chép đúng câu hỏi trên slide bài giảng nhưng Snoop vẫn báo *"Phần này ngoài bài giảng, mình bổ sung:"* do kho truy xuất (RAG) chưa lập chỉ mục đầy đủ nội dung câu hỏi trên slide.

**Đề xuất cho sản phẩm:**
1. **Sửa gấp pipeline RAG & bộ nhớ ngữ cảnh của Snoop (ưu tiên #1):** Lập chỉ mục đầy đủ slide + câu hỏi gợi ý vào kho tri thức để xóa lỗi báo *"ngoài bài giảng"* sai, đồng thời tách riêng ngữ cảnh Quiz khỏi câu hỏi tự do để chấm dứt lỗi trả lời nhầm sang đáp án Quiz (`T01707`, `T01877`).
2. **Thiết kế lại luồng Trợ giảng AI & Bạn học AI theo hướng chủ động:** Cắt giảm tin một chiều từ Dino (nhiễu), ưu tiên 1 câu hỏi phản biện ngắn cuối video kiểu Ducky/Naveen (tỷ lệ đạt Mức 4 cao gấp 22 lần), và sau mỗi câu bấm nút giải thích slide thì gợi mở 1 câu hỏi kiểm chứng ngắn thay vì để người học bấm nút liên hoàn.

**Sự kiện còn thiếu:**
1. **Bảng kết quả Quiz & Mini lab (`quiz_submitted` / `lab_submitted` có `is_correct`, `score`, `attempt_no`):** Hiện tại log chỉ ghi khi người học bấm nút hỏi *"Vì sao mình chọn sai câu này?"* (`05_tutor_chat.csv`), không có điểm số trước/sau để chứng minh trực tiếp việc dùng AI/Sổ giúp cải thiện kết quả làm bài.
2. **Đánh dấu nguồn tin tự điền ở tầng sự kiện (`is_autofilled`, `autofill_source`):** Hiện phải dùng heuristic so khớp chuỗi và Luật 10 để tách tin bấm nút/chép slide khỏi tin tự viết; chỉ cần 1 trường boolean khi gửi chat là loại bỏ hoàn toàn sai số đo lường.
3. **Sự kiện `video_play_clicked` & điểm kiểm tra đầu giờ trên lớp (`in_class_check`):** Giúp tách nhóm "mở trang nhưng không bấm phát video" (phần lớn trong 53% rơi rụng sớm) và nối trực tiếp kết quả tự học Preclass với hiệu quả thực tế tại buổi học chính.

---

## Trả lời sếp (Bước 3)

**Câu hỏi:** Sản phẩm có đang giúp người học hiểu bài trước buổi lớp không, và tính năng AI có đáng đầu tư tiếp không?

**Kết luận:** **Có — sản phẩm đang giúp nhóm học chủ động hiểu bài rất rõ trước buổi lớp và tính năng AI xứng đáng đầu tư tiếp, nhưng cần chuyển trọng tâm từ "tăng lượt bấm" sang "nâng độ sâu tư duy & sửa lỗi ngữ cảnh AI"** (hiện chưa có điểm kiểm tra trên lớp để đo tác động trực tiếp tới buổi học, nhưng tín hiệu hành vi chủ động và duy trì đã đủ rõ).

| Con số chứng minh | Định nghĩa | Mẫu số |
|---|---|---|
| **19,4%** học viên đạt chuẩn Học chủ động (North Star), với W1 Retention **64,2%** (gấp **3,5×** nhóm Ghé qua **18,4%**) | Số học viên sạch xem hết ≥ 1 video (≥ 80% thời lượng) **VÀ** có ≥ 1 tin chat tự viết hoặc ≥ 1 mục Sổ hiểu bài; W1 Retention đo tỷ lệ quay lại trong ngày `+7..+13` trên cohort đủ điều kiện | **N = 589** học viên sạch có hoạt động trong cửa sổ chung `06/10–30/11/2026` (cohort W1 của nhóm Pro: `n = 106`) |
| **45,7%** tin chat AI là thực học chủ động (≥ Mức 2 ICAP), còn **54,3%** là nhiễu hoặc bấm nút thụ động — nhưng riêng kênh trả lời Bạn học AI đạt **48,0%** Mức 4 `neu_y_rieng` (gấp **22×** chat thường **2,2%**) | Tỷ lệ tin nhắn đạt từng mức chủ động theo Bộ nhãn A (ICAP) được phân loại bằng model đã hiệu chuẩn (Prompt v2 đạt **15/15 = 100%** trên tập held-out so với nhãn chốt của người) | **N = 300** tin chat ngẫu nhiên sạch rút từ 2.049 tin trong `05_tutor_chat.csv` (`random_state=42`; riêng kênh `video_discussion_reply` có `n = 25`) |
| **64,0%** người đã viết Sổ hiểu bài quay lại sửa bài ≥ 2 lần sau nhận xét của Snoop (nhưng mới chỉ **8,0%** học viên viết Sổ dù **36,0%** đã mở) | Tỷ lệ người có `so_lan_nho_nhan_xet ≥ 2` trên tổng người viết Sổ (`16/25`), và tỷ lệ người viết/mở Sổ trên học viên hoạt động | **N = 314** học viên sạch có hoạt động trong cửa sổ Sổ hiểu bài `17/11–30/11/2026` (25 người viết, 113 người mở) |

**Một đề xuất cho đội sản phẩm:**
Ưu tiên ngay một bản cập nhật tập trung vào **chất lượng cốt lõi của AI** trước khi mở rộng thêm tính năng mới: (1) **vá lỗi RAG/ngữ cảnh của Snoop** (lập chỉ mục đầy đủ slide để xóa lỗi báo *"ngoài bài giảng"* sai và tách ngữ cảnh Quiz khỏi câu hỏi tự do), đồng thời (2) **cắt tin một chiều gây nhiễu của Dino**, giữ và đẩy **1 câu hỏi phản biện ngắn kiểu Ducky/Naveen** ở cuối video kèm nút dẫn thẳng sang Sổ hiểu bài để kéo tỷ lệ viết Sổ từ 8% lên cao hơn.

**Một điều tracking còn thiếu:**
Bổ sung **bảng sự kiện làm Quiz / Mini lab (`quiz_submitted` có đúng/sai, điểm số, số lần thử)** và **cờ `is_autofilled` ngay trên sự kiện gửi chat**, kết hợp đối chiếu với 1 chỉ số đánh giá đầu buổi học trên lớp — đây là mảnh ghép duy nhất còn thiếu để chứng minh nhân quả (chứ không chỉ tương quan) rằng Preclass giúp người học hiểu bài tốt hơn khi vào lớp.
