# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Có | Báo cáo nhóm nội bộ (không công khai), mục 1: xác định nhóm chi phí AI, hạ tầng, lưu trữ và nhân sự kiểm duyệt; báo cáo nói chưa có số thực về chi phí/phiên, doanh thu hoặc giá trị/phiên | Dùng các nhóm chi phí và nguồn log để xác định dữ liệu cần lấy cho NV3; chưa thể tính biên thật. Mọi số đang điền ở NV3 không lấy từ báo cáo và phải giữ nhãn ước lượng cho đến khi có log/hóa đơn/thời gian đo. |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | Báo cáo nhóm nội bộ (không công khai), mục 2: tóm tắt SRS 2.0, sản phẩm Owlly · ScholarHub AI, chức năng và vai trò; báo cáo ghi rõ đây không phải phỏng vấn người dùng | Dùng chức năng/nhóm người dùng trong SRS làm đầu vào giả thuyết; nhu cầu chưa được phỏng vấn xác nhận, cần phỏng vấn sinh viên, giảng viên và cán bộ thư viện. |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | Báo cáo nhóm nội bộ (không công khai), mục 3.2–4: liệt kê phạm vi test backend, 74 test case frontend và rủi ro/kiểm soát kỹ thuật; không có kết quả benchmark độ đúng AI | Dùng làm bằng chứng về phạm vi kiểm thử kỹ thuật và danh mục rủi ro ban đầu; không dùng 74 test case để kết luận AI trả lời đúng. Bổ sung kết quả chạy, log sự cố và bằng chứng kiểm thử AI ở việc 5. |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | Báo cáo nhóm nội bộ (không công khai), mục 3.3: SRS chưa có benchmark AI, số ca đã thử, độ đúng, độ chính xác trích dẫn hay tỷ lệ lỗi nghiêm trọng | Việc 2: xây bộ benchmark có đáp án/rubric được giảng viên xác nhận; chỉ dùng kết quả đo thực tế để quyết định cổng. |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Báo cáo nhóm nội bộ (không công khai), mục 4 có rủi ro và kiểm soát kỹ thuật, nhưng xác nhận còn thiếu căn cứ pháp lý, chính sách quyền riêng tư và quy trình bản quyền học liệu | Việc 1: hoàn thiện phân loại rủi ro, quyền dùng học liệu, mục đích/thời hạn lưu dữ liệu và quy trình sự cố; kiểm soát kỹ thuật hiện có không đồng nghĩa đã xác minh tuân thủ. |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Có | Báo cáo nhóm nội bộ (không công khai), mục 5: đề xuất KPI, nguồn log có thể dùng và lịch rà soát ngày 30/60/90; chưa có baseline đo được | Dùng KPI và lịch rà soát làm khung; xác định chủ sở hữu, cách tính và baseline từ log trước khi báo cáo kết quả. |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số phiên hỏi đáp học thuật mỗi tuần được kiểm tra mẫu là đúng rubric, trích dẫn khớp học liệu đã duyệt và được người học đánh giá hữu ích (điểm ≥ 4/5; phiên/tuần).
- Chỉ số đầu vào 1: Tỷ lệ câu trả lời đạt rubric nội dung trên mẫu được giảng viên chấm (% mỗi đợt benchmark).
- Chỉ số đầu vào 2: Tỷ lệ trích dẫn đúng tài liệu, trang PDF hoặc mốc video trên mẫu được kiểm tra (% mỗi đợt benchmark).
- Chỉ số đầu vào 3: Tỷ lệ câu hỏi về bài tập/đề thi hạn chế được xử lý đúng bằng Socratic Mode thay vì đưa lời giải trực tiếp (% mỗi đợt benchmark).

> Nguồn: Báo cáo nhóm nội bộ (không công khai), mục 2–5. Đây là định nghĩa chỉ số đề xuất; báo cáo chưa có baseline, kết quả phỏng vấn hay số đo chất lượng AI.
