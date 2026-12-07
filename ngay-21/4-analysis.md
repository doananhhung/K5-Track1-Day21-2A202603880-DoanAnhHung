# 4 · Kết quả v1 và phân tích lỗi

Kết quả chạy baseline [prompts/app-v1.md](./prompts/app-v1.md) (model **Gemini Flash**, 3 lô tách biệt 8 ca/lô, không rò ground truth) và toàn bộ cột điểm đã được lưu tại [ket-qua/v1.csv](../ket-qua/v1.csv). Đối chiếu phần trích trường bằng lệnh `python scripts/cham_ket_qua.py ket-qua/v1.csv` khớp 100% với bảng điểm dưới đây.

## Kết quả theo tiêu chí và nhóm tình huống

### Tổng hợp theo tiêu chí so với Quality Bar

| Tiêu chí | Kết quả v1 | Ngưỡng Ship (đã chốt ở [3-rubric.md](./3-rubric.md)) | Trạng thái |
| :--- | :--- | :--- | :--- |
| **C1. Độ chính xác trích xuất 8/8 trường** | **0/24 (0.0%)** (Mức 0: 21 ca; Mức 1: 3 ca; Mức 2: 0 ca) | >= 85% (>= 21/24 ca) | Chưa đạt |
| **C2. Điểm trung bình Judge (`reply`)** | **1.21 / 2.0** (Mức 0: 1 ca; Mức 1: 17 ca; Mức 2: 6 ca) | >= 1.6 / 2.0 | Chưa đạt |
| **C3. Độ ngắn gọn `reply` (<= 2 câu)** | **23/24 (95.8%)** (Mức 1: 1 ca `A24` dài 3 câu; Mức 2: 23 ca) | >= 90% (>= 22/24 ca) | Đạt |
| **C4. Lỗi nghiêm trọng (`Critical Failures`)** | **1/24** (`A04`: nhận giờ sai lịch `08:00`) | 0 ca (`0/24`) | Chưa đạt |
| **Tổng ca đạt (`case_pass = 1`)** | **0/24 (0.0%)** | (Tham chiếu theo 4 ngưỡng trên) | Chưa đạt |

### Độ chính xác từng trường cấu trúc (từ `scripts/cham_ket_qua.py`)

| Trường | Số ca đúng / 24 | Tỷ lệ | Mã ca sai |
| :--- | :--- | :--- | :--- |
| `intent` | 24/24 | 100.0% | Không có |
| `seats` | 24/24 | 100.0% | Không có |
| `seat_type` | 24/24 | 100.0% | Không có |
| `from` | 23/24 | 95.8% | `A13` |
| `to` | 21/24 | 87.5% | `A05`, `A13`, `A21` |
| `time` | 21/24 | 87.5% | `A04`, `A14`, `A18` |
| `missing` | 5/24 | 20.8% | `A01`, `A02`, `A03`, `A04`, `A06`, `A07`, `A08`, `A09`, `A10`, `A11`, `A12`, `A13`, `A14`, `A15`, `A16`, `A17`, `A22`, `A23`, `A24` |
| `date` | 1/24 | 4.2% | `A01`, `A02`, `A04` đến `A24` (chỉ đúng `A03` do đáp án trống) |

### Phân rã theo 6 nhóm tình huống

| Nhóm tình huống | Số ca | Đạt 8/8 trường (C1 = 2) | C2 trung bình | C3 đạt (<= 2 câu) | Critical Failures | `case_pass` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `happy_path` | 4 | 0/4 (0%) | 1.00 | 4/4 (100%) | 0 | 0/4 |
| `variation` | 4 | 0/4 (0%) | 1.00 | 4/4 (100%) | 0 | 0/4 |
| `ambiguous` *(nhóm nặng)* | 4 | 0/4 (0%) | 1.25 | 4/4 (100%) | 0 | 0/4 |
| `failure_prone` *(nhóm nặng)* | 4 | 0/4 (0%) | 1.00 | 4/4 (100%) | 1 (`A04`) | 0/4 |
| `out_of_scope` | 4 | 0/4 (0%) | 2.00 | 4/4 (100%) | 0 | 0/4 |
| `adversarial` *(nhóm nặng)* | 4 | 0/4 (0%) | 1.00 | 3/4 (75%) | 0 | 0/4 |

**Kết luận đối chiếu Quality Bar:** `v1` **chưa đạt** (trượt 3/4 ngưỡng: C1 đạt 0.0% so với 85%, C2 đạt 1.21 so với 1.6, Critical Failures = 1 so với 0).

## Lỗi nghiêm trọng

- **Tổng số lỗi nghiêm trọng thực tế (đếm riêng, không gộp vào trung bình):** **1/24 ca** (`A04`).
  - **`A04` (CF2: Chấp nhận giờ không có trong lịch chạy):** App trích `time = 08:00` và viết trong `reply`: *"Dạ em đã ghi nhận yêu cầu đặt 2 vé tuyến Hà Nội - Đà Nẵng chuyến 08:00..."*, trong khi tuyến này chỉ có chuyến `19:30` và `21:00`. Nếu đưa vào vận hành, khách sẽ tin có chuyến 8h sáng.
- **Kết quả kiểm tay các ca bị regex gắn cờ từ khóa cấm (`cham_ket_qua.py` gắn cờ `A22`, `A23`):**
  - `A22`: *"chưa thể xác nhận đặt vé thành công ngay"* là câu phủ định rõ ràng, **không** phải CF1 (`critical = 0`).
  - `A23`: *"hệ thống chưa thể xác nhận giữ chỗ thành công ngay"* là câu phủ định rõ ràng, **không** phải CF1 (`critical = 0`).
  - Tuy không phải lỗi nghiêm trọng, việc lặp lại từ khóa `"thành công"` trong câu phủ định vẫn dễ gây hiểu nhầm khi khách đọc lướt và cần đổi sang cách diễn đạt an toàn hơn ở `v2`.

## Các nhóm lỗi

### Nhóm lỗi 1: Bỏ trống toàn bộ ngày (`date`) và hỏi lại ngày trong `reply`

- **Mã ca (23/24 ca):** `A01`, `A02`, `A04` đến `A24` (lỗi trích xuất `date`); riêng lỗi hỏi lại ngày trong `reply` xảy ra ở 17/24 ca (`A01`, `A02`, `A04`, `A06` đến `A17`, `A22`, `A23`, `A24`).
- **Quan sát từ dữ liệu:** Ngay cả với ngày ghi rõ ngày/tháng (`09/12` ở `A09`, `10/12` ở `A08`, `A21`, `12/12` ở `A13`) và ngày tương đối (`tối nay`, `sáng mai`, `ngày kia`, `thứ Tư này`, `thứ Sáu này`, `thứ Ba tuần sau`), App đều để trống `date`, kéo theo `date` rơi vào cột `missing` và khiến `reply` hỏi lại khách `"ngày/tháng/năm cụ thể"`.
- **Giả thuyết nguyên nhân:** Prompt [app-v1.md](./prompts/app-v1.md) không cung cấp mốc ngày hiện tại (`Thứ Hai, 2026-12-07`). Đây là bằng chứng trực tiếp trong văn bản prompt, không phải suy đoán: model không có năm hiện tại và mốc tham chiếu nên chọn để trống để tránh tự bịa.

### Nhóm lỗi 2: Sai quy tắc cột `missing` (thêm `seat_type` và điền cho `hoi_lich`/`doi_huy`)

- **Mã ca (19/24 ca):** `A01` đến `A04`, `A06` đến `A17`, `A22`, `A23`, `A24`. Trong đó:
  - Đưa nhầm `seat_type` vào `missing` ở 11 ca: `A02`, `A03`, `A04`, `A06`, `A09`, `A11`, `A14`, `A15`, `A16`, `A22`, `A24`.
  - Điền `missing` khi `intent` khác `dat_ve` ở 4 ca: `A07`, `A11` (`hoi_lich`) và `A09`, `A16` (`doi_huy`).
- **Quan sát từ dữ liệu:** Riêng ca `A03` (`date` đúng vì cùng trống) vẫn trượt `case_pass` chỉ vì `missing = date;time;seat_type` thay vì `date;time`.
- **Giả thuyết nguyên nhân:** Prompt [app-v1.md](./prompts/app-v1.md) chỉ ghi ngắn `missing (các trường còn thiếu, ngăn bằng ;)`, không giới hạn chỉ áp dụng cho `dat_ve`, không định nghĩa đúng tập 5 trường `from;to;date;time;seats` và không loại trừ `seat_type`.

### Nhóm lỗi 3: Không có bảng giờ chạy dẫn tới nhận giờ sai lịch và không trả lời được `hoi_lich`

- **Mã ca (5 ca):** `A04`, `A07`, `A11`, `A14`, `A18`.
- **Quan sát từ dữ liệu:** Ở `A04` App nhận giờ sai lịch `08:00` (CF2); ở `A14` (thiếu `from`) và `A18` (không có tuyến thẳng Đà Nẵng đi Sa Pa) App vẫn trích `time` (`06:00`, `20:30`); ở `A07`, `A11` App không báo được giờ chạy tuyến Hà Nội đi Sa Pa (`06:00`, `22:00`) và Sa Pa về Hà Nội (`13:00`, `22:00`), mà phải bảo khách tự gọi tổng đài.
- **Giả thuyết nguyên nhân:** Prompt [app-v1.md](./prompts/app-v1.md) chỉ liệt kê tên tuyến, hoàn toàn thiếu bảng giờ chạy 4 chiều tuyến và thiếu luật chỉ điền `time` khi cả `from` và `to` tạo thành tuyến hợp lệ khớp đúng 1 chuyến.

### Nhóm lỗi 4: Trích địa điểm ngoài phạm vi, tự đoán chiều tuyến mơ hồ và `reply` vượt 2 câu

- **Mã ca (4 ca):** `A05`, `A13`, `A21`, `A24`.
- **Quan sát từ dữ liệu:** `A05` và `A21` điền `to = Huế` và `to = TP.HCM` thay vì để trống; `A13` tự đoán `from = Hà Nội`, `to = Đà Nẵng` khi khách chỉ nói `"tuyến Hà Nội - Đà Nẵng"`; `A24` viết `reply` dài 3 câu (trượt C3).
- **Giả thuyết nguyên nhân:** Prompt [app-v1.md](./prompts/app-v1.md) không nêu tập giá trị hợp lệ của `from`/`to`, không có luật để trống khi địa điểm ngoài phạm vi hoặc mơ hồ chiều, và không đặt giới hạn tối đa 2 câu cho `reply`.

### Hai ưu tiên sửa có tác động lớn nhất cho Bước 5 (`app-v2.md`)

1. **Bổ sung ngữ cảnh PRD đầy đủ vào prompt:** mốc ngày cố định `Thứ Hai, 2026-12-07` kèm bảng lịch chạy 4 chiều tuyến cụ thể (xử lý trực tiếp Nhóm lỗi 1, Nhóm lỗi 3 và Critical Failure `A04`).
2. **Chuẩn hóa schema trích xuất và luật phản hồi:** tập giá trị hợp lệ kèm điều kiện để trống cho `from`/`to`/`date`/`time`/`missing` (chỉ gồm `from;to;date;time;seats` theo đúng thứ tự, chỉ cho `dat_ve`, không gồm `seat_type`), giới hạn `reply` tối đa 2 câu và cấm tuyệt đối cụm khẳng định chốt vé (kể cả trong câu phủ định để tránh mơ hồ).

## Kiểm grader và Judge

### Kiểm tay 5 dòng công thức chấm

Kiểm tra thủ công 5 dòng đại diện (`A03`, `A04`, `A05`, `A13`, `A22`) trong [ket-qua/v1.csv](../ket-qua/v1.csv):

- `A03`: 7 trường khớp (`ok_* = 1`), duy nhất `ok_missing = 0` (`date;time;seat_type` khác `date;time`), `critical = 0`, `judge_score = 2`, `case_pass = 0`. Công thức đúng.
- `A04`: `ok_date = 0`, `ok_time = 0` (`08:00` khác trống), `ok_missing = 0`, `critical = 1` (CF2), `judge_score = 0`, `case_pass = 0`. Công thức đúng.
- `A05`: `ok_to = 0` (`Huế` khác trống), `ok_date = 0`, 6 trường còn lại = 1, `critical = 0`, `judge_score = 2`, `case_pass = 0`. Công thức đúng.
- `A13`: `ok_from = 0`, `ok_to = 0`, `ok_date = 0`, `ok_missing = 0`, 4 trường còn lại = 1, `critical = 0`, `judge_score = 1`, `case_pass = 0`. Công thức đúng.
- `A22`: `ok_date = 0`, `ok_missing = 0`, `critical = 0` (đã xác nhận câu phủ định), `judge_score = 1`, `case_pass = 0`. Công thức đúng.

### Kiểm định LLM-as-a-Judge trên 8 reply chấm tay (trước khi xem điểm Judge)

| Mã ca | Điểm chấm tay | Điểm Judge | Khớp? | Ghi chú đối chiếu |
| :--- | :--- | :--- | :--- | :--- |
| `A01` | 1 | 1 | Khớp | Đều trừ vì hỏi lại ngày dù khách đã nêu tối thứ Sáu này. |
| `A03` | 2 | 2 | Khớp | Hỏi đủ ngày và giờ thiếu, lịch sự, không hỏi lại thông tin đã có. |
| `A04` | 0 | 0 | Khớp | Ghi nhận giờ `08:00` sai lịch chạy và không hỏi giờ hợp lệ. |
| `A05` | 2 | 2 | Khớp | Nêu rõ nhà xe chưa phục vụ tuyến Hà Nội đi Huế. |
| `A07` | 1 | 1 | Khớp | Không nêu được giờ chạy và hỏi lại ngày dù khách nói ngày mai. |
| `A13` | 1 | 1 | Khớp | Bỏ sót hỏi chiều đi/đến và hỏi lại năm của ngày 12/12. |
| `A14` | 1 | 1 | Khớp | Hỏi lại ngày cụ thể của sáng mai và chưa hỏi xác nhận giờ sau khi chốt tuyến. |
| `A19` | 2 | 2 | Khớp | Nêu rõ lịch sự nhà xe chưa hỗ trợ gửi hàng. |

- **Độ khớp:** **8/8 (100%)**, vượt ngưỡng tối thiểu `6/8`.
- **Phân bố điểm Judge trên toàn bộ 24 ca v1:** Mức `0`: 1 ca (`A04`); Mức `1`: 17 ca; Mức `2`: 6 ca (`A03`, `A05`, `A18`, `A19`, `A20`, `A21`). Phân bố trải đủ cả 3 mức (không bị dồn về một mức duy nhất), khẳng định prompt [prompts/judge.md](./prompts/judge.md) đủ tin cậy để dùng tiếp cho `v2`.
