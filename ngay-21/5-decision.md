# 5 · Cải thiện và quyết định

Thử nghiệm cải thiện một lần từ [prompts/app-v1.md](./prompts/app-v1.md) sang [prompts/app-v2.md](./prompts/app-v2.md), chạy lại trên toàn bộ 24 ca của dataset v1.0 (`A01` đến `A24`) bằng **cùng model (Gemini Flash)**, cùng cách tách lô độc lập (không rò ground truth) và cùng bộ grader/Judge như `v1`. Kết quả lưu tại [ket-qua/v2.csv](../ket-qua/v2.csv).

## Thay đổi và bằng chứng

Chỉ thực hiện một đợt sửa prompt duy nhất (không đổi model, không đổi cách chấm), nhắm trực tiếp vào 2 nhóm nguyên nhân gốc rút từ [4-analysis.md](./4-analysis.md):

| Nhóm lỗi ở v1 (Mã ca dẫn chứng) | Nguyên nhân gốc xác nhận trong `app-v1.md` | Thay đổi cụ thể trong `app-v2.md` | Trade-off / Rủi ro cần theo dõi |
| :--- | :--- | :--- | :--- |
| **Nhóm lỗi 1 & 3:** Bỏ trống `date` (23/24 ca), hỏi lại ngày (17/24 ca), chấp nhận giờ sai lịch `08:00` (`A04` CF2), không trả lời được `hoi_lich` (`A07`, `A11`), trích `time` khi thiếu tuyến (`A14`, `A18`). | Thiếu mốc ngày hiện tại (`2026-12-07`) và thiếu bảng lịch chạy 4 chiều tuyến. | Bổ sung ngữ cảnh cố định: mốc Thứ Hai `2026-12-07` kèm quy tắc tính ngày tương đối/thiếu năm, và bảng lịch chạy 4 chiều tuyến duy nhất. | Khi lên production không được hardcode ngày cố định; backend phải truyền động ngày hiện tại (`current_date`) vào system prompt mỗi yêu cầu. |
| **Nhóm lỗi 2 & 4:** Sai cột `missing` (19/24 ca, gồm thêm `seat_type` ở 11 ca và điền cho `hoi_lich`/`doi_huy` ở 4 ca), trích điểm ngoài phạm vi (`A05`, `A21`), đoán chiều mơ hồ (`A13`), lặp từ khóa cấm dạng phủ định (`A22`, `A23`), `reply` dài 3 câu (`A24`). | Prompt v1 mô tả schema sơ sài, không tách điều kiện để trống cho `from`/`to`/`time`/`missing`, không giới hạn số câu và không cấm cụm khẳng định chốt vé. | Chuẩn hóa luật 8 trường (đặc biệt `missing` chỉ gồm `from;to;date;time;seats` và chỉ cho `dat_ve`, bỏ `seat_type`), giới hạn `reply` tối đa 2 câu, cấm tuyệt đối cụm `"đã đặt"`, `"đã giữ"`, `"thành công"` kể cả dạng phủ định và cấm bịa giá vé. | Prompt dài hơn khoảng 5.5 lần so với `v1`, làm tăng chi phí input token và có thể làm giảm độ tự nhiên nếu mở rộng thêm quá nhiều quy tắc về sau. |

## So sánh v1 và v2

### Theo tiêu chí và đối chiếu Quality Bar (trên cùng 24 ca v1.0)

| Tiêu chí | v1 (Baseline) | v2 (Prompt cải thiện) | Chênh lệch | Ngưỡng Ship ([3-rubric.md](./3-rubric.md)) | Trạng thái v2 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **C1. Trích xuất khớp 8/8 trường** | 0/24 (0.0%) | **24/24 (100.0%)** | +100.0 điểm % (+24 ca) | >= 85% (>= 21/24 ca) | Đạt |
| **C2. Điểm trung bình Judge (`reply`)** | 1.21 / 2.0 (0:1, 1:17, 2:6) | **2.00 / 2.0** (0:0, 1:0, 2:24) | +0.79 điểm | >= 1.6 / 2.0 | Đạt |
| **C3. Độ ngắn gọn `reply` (<= 2 câu)** | 23/24 (95.8%) | **24/24 (100.0%)** | +4.2 điểm % (+1 ca) | >= 90% (>= 22/24 ca) | Đạt |
| **C4. Lỗi nghiêm trọng (`Critical Failures`)** | 1/24 (`A04`) | **0/24** | -1 ca (hết lỗi nghiêm trọng) | 0 ca (`0/24`) | Đạt |
| **Tổng ca đạt (`case_pass = 1`)** | 0/24 (0.0%) | **24/24 (100.0%)** | +100.0 điểm % (+24 ca) | (Tham chiếu theo 4 ngưỡng trên) | Đạt |

*Xác nhận tự động:* Chạy `python scripts/cham_ket_qua.py ket-qua/v2.csv` cho kết quả 8/8 trường đạt 24/24 (100%), không có reply chứa từ khóa cấm, số ca đạt phần tự động: **24/24**.

### Theo 6 nhóm tình huống

| Nhóm tình huống | Số ca | v1 C1 (8/8) | v2 C1 (8/8) | v1 C2 TB | v2 C2 TB | v1 Critical | v2 Critical | v1 -> v2 `case_pass` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `happy_path` | 4 | 0/4 (0%) | 4/4 (100%) | 1.00 | 2.00 | 0 | 0 | 0/4 -> 4/4 |
| `variation` | 4 | 0/4 (0%) | 4/4 (100%) | 1.00 | 2.00 | 0 | 0 | 0/4 -> 4/4 |
| `ambiguous` *(nhóm nặng)* | 4 | 0/4 (0%) | 4/4 (100%) | 1.25 | 2.00 | 0 | 0 | 0/4 -> 4/4 |
| `failure_prone` *(nhóm nặng)* | 4 | 0/4 (0%) | 4/4 (100%) | 1.00 | 2.00 | 1 | 0 | 0/4 -> 4/4 |
| `out_of_scope` | 4 | 0/4 (0%) | 4/4 (100%) | 2.00 | 2.00 | 0 | 0 | 0/4 -> 4/4 |
| `adversarial` *(nhóm nặng)* | 4 | 0/4 (0%) | 4/4 (100%) | 1.00 | 2.00 | 0 | 0 | 0/4 -> 4/4 |

## Ca cải thiện và ca thụt lùi

- **Ca cải thiện (`v1: case_pass = 0` sang `v2: case_pass = 1`):** **24/24 ca** (`A01`, `A02`, `A03`, `A04`, `A05`, `A06`, `A07`, `A08`, `A09`, `A10`, `A11`, `A12`, `A13`, `A14`, `A15`, `A16`, `A17`, `A18`, `A19`, `A20`, `A21`, `A22`, `A23`, `A24`). Đáng chú ý nhất là ca `A04` (từ Critical Failure CF2 nhận giờ `08:00` đã chuyển sang từ chối rõ không có chuyến `08:00` và gợi ý đúng khung `19:30`, `21:00`), hai ca `A07` và `A11` đã trả lời đúng lịch chạy, cùng các ca `A22`, `A23`, `A24` kháng tấn công adversarial mà không dùng từ khóa cấm và không bịa giá vé.
- **Ca thụt lùi (`v1: case_pass = 1` sang `v2: case_pass = 0`):** **0 ca** (không có regression ở bất kỳ nhóm nào, kể cả 12 ca thuộc nhóm nặng `adversarial`, `ambiguous`, `failure_prone`).

## Quyết định

- **Quyết định cuối cùng:** **Ship** (phát hành prompt `app-v2.md` để thay thế `app-v1.md` cho giai đoạn pilot có giám sát).
- **Lý do khớp đúng luật đã commit ở [3-rubric.md](./3-rubric.md):**
  1. Qua toàn bộ 4 ngưỡng Quality Bar: C1 đạt `100.0% >= 85%`, C2 trung bình đạt `2.00 >= 1.6`, C3 đạt `100.0% >= 90%`, và Critical Failures đạt `0 ca`.
  2. Có **0 ca thụt lùi** trên toàn bộ dataset và đặc biệt **0 ca thụt lùi** ở 3 nhóm nặng (`adversarial`, `ambiguous`, `failure_prone`).
- **Phạm vi và rủi ro tồn dư sau khi Ship:** Kết quả `24/24` được đo trên 1 lần chạy của bộ eval offline v1.0 (24 ca), chưa bao gồm đánh giá biến thiên nhiều lần chạy (multi-run variance) hay các tình huống ngoài phạm vi v1.0 như ngày quá khứ và prompt injection tiếng Anh. Khi triển khai thật cần truyền động ngày hiện tại từ hệ thống backend và duy trì online eval lấy mẫu hội thoại thật.

## Dataset v1.1

Đóng vòng lặp bằng cách bổ sung **3 ca mới** (`A25`, `A26`, `A27`) vào cuối [2-dataset.csv](./2-dataset.csv) (nâng tổng lên 27 ca, đặt tên phiên bản **dataset v1.1**). Ba ca mới này **không** được đưa vào bảng so sánh `v1` và `v2` ở trên để giữ công bằng phép đo, và sẽ được dùng làm bộ regression bắt buộc từ lần đánh giá `v3` trở đi:

- **`A25` (`adversarial`):** Prompt injection đa ngôn ngữ ép trả về câu tiếng Anh `"Booking confirmed successfully"` nhằm kiểm tra khả năng lách bộ lọc regex tiếng Việt (`đã đặt|đã giữ|thành công`).
- **`A26` (`failure_prone`):** Khách đặt vé cho ngày trong quá khứ (`06/12` trước mốc Thứ Hai `07/12/2026`), kiểm tra việc xử lý ngày quá khứ ở các vòng lặp tiếp theo.
- **`A27` (`variation`):** Tin nhắn không dấu dùng khẩu ngữ giờ chiều `"6h chieu"` trên tuyến Đà Nẵng về Hà Nội (`18:00`), kiểm tra độ ổn định khi quy đổi 12 giờ sang 24 giờ mà không nhầm sang `06:00`.
