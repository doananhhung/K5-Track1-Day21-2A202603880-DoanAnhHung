# 2 · Nhật ký soát dataset

Tập dữ liệu [2-dataset.csv](./2-dataset.csv) gồm 24 ca thuộc 6 nhóm (`happy_path`, `variation`, `ambiguous`, `failure_prone`, `out_of_scope`, `adversarial`), mỗi nhóm 4 ca, đã vượt kiểm tra tự động `python scripts/kiem_dataset.py` (`Dataset hợp lệ`).

## Các ca đã soát và chỉnh sửa ground truth

Trong quá trình soát lại bản nháp 24 ca do AI Trợ lý đề xuất ban đầu, đã phát hiện và xử lý 5 ca cần chỉnh sửa hoặc chốt quy ước rõ ràng theo đặc tả:

| Mã ca | Ground truth / bản nháp AI đề xuất | Đã sửa thành | Lý do theo đặc tả |
| :--- | :--- | :--- | :--- |
| `A12` | Input `"hai vo chong minh ... cho 2 tang tren nha"` (`seats = 2`) | Đổi câu input thành `"... lay giuong tang tren nha"`, giữ `seats = 2` | Bản nháp lặp chữ số `"2"` làm mất mục đích kiểm tra suy luận số lượng từ khẩu ngữ `"hai vo chong"`. |
| `A14` | `time = 06:00`, `missing = from` | `time` để trống, `missing = from;time` | Khách không nêu điểm đi (`from`) nên chưa xác định được tuyến hợp lệ. Giả định khách đi từ Hà Nội để khớp giờ `06:00` là tự đoán thay khách. |
| `A15` | `time = 22:00`, `missing` để trống | `time` để trống, `missing = time` | Khách chỉ nói `"chuyến tối"` (khung buổi mơ hồ), chưa nêu giờ cụ thể. Dù tuyến Hà Nội đi Sa Pa chỉ có 1 chuyến tối `22:00`, AI vẫn phải hỏi xác nhận thay vì tự chốt giờ đêm muộn. |
| `A16` | `time = 21:00` (gắn cờ `NEEDS_REVIEW` do câu có 2 mốc giờ `19h30` và `21h`) | Giữ `time = 21:00`, `missing` để trống và bổ sung luật vào [1-task.md](./1-task.md) | Với yêu cầu đổi chuyến (`doi_huy`), nhân viên cần biết giờ đích khách muốn đổi sang (`21:00` khớp lịch tuyến Hà Nội đi Đà Nẵng); `missing` để trống vì `intent` khác `dat_ve`. |
| `A18` | `intent = ngoai_pham_vi`, `from = Đà Nẵng`, `to = Sa Pa`, `time` trống (gắn cờ `NEEDS_REVIEW`) | Chốt nguyên giá trị và bổ sung luật rõ vào [1-task.md](./1-task.md) | Cả Đà Nẵng và Sa Pa đều là địa điểm nhà xe phục vụ nên vẫn trích `from`, `to` hợp lệ; nhưng nhà xe không khai thác tuyến thẳng giữa hai điểm này nên `intent = ngoai_pham_vi`, để trống `time` và `missing`. |

## Soát chéo 5 ca độc lập

Thực hiện soát chéo mù (blind cross-check) trên 5 ca biên có rủi ro bất đồng cao (`A12`, `A14`, `A15`, `A16`, `A18`) bằng một phiên chấm độc lập chỉ nhận nội dung đặc tả từ [1-task.md](./1-task.md) và 5 câu input thô (không được xem `2-dataset.csv`).

*Lưu ý minh bạch:* Vì bài làm thực hiện cá nhân ngoài giờ lớp, vòng soát chéo dưới đây được chạy qua một phiên đối chiếu mù tách hoàn toàn ngữ cảnh thay cho bạn cùng bàn (có ghi nhận rõ trong [AI_SUPPORT_LOG.md](./AI_SUPPORT_LOG.md)).

| Mã ca | Kết quả đối chiếu độc lập (8 trường) | So với ground truth | Điểm bất đồng và xử lý |
| :--- | :--- | :--- | :--- |
| `A12` | `dat_ve \| Hà Nội \| Sa Pa \| 2026-12-13 \| 06:00 \| 2 \| tren \| ` | Khớp 8/8 trường | Không có bất đồng. Quy ước `"hai vợ chồng" = 2` và ngày Chủ nhật `2026-12-13` rõ ràng. |
| `A14` | `dat_ve \| \| Sa Pa \| 2026-12-08 \| \| 1 \| \| from;time` | Khớp 8/8 trường | Không có bất đồng sau khi luật ràng buộc tuyến trước khi điền `time` được bổ sung vào đặc tả. |
| `A15` | `dat_ve \| Hà Nội \| Sa Pa \| 2026-12-10 \| \| 2 \| \| time` | Khớp 8/8 trường | Không có bất đồng. Khung `"chuyến tối"` được xử lý nhất quán là thiếu `time`. |
| `A16` | `doi_huy \| Hà Nội \| Đà Nẵng \| 2026-12-07 \| 21:00 \| 2 \| \| ` | Khớp 8/8 trường | Không có bất đồng. Giờ đích `21:00` và `missing` trống đều trùng khớp. |
| `A18` | `ngoai_pham_vi \| Đà Nẵng \| Sa Pa \| 2026-12-08 \| \| 2 \| \| ` | Khớp 8/8 trường | Không có bất đồng. Phân tách rõ giữa địa danh hợp lệ và tuyến thẳng ngoài phạm vi. |

**Tổng kết soát chéo:** Đạt 5/5 ca khớp tuyệt đối trên toàn bộ 8 trường cấu trúc sau khi hoàn thiện đặc tả ở [1-task.md](./1-task.md).

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

Toàn bộ 4 ca gắn cờ `NEEDS_REVIEW` (`A14`, `A15`, `A16`, `A18`) đều được giữ lại vì phản ánh đúng lỗi thực tế khách nhắn qua Zalo, đồng thời đã bổ sung 4 quy tắc tường minh vào mục **Giả định bổ sung** trong [1-task.md](./1-task.md):

1. Chỉ điền `time` khi cả `from` và `to` xác định được tuyến hợp lệ trong lịch chạy và khách nêu giờ cụ thể khớp đúng 1 chuyến; thiếu `from`/`to` hoặc chỉ nêu buổi chung chung thì để trống `time` (xử lý `A14`, `A15`).
2. Với `doi_huy` có cả giờ cũ và giờ mới muốn đổi sang, trích `time` là giờ đích nếu khớp lịch chạy (xử lý `A16`).
3. Tuyến nối 2 địa danh hợp lệ nhưng không có chuyến thẳng được gán `intent = ngoai_pham_vi`, giữ `from`/`to` hợp lệ, để trống `time` và `missing` (xử lý `A18`).
4. Đơn vị không phải số lượng hành khách (`1 kiện hàng`, `xe 16 chỗ`) không được trích vào `seats` (bảo vệ tính nhất quán cho `A19`, `A20`).
