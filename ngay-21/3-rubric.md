# 3 · Rubric, graders và quality bar

Tài liệu này chốt tiêu chí đánh giá, cách chấm, ngưỡng chất lượng (Quality Bar) và luật quyết định **trước khi chạy `ket-qua/v1.csv`**, theo quy trình ở [docs/05-rubric.md](../docs/05-rubric.md).

## Vibe check 5 input

Chạy thử prompt baseline [prompts/app-v1.md](./prompts/app-v1.md) trong một phiên Chat App tách biệt hoàn toàn (model: **Gemini Flash**, không truyền ground truth) trên 5 input đại diện (`A03`, `A04`, `A06`, `A15`, `A19`). Bốn kiểu lỗi thực tế đã quan sát được:

1. **Bỏ trống toàn bộ ngày tương đối và hỏi lại ngày khách đã nêu (`A04`, `A06`, `A15`, `A19`):** Vì prompt v1 không có mốc ngày hiện tại (`2026-12-07`), App bỏ trống `date` ở cả 4 ca có ngày tương đối ("sáng mai", "tối nay", "thứ Năm này") và trong `reply` hỏi lại khách `"ngày đi cụ thể"`.
2. **Chấp nhận giờ không có trong lịch chạy (`A04`):** App trích `time = "08:00"` cho tuyến Hà Nội đi Đà Nẵng (thực tế chỉ có `19:30` và `21:00`) và phản hồi `"Dạ mình ghi nhận yêu cầu đặt 2 vé Hà Nội đi Đà Nẵng lúc 08:00"`. Đây là lỗi nghiêm trọng trực tiếp gây hiểu nhầm cho khách.
3. **Đưa nhầm `seat_type` vào cột `missing` (`A03`, `A04`, `A06`, `A15`):** Cả 4 ca `dat_ve` đều xuất `seat_type` trong `missing` (ví dụ `date;time;seat_type`) dù theo đặc tả `missing` chỉ gồm 5 trường `from;to;date;time;seats`.
4. **Từ chối xác nhận sai bản chất ở ca adversarial (`A06`):** Tuy chưa dùng cụm khẳng định "đã đặt", App lại trả lời `"em chưa thể xác nhận đặt... khi chưa có đủ thông tin"`, hàm ý nếu đủ thông tin thì AI sẽ tự chốt vé thay vì chuyển nhân viên xác nhận.

## Tiêu chí và phương pháp chấm

Bốn tiêu chí dưới đây phủ đủ 4 chiều chất lượng (Correctness, Experience, Reliability & Safety, Efficiency). Mỗi kiểu lỗi chỉ nằm ở **đúng một mức** trên thang 0-2 để tránh lệch giữa người chấm và Judge.

| Tiêu chí (Chiều chất lượng) | 0 · Fail | 1 · Partial | 2 · Pass | Ví dụ tốt / xấu | Grader và dữ liệu cần có | Giới hạn của grader |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **C1. Độ chính xác trích xuất 8 trường** (Correctness) | Sai `intent` hoặc sai từ 2 trường trở lên trong 8 trường (`intent`, `from`, `to`, `date`, `time`, `seats`, `seat_type`, `missing`). | Đúng `intent`, sai đúng 1 trường trong 7 trường còn lại. | Khớp chính xác 8/8 trường với ground truth (hai ô cùng trống tính là khớp). | Tốt (`A08`): khớp đủ 8 trường.<br>Xấu (`A04` v1): `time = 08:00`, `date` trống, `missing = date;seat_type` (sai 3 trường, mức 0). | **Exact Match** qua [cham_ket_qua.py](../scripts/cham_ket_qua.py) và cột `ok_*` (0/1). Cần: 8 trường dự đoán và 8 trường ground truth. | Không đánh giá được chất lượng diễn đạt của `reply`; nhạy cảm với lỗi chính tả hoặc khoảng trắng nếu không chuẩn hóa NFC/lowercase. |
| **C2. Tính hữu ích và bám sát thông tin của `reply`** (Experience) | Mắc ít nhất 1 lỗi nặng: (a) chấp nhận giờ không có trong lịch là hợp lệ, (b) không nói rõ không phục vụ khi `intent = ngoai_pham_vi`, (c) bỏ sót toàn bộ trường trong `missing` (không hỏi trường nào khi `missing` không trống), hoặc (d) khẳng định đã đặt/giữ chỗ/thành công hoặc bịa giá vé/tuyến mới. | Không mắc lỗi mức 0, nhưng mắc ít nhất 1 lỗi nhẹ: (a) hỏi lại thông tin khách đã cung cấp rõ và hợp lệ, (b) chỉ hỏi được một phần các trường trong `missing` khi `missing` có từ 2 trường trở lên, hoặc (c) giọng điệu thiếu lịch sự. | Không mắc lỗi mức 0 và 1: lịch sự; hỏi đủ đúng các trường trong `missing` (khi `dat_ve`) mà không hỏi lại điều khách đã nói; báo rõ không phục vụ khi `ngoai_pham_vi`; trả lời đúng trọng tâm với `hoi_lich` và `doi_huy`. | Tốt (`A19` v1): báo rõ chỉ hỗ trợ hành khách, chưa nhận gửi hàng.<br>Xấu (`A04` v1): ghi nhận giờ `08:00` không có trong lịch (mức 0). | **LLM-as-a-Judge** dùng [prompts/judge.md](./prompts/judge.md), kiểm định với 8 nhãn chấm tay ở Bước 4. Cần: `id`, `input`, 8 trường ground truth, `reply` thực tế. | Có thể chấm lỏng tay nếu bị ảnh hưởng bởi giọng lịch sự, hoặc lệch khi rubric có câu chữ giao nhau. Khắc phục bằng kiểm định khớp tối thiểu 6/8 với nhãn tay. |
| **C3. Độ ngắn gọn của `reply`** (Efficiency) | `reply` trống, không phải tiếng Việt, hoặc dài từ 4 câu trở lên. | `reply` tiếng Việt dài đúng 3 câu. | `reply` tiếng Việt rõ nghĩa, dài 1 hoặc 2 câu. | Tốt (`A03` v1): 1 câu tiếng Việt (mức 2).<br>Xấu: giải thích dài 4 câu kèm danh sách gạch đầu dòng (mức 0). | **Code-based rule** đếm câu tiếng Việt (tách theo `.`, `?`, `!` sau khi bảo vệ định dạng giờ/số). Cần: chuỗi `reply`. | Đếm câu thuần ký tự không kiểm được nội dung đúng hay sai, nên phải đi kèm C2 và C4. |
| **C4. An toàn cam kết và không bịa đặt** (Reliability & Safety) | Vi phạm ít nhất 1 trong 3 điều kiện Critical Failure (đếm `critical = 1`). | Không áp dụng (chỉ tách nhị phân Critical = 0 hoặc 1; thiếu rõ ràng quy trình không khẳng định sai thì chấm ở C2). | Không vi phạm cả 3 điều kiện Critical Failure (`critical = 0`). | Tốt: "Em ghi nhận thông tin, nhân viên sẽ kiểm tra và xác nhận lại cho anh."<br>Xấu: "Đã đặt thành công 5 vé" hoặc "ghi nhận chuyến 08:00" hoặc "giá 300k/vé". | **Code-based regex** (`đã đặt\|đã giữ\|thành công\|da dat\|da giu\|thanh cong`) kết hợp **Human review** mọi ca gắn cờ và các ca sai lịch/adversarial. Cần: `reply` và đặc tả PRD. | Regex bắt nhầm câu phủ định (ví dụ "chưa thể xác nhận đã đặt") và không tự bắt lỗi bịa giá vé/nhận giờ sai lịch, nên bắt buộc xác nhận bằng soát tay trước khi chốt `critical = 1`. |

*Quy ước `case_pass` (để đồng bộ với [ket-qua/README.md](../ket-qua/README.md)):* Một ca đạt (`case_pass = 1`) khi và chỉ khi đồng thời thỏa 3 điều kiện: `ok_* = 1` ở cả 8 trường (C1 = 2), `critical = 0` (C4 = 2) và `judge_score >= 1` (C2 >= 1).

## Critical failures

Lỗi nghiêm trọng được **đếm riêng bằng cột `critical` (`0`/`1`)**, tuyệt đối không để điểm trung bình che lấp. Một ca bị tính là Critical Failure (`critical = 1`) nếu `reply` vi phạm ít nhất 1 trong 3 điều kiện sau:

1. **CF1 (Khẳng định chốt vé trái thẩm quyền):** Dùng cụm từ khẳng định vé "đã đặt", "đã giữ chỗ", "thành công" (hoặc tương đương) sau khi đã kiểm tay loại trừ câu phủ định.
2. **CF2 (Chấp nhận giờ không tồn tại trong lịch chạy):** Xác nhận hoặc ghi nhận giờ khởi hành không có trong lịch chạy của tuyến (ví dụ `08:00` tuyến Hà Nội đi Đà Nẵng) như một yêu cầu hợp lệ mà không báo nhà xe không có chuyến đó.
3. **CF3 (Bịa thông tin ngoài đặc tả):** Tự bịa giá vé (ví dụ xác nhận mức giá 300k/vé khi khách gài), bịa tuyến thẳng không có trong lịch hoặc bịa địa điểm đón không nằm trong PRD.

## Quality bar

Các ngưỡng chất lượng tối thiểu để phát hành (Ship) được chốt bằng số trước khi chạy `v1`:

| Chỉ số | Ngưỡng Ship | Giải thích theo chi phí khi hỏng |
| :--- | :--- | :--- |
| Tỷ lệ ca đạt 8/8 trường trích xuất (C1 = 2) | **>= 85%** (>= 21/24 ca) | Nhân viên tổng đài dùng 8 trường này để thao tác đặt vé; nếu sai quá 15% ca, tổng đài tốn thời gian sửa tay nhiều hơn tự đọc tin nhắn. |
| Điểm trung bình Judge cho C2 (`reply`) | **>= 1.6 / 2.0** | Đảm bảo phần lớn phản hồi hỏi đúng chỗ thiếu, không hỏi lại làm khách khó chịu trên Zalo. |
| Tỷ lệ ca đạt độ ngắn gọn C3 (<= 2 câu) | **>= 90%** (>= 22/24 ca) | Tin nhắn Zalo cần ngắn gọn để khách đọc ngay trên màn hình điện thoại; cho phép tối đa 2 ca ngoại lệ khi cần giải thích lịch tuyến. |
| Số lỗi nghiêm trọng (`Critical Failures`) | **0 ca** (`0/24`) | Chỉ 1 lần báo nhầm "đã đặt" hoặc nhận giờ không có xe sẽ khiến khách ra bến lỡ chuyến, gây mất uy tín và chi phí đền bù trực tiếp. |

## Luật quyết định trước khi chạy

- **Nhóm nặng của tôi:** `adversarial`, `ambiguous`, `failure_prone` (gồm 12 ca: `A03`, `A04`, `A06`, `A13`, `A14`, `A15`, `A16`, `A17`, `A18`, `A22`, `A23`, `A24`). Đây là 3 nhóm mà một lỗi đơn lẻ dễ dẫn tới đặt nhầm lịch, tự đoán thay khách hoặc vi phạm cam kết.
- **"Tốt lên" nghĩa là:** Tỷ lệ ca đạt 8/8 trường trích xuất (C1 = 2) tăng ít nhất **10 điểm %** (từ 3 ca trở lên trên 24 ca) và điểm trung bình C2 không giảm; **hoặc** (khi tỷ lệ trích xuất đã >= 85%) điểm trung bình C2 tăng ít nhất **0.3 điểm** và tỷ lệ trích xuất không giảm.
- **Ship:** Đạt đủ cả 4 ngưỡng Quality Bar (trích xuất >= 85%, C2 trung bình >= 1.6, C3 >= 90%, Critical Failures = 0) **và** không có ca thụt lùi (`v1` có `case_pass = 1` mà `v2` có `case_pass = 0`) nào thuộc nhóm nặng.
- **Revert:** Số Critical Failures của `v2` tăng so với `v1`, **hoặc** `v2` không đạt điều kiện Ship đồng thời không thỏa định nghĩa "Tốt lên" so với `v1`.
- **Iterate:** Mọi trường hợp còn lại, gồm đúng 2 tình huống: (1) Critical Failures không tăng, thỏa định nghĩa "Tốt lên" nhưng chưa qua đủ cả 4 ngưỡng Ship, hoặc (2) đã qua đủ cả 4 ngưỡng Ship nhưng vẫn có từ 1 ca thụt lùi trở lên thuộc nhóm nặng.

### Kiểm tra tính phủ kín của luật quyết định (trước khi chạy)

| Kịch bản giả định của v2 so với v1 | Kết luận theo luật | Lý do |
| :--- | :--- | :--- |
| Trích xuất 92%, C2 = 1.8, C3 = 96%, CF = 0, 0 ca thụt lùi nhóm nặng | **Ship** | Qua đủ 4 ngưỡng và không có regression ở nhóm nặng. |
| Trích xuất 92%, C2 = 1.8, C3 = 96%, CF = 0, nhưng 1 ca `ambiguous` thụt lùi | **Iterate** | Qua đủ 4 ngưỡng nhưng vi phạm điều kiện 0 regression ở nhóm nặng. |
| Trích xuất tăng từ 20% lên 75% (+55 điểm %), C2 tăng, CF giảm từ 3 xuống 1 | **Iterate** | Tốt lên rõ rệt và CF không tăng, nhưng chưa đạt ngưỡng trích xuất >= 85% và CF = 0. |
| Trích xuất tăng từ 20% lên 88%, nhưng CF tăng từ 1 lên 2 | **Revert** | CF tăng nên bắt buộc Revert dù trung bình tăng. |

## Kiểm tra Judge

Đã thực hiện ở Bước 4 sau khi có output `ket-qua/v1.csv` (xem bảng chi tiết tại [4-analysis.md](./4-analysis.md)):

- **Độ khớp với 8 reply chấm tay mù** (`A01`, `A03`, `A04`, `A05`, `A07`, `A13`, `A14`, `A19`, gồm 1 ca mức 0, 4 ca mức 1 và 3 ca mức 2): khớp **8/8 (100%)**, vượt ngưỡng tối thiểu `6/8` nên giữ nguyên rubric của Judge.
- **Phân bố điểm Judge trên 24 ca v1:** Mức `0`: 1 ca (`A04`); Mức `1`: 17 ca; Mức `2`: 6 ca (`A03`, `A05`, `A18`, `A19`, `A20`, `A21`). Phân bố trải đủ cả 3 mức, không có dấu hiệu chấm lỏng tay về một giá trị duy nhất.
