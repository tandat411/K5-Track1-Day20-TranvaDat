# Bộ nhãn B · Người học cần gì khi nhắn AI

**Cách lấy 50 tin:** Lọc bỏ 79 tài khoản test/nội bộ (`dev`, `labcoach-k3`, `(không ghi)`) và loại trừ 30 mã tin trong phiếu gắn tay (`hand_label_sheet.csv`), còn `2.019` tin sạch. Lấy ngẫu nhiên `50` tin với `random.seed(30)`.

| Nhãn | Định nghĩa (1 câu) | Ví dụ 1 (mã tin) | Ví dụ 2 (mã tin) | Dễ nhầm với nhãn nào, phân biệt thế nào |
|---|---|---|---|---|
| `hieu_khai_niem` | Hỏi giải thích một khái niệm, thuật ngữ, cơ chế kỹ thuật hoặc đoạn slide trong bài giảng. | `T00665` | `T01843` | Dễ nhầm với `ap_dung_tinh_huong`: hỏi "cái này là gì / khác nhau ở lý thuyết nào" là `hieu_khai_niem`; hỏi cách xử lý tình huống cụ thể là `ap_dung_tinh_huong`. |
| `giai_bai_tap` | Hỏi để giải quyết một câu quiz, bài tập hoặc mini lab (vì sao chọn sai, cách tính, gợi ý bước làm). | `T01457` | `T01997` | Dễ nhầm với `hieu_khai_niem`: nếu tin nhắc tới đáp án, điểm số, bước giải bài hoặc có ngữ cảnh đang làm bài (`dang_lam_bai`) thì xếp `giai_bai_tap`. |
| `tom_tat_on_bai` | Nhờ tóm tắt cả bài, liệt kê lại dàn ý chính hoặc hỏi hôm nay học nội dung gì để nắm khung bài. | `T00092` | `T01125` | Dễ nhầm với `hieu_khai_niem`: hỏi 1 ý/khái niệm lẻ là `hieu_khai_niem`; xin tóm tắt tổng thể bài hoặc các ý chính là `tom_tat_on_bai`. |
| `ap_dung_tinh_huong` | Hỏi cách áp dụng vào tình huống thực tế, đặt giả định "nếu… thì sao", hoặc tranh luận phương án giải quyết. | `T01277` | `T00143` | Dễ nhầm với `hieu_khai_niem`: `ap_dung_tinh_huong` luôn có bối cảnh áp dụng, so sánh lựa chọn hay ràng buộc thực tế chứ không chỉ hỏi định nghĩa. |
| `phan_hoi_lop_ao` | Đáp lời bạn học AI trong mạch thảo luận theo câu mở sẵn mà không tự đặt thêm câu hỏi kiến thức mới. | `T01410` | `T01893` | Dễ nhầm với `ap_dung_tinh_huong`: nếu trả lời có thêm lập luận/ví dụ giải quyết tình huống là `ap_dung_tinh_huong`; nếu chỉ đáp ngắn theo mạch hội thoại ("chưa", "có vẻ vậy") là `phan_hoi_lop_ao`. |
| `van_hanh_ho_tro` | Hỏi thông tin vận hành lớp học (link LMS, lịch học, điểm danh), tài khoản hoặc yêu cầu người hỗ trợ kỹ thuật. | `T01334` | `T00621` | Dễ nhầm với `khac`: tin có nhu cầu thực tế về lớp học/hệ thống là `van_hanh_ho_tro`; tin trêu đùa hoặc chào hỏi vô nghĩa mới vào `khac`. |
| `khac` | Chào hỏi xã giao, gõ chữ vu vơ, thử phản ứng của bot hoặc các nhu cầu không thuộc 6 nhóm trên. | `T00101` | `T00215` | Dễ nhầm với `phan_hoi_lop_ao`: `khac` không gắn với mạch bài giảng hay câu hỏi của bạn học AI nào. |

**Nhãn `khac` chiếm bao nhiêu % trong 50 tin:** `8,0%` (`4 / 50` tin: `T00101`, `T00215`, `T00324`, `T00379` — đạt chuẩn dưới `10%`).

**Ghi chú hành động sản phẩm từ bộ nhãn B:**
- Nhóm `hieu_khai_niem` chiếm tỷ trọng lớn nhất (`48%` trong mẫu 50 tin): có thể gắn thẻ giải thích nhanh hoặc tooltip ngay tại các thuật ngữ hay bị bôi đen/hỏi lại.
- Nhóm `tom_tat_on_bai` (`12%`) và `giai_bai_tap` (`12%`): bổ sung hộp tóm tắt 3 ý chính đầu mỗi video và giải thích chi tiết từng lựa chọn sai trong quiz/lab.
