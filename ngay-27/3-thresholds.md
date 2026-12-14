# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Tỷ lệ kích hoạt nhà xe (Partner activation) | ≥ 40% | 25% – 39,9% | < 25% | NGÀNH: Channel Partner Activation Benchmark (PartnerStack, trung vị 20–30%, khoẻ ≥ 30–40%) · kiểm tra 14/12/2026 | Vì tích hợp phần mềm với nền tảng đã làm xong (Khối 1), tỷ lệ kích hoạt phải đạt mức khoẻ ≥ 40%; tụt dưới 25% chứng tỏ nhà xe gặp nghẽn hoặc không tin bot nên ký thêm đối tác chỉ tạo danh sách chết. |
| L2 | Tỷ lệ đặt vé thành công trọn vẹn qua AI | ≥ 79% | 64% – 78,9% | < 64% | TỰ TÍNH: xem phép tính L2 | Dưới 64% thì chi phí AI 380đ/phút vượt quá doanh thu hiệu dụng của các cuộc gọi đặt vé thành công, còn đạt ≥ 79% mới tạo đệm biên hiệu dụng tối thiểu 20%. |
| O1 | Số phút đàm thoại tính phí mỗi nhà xe hoạt động | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 11/01/2027 | Khối 1 không có quy mô lưu lượng cuộc gọi theo cỡ nhà xe và chưa có benchmark cho hotline nhà xe Việt Nam, cần đo 2 chu kỳ 2 tuần để dựng mốc thực tế. |
| O2 | Tỷ lệ chuyển tổng đài viên (Human handoff rate) | ≤ 21% | 21,1% – 35% | > 35% | TỰ TÍNH: xem phép tính O2 | Vượt 35% thì phần phút xử lý thất bại đẩy doanh thu ròng hiệu dụng sát điểm hòa vốn chi phí AI 380đ/phút và buộc nhà xe vẫn phải giữ nguyên nhân sự trực tổng đài. |
| O3 | Chi phí AI mỗi phút đàm thoại | ≤ 360đ/phút | 361 – 420đ/phút | > 420đ/phút | TỰ TÍNH: xem phép tính O3 | Sau khi chia 50% doanh thu cho nền tảng còn 600đ/phút, chi phí AI vượt 360đ/phút sẽ kéo lãi gộp dưới mục tiêu 40% và vượt 420đ/phút sẽ làm lãi gộp tụt dưới 30%. |
| G1 | Biên lãi gộp sau chia doanh thu | ≥ 40% | 30% – 39,9% | < 30% | TỰ TÍNH: xem phép tính G1 | Mức ≥ 40% là mục tiêu bắt buộc của công ty trong Khối 1, còn dưới 30% (< 180đ/phút) sẽ không đủ biên lợi nhuận để gánh chi phí vận hành và chăm sóc đối tác. |
| G2 | Tỷ lệ duy trì nhà xe sau 30 ngày | ≥ 94% | 85% – 93,9% | < 85% | NGÀNH: ChartMogul SMB Monthly Logo Retention Benchmark (trung vị giữ chân 94–96%/tháng, churn 4–6%) · kiểm tra 14/12/2026 | Theo benchmark SMB của ChartMogul, mức giữ chân ≥ 94%/tháng mới giữ được tăng trưởng bền vững; dưới 85%/tháng nghĩa là chỉ sau hơn 4 tháng sẽ mất một nửa tệp nhà xe đã kích hoạt. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### O3

- Từ Khối 1: Nhà xe trả = 1.200đ/phút; chia cho nền tảng = 50%; chi phí AI hiện tại = 380đ/phút; mục tiêu lãi gộp sau chia ≥ 40%.
- Doanh thu ròng startup giữ lại mỗi phút = 1.200 × (1 − 0,50) = 600đ/phút.
- Muốn biên lãi gộp sau chia ≥ 40% (mức Xanh): Chi phí AI tối đa = 600 × (1 − 0,40) = 360đ/phút.
- Sàn cảnh báo mất đệm vận hành khi biên lãi gộp tụt dưới 30% (mức Đỏ): Chi phí AI giới hạn = 600 × (1 − 0,30) = 420đ/phút.
- Kết luận: Xanh ≤ 360đ/phút · Vàng 361–420đ/phút · Đỏ > 420đ/phút (mức hiện tại 380đ/phút ở Khối 1 đang nằm vùng Vàng, cần giảm ít nhất 20đ/phút để đạt mục tiêu công ty).

### G1

- Từ Khối 1: Doanh thu ròng sau chia = 1.200 × 0,50 = 600đ/phút; chi phí AI hiện tại = 380đ/phút.
- Lãi gộp mỗi phút hiện tại = 600 − 380 = 220đ/phút.
- Biên lãi gộp sau chia hiện tại = 220 ÷ 600 ≈ 36,7% (đang thấp hơn mục tiêu 40% của Khối 1).
- Mức Xanh theo mục tiêu công ty trong Khối 1 = ≥ 40% (tương đương lãi gộp ≥ 600 × 0,40 = 240đ/phút).
- Mức Đỏ đặt tại < 30% (tương đương lãi gộp < 600 × 0,30 = 180đ/phút, mất hơn 25% biên đóng góp mục tiêu).

### O2

- Từ Khối 1: Doanh thu ròng = 600đ/phút; chi phí AI trực tiếp = 380đ/phút.
- Khi cuộc gọi phải chuyển tổng đài viên (tỷ lệ chuyển là h), phần phút xử lý thất bại vẫn đốt chi phí AI nhưng không tạo ra giá trị tự động hoá (và dễ bị nhà xe khiếu nại/tắt bot). Doanh thu ròng hiệu dụng trên phần cuộc gọi bot tự xử lý được = 600 × (1 − h).
- Điểm hòa vốn chi phí AI (doanh thu ròng hiệu dụng = 380đ/phút): 1 − h_max = 380 ÷ 600 ≈ 63,3% ⇒ h_max = 1 − 0,633 = 36,7%. Đặt mức Đỏ sớm ở > 35% để can thiệp trước điểm hòa vốn.
- Để duy trì đệm biên hiệu dụng tối thiểu 20% ở mức chi phí AI 380đ/phút: doanh thu ròng hiệu dụng cần ≥ 380 ÷ (1 − 0,20) = 475đ/phút ⇒ 1 − h_xanh = 475 ÷ 600 ≈ 79,2% ⇒ h_xanh ≈ 20,8% (làm tròn chặt ≤ 21%).
- Kết luận: Xanh ≤ 21% · Vàng 21,1%–35% · Đỏ > 35%.

### L2

- Từ Khối 1: Doanh thu ròng = 600đ/phút; chi phí AI trực tiếp = 380đ/phút.
- Để giá trị doanh thu ròng từ các cuộc gọi đặt vé thành công trọn vẹn bù đủ chi phí AI bỏ ra cho toàn bộ cuộc gọi vào bot: Tỷ lệ đặt vé thành công tối thiểu (hòa vốn) = 380 ÷ 600 ≈ 63,3% ⇒ đặt mức Đỏ < 64%.
- Để đạt đệm biên hiệu dụng tối thiểu 20% trên các cuộc gọi đặt vé thành công trọn vẹn: doanh thu ròng hiệu dụng cần ≥ 380 ÷ (1 − 0,20) = 475đ/phút ⇒ Tỷ lệ đặt vé thành công mục tiêu = 475 ÷ 600 ≈ 79,2% ⇒ đặt mức Xanh ≥ 79%.
- Kết luận: Xanh ≥ 79% · Vàng 64%–78,9% · Đỏ < 64%.
