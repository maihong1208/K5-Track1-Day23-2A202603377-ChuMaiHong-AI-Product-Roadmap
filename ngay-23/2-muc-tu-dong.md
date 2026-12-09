# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Soạn nháp học từng bước dựa trên học liệu môn; nêu nguồn và báo khi thiếu căn cứ; chỉ chạy trong môi trường nội bộ | Giảng viên tự viết/chỉnh câu trả lời cuối; không gửi đầu ra AI thẳng cho sinh viên | Không cần: điểm xuất phát | Chỉ học liệu được phép dùng; tắt dữ liệu nhận dạng; lưu log tối thiểu; thông báo rõ đang dùng AI; giảng viên được quyền dừng | 100% | Giảng viên phụ trách môn |
| Mức 1 · Hỗ trợ có duyệt | Tạo câu trả lời cho nhóm câu hỏi đã có đáp án/rubric trong hàng chờ; tự chuyển câu thiếu nguồn | Giảng viên đọc từng câu do AI tạo, duyệt hoặc sửa trước khi gửi cho sinh viên; tự xử lý ca chuyển lên | Đúng theo rubric ≥ 95% trên ≥ 500 ca; 0 lỗi nghiêm trọng trên ≥ 300 ca; giảng viên phụ trách xác nhận bộ đề và kết quả | Học liệu có quyền dùng và chủ sở hữu; bộ đề/rubric; log và hàng chờ; rà soát riêng tư/rủi ro; giảng viên được đào tạo và có quyền dừng | 100% | Giảng viên phụ trách môn |
| Mức 2 · Tự động một phần | Gửi tự động gợi ý rủi ro thấp có trích dẫn; chuyển người mọi câu ngoài phạm vi, thiếu nguồn hoặc độ tin cậy thấp | Giảng viên xử lý ca chuyển lên và kiểm tra ngẫu nhiên; đội theo dõi lỗi, phản hồi và có thể lùi về Mức 1 | Đúng theo rubric ≥ 97% trên ≥ 500 ca mới; 0 lỗi nghiêm trọng trên ≥ 1.000 ca; hữu ích ≥ 80% trên ≥ 200 phiên; hội đồng môn xác nhận | Bộ đề kiểm thử tách khỏi dữ liệu phát triển; định tuyến và ngưỡng từ chối; giám sát/log; thông báo và quy trình khiếu nại; phân công trực ca | 10% | Giảng viên phụ trách và chủ sản phẩm |
| Mức 3 · Tự động có giám sát | Tự xử lý các câu hỏi học tập thường gặp trong phạm vi môn, luôn dẫn nguồn và từ chối/chuyển tuyến khi không chắc | Giảng viên xem bảng giám sát, xử lý ngoại lệ; kiểm tra mẫu định kỳ và có nút dừng | Đúng theo rubric ≥ 98% trên ≥ 1.000 ca độc lập; 0 lỗi nghiêm trọng trên ≥ 1.000 ca; hữu ích ≥ 85% trên ≥ 500 phiên; hội đồng môn ký xác nhận | Kiểm soát phiên bản học liệu/mô hình; giám sát sự cố; kiểm toán truy cập; đánh giá quyền dữ liệu; người trực và diễn tập lùi mức | 5% | Hội đồng môn và chủ sản phẩm |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 160 đồng
- Chi phí hạ tầng, công cụ khác mỗi việc: 40 đồng
- Số phút mỗi lần duyệt: 1,5 phút
- Chi phí một giờ của người duyệt: 120.000 đồng
- Doanh thu hoặc giá trị mỗi việc: 5.000 đồng
- Nguồn các số trên: Ước lượng để minh họa, không lấy từ CS9 (workspace không có CS9). Giả định một phiên tiết kiệm 2,5 phút của giảng viên × 120.000 đồng/giờ = 5.000 đồng; mô hình 160 đồng và hạ tầng 40 đồng/phiên là giả định cần thay bằng báo giá/đo thực tế. Không dùng làm căn cứ đầu tư trước khi xác minh.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 3.200 | 36% |
| Mức 1 | 100% | 3.200 | 36% |
| Mức 2 | 10% | 500 | 90% |
| Mức 3 | 5% | 350 | 93% |

- Kết luận từ bảng C: Theo giả định trên, biên mục tiêu tối thiểu 60% chỉ đạt từ Mức 2. Mức 0–1 có người duyệt 100% nên biên 36%, chỉ dùng ngắn để thử có kiểm soát; Mức 2 là đích sau khi qua cổng chất lượng, an toàn và mức hữu ích, không phải cam kết tự động hóa trước cổng. Các giả định kinh tế phải được thay bằng CS9/chi phí thực tế trước quyết định mở rộng.
