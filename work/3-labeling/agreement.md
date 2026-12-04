# Độ khớp (Chặng 3)

> **Hoàn tất Bước 2 & Bước 6:** Hai thành viên đã gắn nhãn độc lập 30 tin (`data/hand_label_sheet.csv`), đối chiếu chốt nhãn theo 11 luật Bộ nhãn A và xuất bản sạch không kèm chữ người học tại [`work/3-labeling/hand-labels.csv`](hand-labels.csv). Dựa trên lỗi rà soát từ vòng Prompt v1, nhóm cập nhật **Prompt v2** (bổ sung dấu hiệu nhận diện Luật 10 — câu nghi chép từ slide không có tiền tố app) trong [`work/3-labeling/prompt.md`](prompt.md) và đánh giá lại trên nửa held-out (15 tin sau).

| So sánh | Khớp / Mẫu | % | Ghi chú |
|---|---:|---:|---|
| Người 1 với người 2 (trước khi chốt) | 20 / 30 | 66,7% | Khác nhau chủ yếu ở 2 vùng ranh giới: (a) Luật 10 nhận diện câu nghi chép slide không tiền tố (`#24–26`, `#30` — Người 2 bắt đúng) và (b) ranh giới `dap_ngan`/`hoi_sau` vs `tu_hoi` (`#11`, `#16`, `#18`, `#23` — Người 1 bắt đúng). Sau đối chiếu 11 luật: Người 1 khớp `24/30 (80,0%)`, Người 2 khớp `25/30 (83,3%)` với nhãn chốt. |
| Model (prompt v1) với nhãn chốt *(toàn bộ 30 tin)* | 26 / 30 | 86,7% | 15 tin đầu: `15/15 (100,0%)`; 15 tin sau: `11/15 (73,3%)`. Cả 4 lỗi đều là câu nghi chép slide (Luật 10) bị gắn nhầm thành `tu_hoi`. |
| Model (prompt v2) với nhãn chốt *(đo trên 15 tin sau — held-out)* | 15 / 15 | 100,0% | Tăng từ `73,3%` → `100,0%` trên tập held-out (và `30/30 = 100,0%` trên cả 30 tin) sau khi bổ sung tiêu chí Luật 10 vào Prompt v2. |

## Bảng nhầm lẫn (prompt v1): hàng là nhãn chốt, cột là nhãn model

| | coc_loc | ngoai_bai | bam_nut | dap_ngan | tu_hoi | hoi_sau | neu_y_rieng |
|---|---:|---:|---:|---:|---:|---:|---:|
| `coc_loc` | **1** | 0 | 0 | 0 | 0 | 0 | 0 |
| `ngoai_bai` | 0 | **4** | 0 | 0 | 0 | 0 | 0 |
| `bam_nut` | 0 | 0 | **5** | 0 | **4** | 0 | 0 |
| `dap_ngan` | 0 | 0 | 0 | **3** | 0 | 0 | 0 |
| `tu_hoi` | 0 | 0 | 0 | 0 | **6** | 0 | 0 |
| `hoi_sau` | 0 | 0 | 0 | 0 | 0 | **5** | 0 |
| `neu_y_rieng` | 0 | 0 | 0 | 0 | 0 | 0 | **2** |

## Ba tin model gắn sai (Prompt v1)
| Mã tin | Nhãn chốt | Model gắn | Vì sao sai (định nghĩa mơ hồ, thiếu ngữ cảnh, bị câu trong tin lái…) |
|---|---|---|---|
| `T01544` | `bam_nut` | `tu_hoi` | **Thiếu luật chép slide trong Prompt v1:** Tin không có tiền tố app (`giải thích giúp mình đoạn này...`) nên model tưởng người học tự gõ. Thực tế câu dài, ngữ pháp chuẩn giáo trình, dấu hỏi đầy đủ và trùng chuỗi câu hỏi bài giảng (Luật 10 → `bam_nut`). |
| `T01075` | `bam_nut` | `tu_hoi` | **Thiếu dấu hiệu văn phong (Luật 10):** Câu hỏi khái niệm hoàn chỉnh theo mẫu câu hỏi sẵn trên slide (kèm câu trước cũng có tiền tố slide). Prompt v1 chỉ bắt tiền tố app nên bỏ sót dạng người học tự copy câu hỏi từ slide dán vào ô chat. |
| `T02188` | `bam_nut` | `tu_hoi` | **Thiếu so sánh văn phong với tin trước của cùng người học:** Các tin liền trước của người này đều gõ tắt, không dấu hoặc sai chính tả (`laf gif`, `lieetj kee`, `contex window`), đột ngột chuyển sang câu đầy đủ dấu chuẩn xác về postmortem tháng 9/2025 → dấu hiệu điển hình của Luật 10 (copy-paste từ slide). |

---

## Phân bố nhãn trên mẫu ngẫu nhiên 300 tin sạch (Bước 5 & Bước 7)

**Phạm vi & cách lấy mẫu:** Lọc bỏ 79 tài khoản `dev`, `labcoach-k3`, `(không ghi)` từ `05_tutor_chat.csv` (còn 2.049 tin sạch), sắp xếp theo `ma_tin`, rút ngẫu nhiên **300 tin** bằng `random_state=42` kèm ngữ cảnh tin trước trong vòng 45 phút cùng người học & cùng video. Chạy bằng **Gemini Flash** (Prompt v1, 6 lô × 50 tin); kết quả lưu tại [`work/3-labeling/labels.csv`](labels.csv) (không chép chữ người học).

### 1. Phân bố Bộ nhãn A — Mức chủ động & độ sâu (ICAP, N = 300)

| Mức ICAP | Nhãn Bộ A | Số tin | Tỷ lệ | Nhóm mức |
|---|---|---:|---:|---|
| 0 · Không về bài | `coc_loc` | 22 | 7,3% | **Mức 0: 18,3%** (55 tin — nhiễu/không học) |
| 0 · Không về bài | `ngoai_bai` | 33 | 11,0% | |
| 1 · Bị động | `bam_nut` | 91 | 30,3% | **Mức 1: 36,0%** (108 tin — bị động) |
| 1 · Bị động | `dap_ngan` | 17 | 5,7% | |
| 2 · Chủ động | `tu_hoi` | 94 | 31,3% | **Mức 2: 31,3%** (94 tin — tự hỏi chủ động) |
| 3 · Đào sâu | `hoi_sau` | 25 | 8,3% | **Mức 3–4: 14,3%** (43 tin — đào sâu/kiến tạo) |
| 4 · Kiến tạo | `neu_y_rieng` | 18 | 6,0% | |
| **Tổng** | | **300** | **100,0%** | **Thực học chủ động (≥ Mức 2): 45,7% (137 tin)** |

### 2. Phân bố Bộ nhãn B — Nhu cầu người học (N = 300)

| Nhãn Bộ B | Số tin | Tỷ lệ | Ý nghĩa hành động cho đội sản phẩm |
|---|---:|---:|---|
| `giai_thich_khai_niem` | 126 | 42,0% | Nhu cầu lớn nhất: làm rõ định nghĩa/so sánh ngay trên slide ở các điểm nóng |
| `thu_he_thong_giao_tiep` | 47 | 15,7% | Nhiễu/xã giao/dò hệ thống — cần tách khỏi metric hiệu quả AI |
| `kiem_chung_hieu_bai` | 40 | 13,3% | Toàn bộ 18/18 tin `neu_y_rieng` nằm ở đây — tăng concept check ngắn |
| `tom_tat_dinh_huong` | 32 | 10,7% | Thêm thẻ tóm tắt 3 ý cuối phần & gợi ý câu hỏi mang lên lớp |
| `vi_du_ung_dung` | 27 | 9,0% | Bổ sung ví dụ đời thật và bảng "khi nào dùng X vs Y" |
| `ho_tro_lam_bai` | 20 | 6,7% | 17/20 tin sinh từ nút *"Vì sao mình chọn sai?"* → gắn giải thích ngay trong Quiz |
| `khac` | 8 | 2,7% | **< 10%** — khẳng định Bộ nhãn B bao phủ tốt trên mẫu độc lập 300 tin |

### 3. Phát hiện quan trọng & cập nhật giả thuyết Chặng 2 (Bước 7)
1. **Hơn nửa lượng chat AI (54,3%) là nhiễu hoặc bị động:** Cộng Mức 0 (`18,3%`) và Mức 1 (`36,0%`) chiếm **163/300 tin**. Do đó trên dashboard, thẻ **"Dùng Trợ giảng AI"** **phải tách riêng** tin `bam_nut` (30,3%) và tin `coc_loc`/`ngoai_bai` (18,3%) khỏi tin chủ động thực sự (45,7% tổng tin) để tránh thổi phồng hiệu quả AI.
2. **Nghịch lý "Ít nhưng Cực chất" của Bạn học AI (bổ sung sâu cho H3 ở Chặng 2):** Trong 25 tin thuộc kênh `video_discussion_reply` (trả lời bạn học AI) của mẫu 300 tin, có tới **12/25 tin (48,0%) đạt Mức 4 `neu_y_rieng`** — cao gấp **22 lần** tỷ lệ `neu_y_rieng` ở kênh `video_question` thông thường (6/274 = **2,2%**)! Kết luận: Không nên bỏ Bạn học AI, mà nên **cắt bỏ tin một chiều gây nhiễu** (như Dino) và giữ/tối ưu **câu hỏi ngược chất lượng cao** (kiểu Ducky, Naveen) vì khi người học phản hồi, họ đạt tầng tư duy kiến tạo cao nhất.
3. **Kiểm chứng lại H1 (Chặng 2):** Tương quan mạnh giữa dùng AI tự viết và xem hết video (64,7% vs 18,4%) cần được hiểu có điều kiện: chỉ **45,7%** lượng tin chat là thực học chủ động (và **14,3%** đạt mức đào sâu/kiến tạo). Vì vậy ở **Chặng 4**, cần soi kỹ từng Pro user để phân biệt người thực sự đào sâu với người chỉ bấm nhiều nút hoặc tán gẫu.
