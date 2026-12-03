# Độ khớp (Chặng 3)

*(Phần bảng độ khớp 30 tin sẽ chạy ngay sau khi hai thành viên tự gắn tay xong `data/hand_label_sheet.csv` mà không dùng AI.)*

| So sánh | Khớp / 30 | % |
|---|---|---|
| Người 1 với người 2 (trước khi chốt) | *(chờ gắn tay)* | |
| Model (prompt v1) với nhãn chốt | *(chờ gắn tay)* | |
| Model (prompt v2) với nhãn chốt | *(chờ gắn tay)* | |

## Bảng nhầm lẫn (prompt v1): hàng là nhãn chốt, cột là nhãn model

| | coc_loc | ngoai_bai | bam_nut | dap_ngan | tu_hoi | hoi_sau | neu_y_rieng |
|---|---|---|---|---|---|---|---|
| coc_loc | | | | | | | |
| ngoai_bai | | | | | | | |
| bam_nut | | | | | | | |
| dap_ngan | | | | | | | |
| tu_hoi | | | | | | | |
| hoi_sau | | | | | | | |
| neu_y_rieng | | | | | | | |

## Ba tin model gắn sai
| Mã tin | Nhãn chốt | Model gắn | Vì sao sai (định nghĩa mơ hồ, thiếu ngữ cảnh, bị câu trong tin lái…) |
|---|---|---|---|
| | | | |

## Phân bố nhãn trên mẫu 300 tin sạch (`random.seed(20)`, prompt v1)

**Phạm vi mẫu:** 300 tin lấy ngẫu nhiên từ `2.019` tin sạch (đã lọc `79` tài khoản `dev`, `labcoach-k3`, `(không ghi)` và tách riêng 30 tin phiếu gắn tay).

### Bộ nhãn A · Mức chủ động và độ sâu
| Nhóm mức | Nhãn | Số tin | Tỷ lệ |
|---|---|---:|---:|
| 2 · Chủ động | `tu_hoi` | 81 | 27,0% |
| 1 · Bị động | `bam_nut` | 78 | 26,0% |
| 3 · Đào sâu | `hoi_sau` | 47 | 15,7% |
| 0 · Không về bài | `ngoai_bai` | 34 | 11,3% |
| 0 · Không về bài | `coc_loc` | 27 | 9,0% |
| 4 · Kiến tạo | `neu_y_rieng` | 17 | 5,7% |
| 1 · Bị động | `dap_ngan` | 16 | 5,3% |

**Nhận xét nhanh Bộ A:**
- Chỉ **21,3%** tin nhắn đạt mức **đào sâu hoặc kiến tạo** (`hoi_sau` + `neu_y_rieng`), trong khi **20,3%** là **không về bài** (`coc_loc` + `ngoai_bai`, gồm cả các tin tiêm lệnh/prompt injection như `T00444`, `T00033`, `T00032`, `T00031`).
- Thêm **31,3%** ở mức **bị động** (`bam_nut` + `dap_ngan`). Vì vậy khi đo "dùng Trợ giảng AI" ở dashboard, tách riêng tin tự viết (bỏ `bam_nut` và `coc_loc`/`ngoai_bai`) là cần thiết.

### Bộ nhãn B · Nhu cầu khi nhắn AI
| Nhãn B | Số tin | Tỷ lệ |
|---|---:|---:|
| `hieu_khai_niem` | 129 | 43,0% |
| `khac` | 59 | 19,7% |
| `ap_dung_tinh_huong` | 39 | 13,0% |
| `giai_bai_tap` | 29 | 9,7% |
| `tom_tat_on_bai` | 18 | 6,0% |
| `phan_hoi_lop_ao` | 14 | 4,7% |
| `van_hanh_ho_tro` | 12 | 4,0% |

**Nhận xét nhanh Bộ B:**
- Nhu cầu lớn nhất là **`hieu_khai_niem` (43,0%)**, tiếp theo là **`ap_dung_tinh_huong` (13,0%)** và **`giai_bai_tap` (9,7%)**. Nhóm `khac` trên 300 tin tăng lên `19,7%` do trong tập rộng có nhiều tin cộc lốc và tiêm lệnh/ngoài bài (`coc_loc` + `ngoai_bai`).
