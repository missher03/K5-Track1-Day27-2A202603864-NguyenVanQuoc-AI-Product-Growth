# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

## Luật 1 · L1 ⏹
- NẾU: L1 (Tỷ lệ kích hoạt nhà xe) < 25%
- TRONG: 2 đợt giới thiệu liên tiếp (4 tuần)
- VÀ: tổng số nhà xe được nền tảng giới thiệu và ký kết ≥ 10 nhà xe
- THÌ: Tạm dừng nhận danh sách nhà xe mới từ nền tảng trong 2 tuần; Partner Success gọi trực tiếp và cùng kỹ thuật xử lý xong lỗi trỏ hotline cho các nhà xe đã ký nhưng chưa đạt 100 phút.
- KHÔNG THÌ: Không ký thêm nhà xe mới, không thúc nền tảng đẩy thêm lead giới thiệu và không tăng hoa hồng chia sẻ để chạy theo số lượng hợp đồng ký ảo.

## Luật 2 · L2
- NẾU: L2 (Tỷ lệ đặt vé thành công trọn vẹn qua AI) < 64%
- TRONG: 2 tuần liên tiếp
- VÀ: tổng số cuộc gọi thật có ý định đặt vé ≥ 300 cuộc gọi/tuần
- THÌ: Nghe kiểm mẫu 50 cuộc gọi đặt vé thất bại ngẫu nhiên vào sáng thứ Hai, khoanh vùng 3 nguyên nhân lỗi lớn nhất (nhận diện tên bến/giọng địa phương, sai lịch chạy, lỗi ghi mã vé sang phần mềm nền tảng) và vá luồng ngay trong tuần.
- KHÔNG THÌ: Không mở rộng bật bot sang các kịch bản phức tạp (đổi/hủy vé, trung chuyển nhiều chặng) và không hạ chuẩn xác nhận đặt vé để làm đẹp tỷ lệ hoàn thành ảo.

## Luật 3 · O2 ⏹
- NẾU: O2 (Tỷ lệ chuyển tổng đài viên) > 35%
- TRONG: 2 tuần liên tiếp
- VÀ: tổng số cuộc gọi thật vào luồng bot ≥ 300 cuộc gọi/tuần
- THÌ: Tạm tắt định tuyến tự động 100% ở khung giờ cao điểm tại các nhà xe có O2 > 35% (chỉ giữ khung giờ thấp điểm và tuyến cố định), đồng thời sửa các nhánh hội thoại gây lặp trước khi bật lại.
- KHÔNG THÌ: Cấm ẩn phím tắt gặp nhân viên tổng đài hoặc ép hành khách phải lặp lại câu hỏi nhiều vòng để hạ giả tạo tỷ lệ chuyển người.

## Luật 4 · O3 ⏹
- NẾU: O3 (Chi phí AI mỗi phút đàm thoại) > 420đ/phút
- TRONG: 2 tuần liên tiếp
- VÀ: tổng lưu lượng tính phí ≥ 2.000 phút/tuần
- THÌ: Đóng băng mở rộng thêm nhà xe lưu lượng lớn; rút gọn prompt, chuyển bước phân loại ý định sang mô hình nhẹ hơn và bật bộ nhớ đệm cho thông tin tuyến/giá cố định ngay trong tuần tới.
- KHÔNG THÌ: Tuyệt đối không kích tăng lưu lượng phút gọi hay giảm giá 1.200đ/phút để câu nhà xe khi mỗi phút chạy thêm đang đẩy lãi gộp xuống dưới 30%.

## Luật 5 · G1
- NẾU: G1 (Biên lãi gộp sau chia doanh thu) < 30%
- TRONG: 1 kỳ đối soát tháng đầy đủ (4 tuần)
- VÀ: tổng doanh thu ròng sau chia ≥ 5.000.000đ/tháng
- THÌ: Mở buổi đàm phán lại với nền tảng phần mềm về cấu trúc chia doanh thu (đề xuất chia 50% sau khi trừ chi phí AI trực tiếp hoặc phân bậc theo sản lượng) và rà soát toàn bộ nhà xe có cuộc gọi kéo dài bất thường.
- KHÔNG THÌ: Không ký thêm đối tác nền tảng mới theo điều khoản chia 50% doanh thu gộp cố định và không dùng tiền dự phòng bù lỗ biên gộp để chạy theo doanh thu ảo.

## Guardrail

- Khi đẩy O1 (số phút đàm thoại tính phí mỗi nhà xe hoạt động) hoặc L1 (tỷ lệ kích hoạt nhà xe) lên cao, O2 (tỷ lệ chuyển tổng đài viên) không được vượt 35% và O3 (chi phí AI mỗi phút) không được vượt 360đ/phút (và tuyệt đối không tăng vượt mốc hiện tại 380đ/phút); nếu vượt một trong hai mức này thì lượng phút tăng thêm không tính là tăng trưởng thành công.
