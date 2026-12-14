# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

- Sản phẩm: Tổng đài AI đặt vé qua nền tảng phần mềm nhà xe (Bài C)
- Loại: B2B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Tỷ lệ kích hoạt nhà xe · hiện 7,1% (1/14 trong 14 ngày; 5/14 trong 60 ngày) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Tỷ lệ kích hoạt nhà xe (Partner activation) | 7,1% (1÷14 nhà xe live ≤ 14 ngày; tổng 60 ngày: 5÷14 = 35,7%, độ trễ 9–75 ngày) | ≥ 40% / 25%–39,9% / < 25% | NGÀNH | O1, G2 | ĐỎ |
| BÁO SỚM | L2 | Tỷ lệ đặt vé thành công trọn vẹn qua AI | Chưa có số (Khối 2 chỉ có handoff 31%, chưa có webhook mã vé) | ≥ 79% / 64%–78,9% / < 64% | TỰ TÍNH | O2, G2 | XÁM |
| VẬN HÀNH | O1 | Số phút đàm thoại tính phí mỗi nhà xe hoạt động | 13.200 phút/nhà xe (66.000 ÷ 5; 1 nhà xe chiếm 41.000 phút = 62,1%) | chưa có mốc (TỰ ĐO đến 11/01/2027) | TỰ ĐO | G2 | XÁM |
| VẬN HÀNH | O2 | Tỷ lệ chuyển tổng đài viên (Human handoff rate) | 31% (Khối 2; 2 nhà xe phàn nàn bot nói dài) | ≤ 21% / 21,1%–35% / > 35% | TỰ TÍNH | G2 | VÀNG |
| VẬN HÀNH | O3 | Chi phí AI mỗi phút đàm thoại | 380đ/phút (Khối 1; 66.000 phút ≈ 25,08tr đ chi phí AI) | ≤ 360đ / 361–420đ / > 420đ | TỰ TÍNH | G1 | VÀNG |
| KẾT QUẢ | G1 | Biên lãi gộp sau chia doanh thu | 36,7% ((600−380)÷600; 14,52tr ÷ 39,6tr doanh thu ròng) | ≥ 40% / 30%–39,9% / < 30% | TỰ TÍNH | — | VÀNG |
| KẾT QUẢ | G2 | Tỷ lệ duy trì nhà xe sau 30 ngày | Chưa đủ cohort 2 kỳ (nhà xe 4–5 mới live ngày 58 và 75) | ≥ 94% / 85%–93,9% / < 85% | NGÀNH | — | XÁM |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 < 25% TRONG 2 đợt liên tiếp (4 tuần) VÀ ≥ 10 nhà xe được giới thiệu THÌ tạm dừng nhận danh sách nhà xe mới 2 tuần và gọi xử lý trực tiếp lỗi trỏ hotline cho các nhà xe chưa đạt 100 phút KHÔNG THÌ không ký thêm nhà xe mới, không thúc nền tảng đẩy lead và không tăng hoa hồng chia sẻ.
2. NẾU L2 < 64% TRONG 2 tuần liên tiếp VÀ ≥ 300 cuộc gọi đặt vé/tuần THÌ nghe kiểm mẫu 50 cuộc gọi lỗi sáng thứ Hai và vá 3 nguyên nhân hỏng luồng lớn nhất ngay trong tuần KHÔNG THÌ không mở rộng sang kịch bản phức tạp và không hạ chuẩn xác nhận đặt vé.
3. ⏹ NẾU O2 > 35% TRONG 2 tuần liên tiếp VÀ ≥ 300 cuộc gọi vào bot/tuần THÌ tạm tắt định tuyến 100% ở khung giờ cao điểm tại nhà xe có O2 > 35% và sửa nhánh hội thoại lặp KHÔNG THÌ cấm ẩn phím tắt gặp tổng đài viên hoặc ép hành khách nghe lặp để hạ ảo tỷ lệ chuyển người.
4. ⏹ NẾU O3 > 420đ/phút TRONG 2 tuần liên tiếp VÀ ≥ 2.000 phút/tuần THÌ đóng băng mở rộng nhà xe lưu lượng lớn, rút gọn prompt, chuyển bước phân loại sang mô hình nhẹ hơn và bật cache tuyến/giá KHÔNG THÌ tuyệt đối không kích tăng lưu lượng hay giảm cước 1.200đ/phút khi lãi gộp dưới 30%.
5. NẾU G1 < 30% TRONG 1 kỳ đối soát tháng (4 tuần) VÀ doanh thu ròng ≥ 5.000.000đ/tháng THÌ mở đàm phán lại với nền tảng về chia 50% sau chi phí AI và rà soát nhà xe có cuộc gọi dài bất thường KHÔNG THÌ không ký thêm đối tác nền tảng theo điều khoản chia 50% doanh thu gộp cố định và không bù lỗ chạy doanh thu ảo.

- GUARDRAIL: Khi đẩy O1 (phút/nhà xe) hoặc L1 (tỷ lệ kích hoạt nhà xe) lên cao, O2 (tỷ lệ chuyển tổng đài viên) không được vượt 35% và O3 (chi phí AI/phút) không được vượt 360đ/phút (và tuyệt đối không vượt mốc hiện tại 380đ/phút); vượt một trong hai mức này thì lượng phút tăng thêm không tính là tăng trưởng thành công.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 ⏹, vì theo Khối 2 trong 60 ngày đầu (> khung 4 tuần) có 14 nhà xe được giới thiệu (≥ mẫu 10) nhưng chỉ 1/14 nhà xe (L1 = 7,1% < 25%) kích hoạt trong 14 ngày (4 nhà xe còn lại mất 21–75 ngày); các chỉ số O2 (31%), O3 (380đ), G1 (36,7%) mới ở vùng VÀNG nên Luật 3, 4, 5 chưa kích hoạt.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · Kích hoạt nhà xe trong 14 ngày (Partner activation) | ≥ 40% (≥ 4/10 nhà xe đợt mới đạt ≥ 100 phút trong 14 ngày) | File đối chiếu danh sách ký từ nền tảng với log CDR tổng đài (`cdr_activation_d30.csv`) và biên bản gọi 9 nhà xe chưa bật | FIX: Chuẩn hoá checklist kỹ thuật trỏ hotline dưới 48 giờ và triển khai hỗ trợ trực tiếp 1-1 cho lô 10 nhà xe kế tiếp (chỉ dùng FIX một lần cho L1). |
| Ngày 60 | O3 · Chi phí AI mỗi phút đàm thoại | ≤ 360đ/phút (đưa biên lãi gộp sau chia đạt ≥ 40%) | Bảng đối soát hoá đơn API STT/LLM/TTS + SIP tháng 2 (`ai_billing_d60.xlsx`) chia cho tổng phút CDR tính phí | PIVOT: Đàm phán chuyển cơ chế chia 50% doanh thu gộp sang chia sau chi phí AI hoặc bán gói thuê bao cố định theo tổng đài cho nhà xe. |
| Ngày 90 | G2 · Tỷ lệ duy trì nhà xe sau 30 ngày | ≥ 85% nhà xe hoạt động tháng 2 duy trì ≥ 100 phút ở tháng 3 | Bảng cohort nhà xe tháng 2–3 xuất từ hệ thống CDR (`partner_cohort_d90.csv`) có xác nhận đối soát của nền tảng | KILL: Dừng kênh phân phối qua nền tảng phần mềm nhà xe này và chuyển toàn bộ nguồn lực kỹ thuật sang phân khúc tổng đài khác. |

- KILL CRITERIA: Đến ngày 14/03/2027 (Ngày 90), nếu tỷ lệ kích hoạt nhà xe L1 vẫn dưới 25% hoặc chi phí AI O3 vẫn trên 380đ/phút khiến biên lãi gộp sau chia dưới 36% dù đã tối ưu hội thoại ngắn gọn và đàm phán nền tảng, thì dừng toàn bộ dự án kênh hợp tác nền tảng bán vé nhà xe này.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Tỷ lệ đặt vé thành công trọn vẹn qua AI | Nối webhook trả mã đặt vé hợp lệ từ phần mềm nhà xe vào log cuộc gọi AI để tách cuộc gọi đặt vé xong khỏi cuộc gọi khách tự gác máy giữa chừng | 28/12/2026 |
| O1 · Số phút đàm thoại tính phí mỗi nhà xe hoạt động | Đã có số tháng đầu (13.200 phút/nhà xe, lệch 62,1% vào 1 nhà xe) nhưng cần đo đủ 2 chu kỳ 2 tuần phân nhóm theo cỡ nhà xe để chốt mốc Xanh / Vàng / Đỏ (TỰ ĐO) | 11/01/2027 |
| G2 · Tỷ lệ duy trì nhà xe sau 30 ngày | Gắn mã định danh cohort theo tháng kích hoạt của từng nhà xe và chờ đủ 2 kỳ đối soát CDR 30 ngày liên tiếp (nhà xe số 4 và 5 mới bật ở ngày 58 và 75) | 13/01/2027 |
