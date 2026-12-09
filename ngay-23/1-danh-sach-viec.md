# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Chuẩn hóa học liệu có quyền sử dụng và rà soát rủi ro cho sinh viên, giảng viên | Trợ lý chỉ trả lời dựa trên nội dung được phép dùng, hạn chế lộ dữ liệu | Ta tin rằng lập danh mục học liệu, quyền truy cập và rủi ro cho nhóm sản phẩm sẽ giảm câu trả lời không có căn cứ. Ta biết mình đúng khi 100% nguồn thử có chủ sở hữu/quyền dùng và không còn rủi ro nghiêm trọng chưa có biện pháp trước ngày 30. | 100% nguồn thử có quyền dùng được ghi nhận; 0 rủi ro nghiêm trọng chưa xử lý; rà soát ngày 30 |
| 2 | Xây bộ đề và rubric kiểm thử cho nhóm sản phẩm | Đội biết đo câu trả lời đúng/sai trước khi bật cho người học | Ta tin rằng bộ đề có đáp án và rubric thống nhất sẽ giúp nhóm phát hiện lỗi trước khi dùng thật. Ta biết mình đúng khi hai người chấm đồng ý ≥ 90% trên 500 tình huống trước ngày 30. | Mức đồng thuận người chấm ≥ 90% trên 500 tình huống; hoàn tất ngày 30 |
| 3 | Thử trợ lý gợi ý học có dẫn nguồn cho sinh viên một môn | Sinh viên tìm được lời giải thích đáng tin và biết khi nào cần hỏi giảng viên | Ta tin rằng gợi ý từng bước, chỉ dựa trên học liệu môn và nêu nguồn cho sinh viên sẽ tăng phiên học hữu ích. Ta biết mình đúng khi ≥ 95% câu trả lời đúng theo rubric và ≥ 80% phiên được đánh giá hữu ích trong thử nghiệm trước ngày 60. | Đúng theo rubric ≥ 95% trên 500 tình huống; hữu ích ≥ 80% trên ≥ 100 phiên; ngày 60 |
| 4 | Tạo hàng chờ giảng viên rà soát câu khó và phản hồi cho sinh viên | Giảng viên kiểm soát được ngoại lệ mà không phải đọc lại mọi phiên | Ta tin rằng chuyển câu thiếu căn cứ cho giảng viên và lưu phản hồi sẽ giảm câu trả lời sai lọt đến sinh viên. Ta biết mình đúng khi ≥ 90% câu cần chuyển được chuyển đúng và trung vị phản hồi của giảng viên ≤ 1 ngày trong ≥ 100 phiên trước ngày 60. | Chuyển đúng ≥ 90%; trung vị phản hồi ≤ 1 ngày trên ≥ 100 phiên; ngày 60 |
| 5 | Lập hồ sơ bằng chứng, nhật ký và quy trình xử lý sự cố | Người học và giảng viên được bảo vệ khi có lỗi hoặc dữ liệu không phù hợp | Ta tin rằng lưu vết tối thiểu và quy trình xử lý sự cố sẽ giúp nhóm nhận diện, điều tra và dừng lỗi nghiêm trọng kịp thời. Ta biết mình đúng khi 100% phiên thử có log không chứa dữ liệu nhạy cảm ngoài phạm vi và diễn tập 3/3 tình huống trước ngày 30. | 100% phiên thử có log được kiểm tra; 3/3 tình huống diễn tập xử lý đúng; ngày 30 |
| 6 | Lập bảng theo dõi chất lượng, giá trị và chi phí | Nhóm ra quyết định tiếp tục dựa trên số thay vì cảm nhận | Ta tin rằng theo dõi chất lượng, mức hữu ích, chuyển tuyến và chi phí mỗi phiên sẽ giúp nhóm dừng sớm nếu mô hình không tạo giá trị. Ta biết mình đúng khi có dữ liệu cho ≥ 100 phiên và báo cáo đủ 4 chỉ số vào ngày 30. | ≥ 100 phiên; báo cáo 4 chỉ số đầy đủ vào ngày 30 |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 3 | 4 | 0,5 | 2 | 0,2 | 0,3 | 0,1 | 1,78 | 3 | Tự làm | Bắt buộc trước thử với dữ liệu môn học; quyền dùng và rủi ro hiện chưa được xác minh nên điểm sẵn sàng thấp. |
| 2 | 4 | 4 | 0,5 | 3 | 0,2 | 0,2 | 0,2 | 1,44 | 5 | Tự làm | Chưa có bộ đề; tự xây rubric và bộ kiểm thử là điều kiện để đo việc 3, không thể mua dữ liệu chưa rõ quyền. |
| 3 | 5 | 5 | 0,5 | 2 | 0,3 | 0,2 | 0,6 | 2,73 | 1 | Tự làm | Là giá trị cốt lõi cần kiểm chứng; rủi ro bị mô hình nền thay thế ở mức vừa-cao, nên khác biệt phải nằm ở học liệu được phép dùng, dẫn nguồn và chuyển tuyến. |
| 4 | 4 | 4 | 0,5 | 2 | 0,3 | 0,2 | 0,3 | 2,13 | 2 | Tự làm | Cần luồng chuyển tuyến để giới hạn lỗi và thu phản hồi; chưa có bằng chứng vận hành nên chỉ thử quy mô nhỏ. |
| 5 | 3 | 4 | 0,5 | 2 | 0,2 | 0,2 | 0,1 | 1,71 | 4 | Tự làm | Việc nền tảng cần làm trước thử nghiệm; nhật ký và xử lý sự cố gắn với yêu cầu an toàn, không giao phó cho mô hình. |
| 6 | 3 | 3 | 0,5 | 2 | 0,2 | 0,2 | 0,3 | 1,15 | 6 | Tự làm | Chưa có số nền; thiết lập đo lường tối thiểu để kiểm tra giả thuyết và thay các ước lượng kinh tế bằng dữ liệu. |
| 7 | | | | | | | | | | | |
| 8 | | | | | | | | | | | |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc 3 đứng đầu vì tác động và độ phủ đều 5, công sức 2; dù dữ liệu và đánh giá chỉ sẵn sàng lần lượt 0,3 và 0,2, công thức vẫn giữ lại giá trị của giả thuyết thay vì loại bỏ nó. Rủi ro bị nuốt 0,6 làm giảm điểm, nên thử nghiệm phải tập trung vào dẫn nguồn từ học liệu riêng và chuyển giảng viên, không cạnh tranh bằng khả năng trả lời chung.
