# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Nhà xe trả 1.200đ/phút đàm thoại thông qua kênh hợp tác với nền tảng phần mềm bán vé; startup và nền tảng chia đôi 50/50 doanh thu (startup thực nhận 600đ/phút).
- Ai dùng: Hai nhóm dùng cùng lúc — hành khách là người dùng cuối gọi hotline để đặt vé trực tiếp với bot AI, còn nhân viên tổng đài/điều hành nhà xe theo dõi đơn vé đặt thành công và nhận chuyển cuộc gọi khi bot không xử lý được.
- Chạm người dùng cuối: Có bên trung gian (nền tảng phần mềm bán vé giới thiệu nhà xe và nhà xe sở hữu hotline), nhưng startup chạm trực tiếp người dùng cuối qua bề mặt cuộc gọi thoại AI đặt vé và thu trực tiếp toàn bộ log hội thoại, tỷ lệ đặt vé thành công, thời lượng cuộc gọi.

## Câu chốt loại

- Loại: B2B2C
- Câu chốt: Chúng tôi là B2B2C vì tiền đến từ nhà xe thông qua cơ chế chia đôi 50% doanh thu với đối tác phân phối là nền tảng phần mềm bán vé, người dùng cuối là hành khách gọi hotline của nhà xe, và chúng tôi chạm trực tiếp được tới họ qua cuộc gọi thoại AI đặt vé cùng toàn bộ log hội thoại.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Tỷ lệ kích hoạt nhà xe (Partner activation) | Đo được hôm nay | Log đối chiếu danh sách nhà xe đã ký từ nền tảng phần mềm và log tổng đài AI (số nhà xe phát sinh ≥ 100 phút gọi thật trong 14 ngày) |
| Tỷ lệ đặt vé thành công trọn vẹn qua AI (End-to-end booking rate) | Đo được hôm nay | Log hội thoại tổng đài AI đối chiếu webhook tạo mã đặt vé trên phần mềm nhà xe |
| Tỷ lệ chuyển tổng đài viên (Human handoff rate) | Đo được hôm nay | Log định tuyến SIP / tổng đài AI ghi nhận sự kiện chuyển máy sang nhân viên nhà xe |
| Số phút đàm thoại tính phí trung bình mỗi nhà xe hoạt động | Đo được hôm nay | Báo cáo cước cuộc gọi (CDR) của hệ thống tổng đài theo từng mã nhà xe |
| Chi phí AI mỗi phút đàm thoại (AI cost per minute) | Đo được hôm nay | Khối 1 (380đ/phút) và hoá đơn hằng tuần của các nhà cung cấp STT, LLM, TTS, SIP chia cho tổng phút tính phí |
| Biên lãi gộp sau chia doanh thu (Gross margin after revenue share) | Đo được hôm nay | Khối 1 (1.200đ/phút, chia 50% nền tảng, chi phí AI 380đ/phút) và bảng đối soát doanh thu tháng với nền tảng |
| Tỷ lệ duy trì nhà xe sau 30 ngày (Partner 30-day retention) | Chưa đo được, làm được trong 2 tuần | Cần gom cohort nhà xe theo tháng kích hoạt và chạy đủ ít nhất 2 kỳ đối soát liên tiếp trên báo cáo CDR |
| Thời gian đưa nhà xe lên live (Partner time-to-live) | Chưa đo được, làm được trong 2 tuần | Cần gắn mốc timestamp từ lúc nền tảng gửi lead/ký biên bản đến khi nhà xe trỏ xong hotline thật trong CRM nội bộ |
| Tỷ lệ hành khách quay lại đặt vé qua bot (End-user repeat booking rate) | Chưa đo được, làm được trong 2 tuần | Cần chuẩn hoá mã định danh số điện thoại gọi đến (đã băm ẩn danh) trên log tổng đài trong 60 ngày |
| Lý do hành khách gác máy giữa chừng (ngại nói chuyện với AI so với hết vé/đổi ý) | Chưa biết cách đo | Cuộc gọi hotline kết thúc đột ngột không để lại khảo sát sau gọi; nghe log âm thanh chỉ biết thời điểm cúp máy, không tách chắc được nguyên nhân tâm lý khách hàng |
