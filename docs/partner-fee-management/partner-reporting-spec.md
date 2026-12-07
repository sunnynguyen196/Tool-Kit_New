---
type: feature-spec
feature: partner-reporting
status: draft
updated: 2026-12-07
links:
  - preview: docs/partner-fee-management/html-wireframe/partner-reporting-preview.html
  - related: docs/partner-fee-management/srs/partner-fee-management-screens.md
---

# Báo cáo thống kê ĐVCNTT và đối tác

## 1. Phạm vi và điều hướng

Thêm module **Báo cáo & Đối soát** với menu trái:

- Báo cáo ĐVCNTT
- Báo cáo đối tác
  - CTT
  - QRGW

Đặc tả chi tiết trong tài liệu này tập trung vào báo cáo đối tác CTT và QRGW. Báo cáo ĐVCNTT là mục điều hướng; yêu cầu trường dữ liệu và nghiệp vụ của mục này chưa được cung cấp.

## 2. Báo cáo đối tác QRGW

| Trường lọc | Kiểu / lựa chọn |
|---|---|
| Loại báo cáo | Phí xử lý giao dịch; Phí thanh toán |
| Mã đối tác | Nhập / tra cứu mã đối tác |
| Loại giao dịch | Tất cả; Thanh toán; Hoàn trả |
| Thời gian tính phí | Từ ngày – Đến ngày |

## 3. Báo cáo đối tác CTT

CTT dùng chung bộ lọc với QRGW và bổ sung **Phương thức thanh toán** với các lựa chọn Tất cả, Thẻ quốc tế, Thẻ nội địa và Tài khoản ngân hàng.

## 4. Xuất báo cáo

Người dùng chọn CTT hoặc QRGW từ menu trái và thiết lập bộ lọc. Màn hình có hai nút **Xóa bộ lọc** và **Xuất báo cáo**, không hiển thị bảng kết quả bên dưới.

- **Xóa bộ lọc** đưa các danh sách chọn về mặc định và xóa mã đối tác cùng khoảng ngày.
- **Xuất báo cáo** kiểm tra khoảng ngày và dữ liệu khớp bộ lọc. Khi có dữ liệu, người dùng chọn **Excel (.xlsx)** hoặc **PDF (.pdf)** để tải file. Preview hiển thị thông báo khi thiếu ngày, thứ tự ngày sai hoặc không có dữ liệu giả lập phù hợp.

Các cột xuất QRGW theo thứ tự **STT, Mã đối tác, Tên đối tác, Tên loại phí, Loại giao dịch, Kỳ tính phí, Thời gian tính phí, Số lượng, Giá trị giao dịch, Tổng phí**. CTT bổ sung **Phương thức thanh toán** sau **Loại giao dịch**. Chỉ khi bộ lọc phương thức thanh toán là **Thẻ quốc tế**, file CTT có thêm cột **Thương hiệu thẻ** ngay sau **Phương thức thanh toán**.

Số lượng là số giao dịch trong kỳ. Giá trị giao dịch và Tổng phí lần lượt là tổng giá trị và tổng phí tương ứng trong kỳ. File giữ kỳ **Ngày** hoặc **Tháng** cùng khoảng thời gian tính phí. Đơn vị tiền tệ trong mẫu là VND. Kỳ tính phí là thông tin trong tệp xuất theo dữ liệu báo cáo.

## 5. Preview và file mẫu

Mở [preview báo cáo đối tác](html-wireframe/partner-reporting-preview.html), chọn CTT hoặc QRGW ở menu trái rồi bấm **Xuất báo cáo**. Preview có dữ liệu giả lập tháng 11/2026 và ngày 15/11/2026. Bản preview này vẫn hiển thị trường Kỳ tính phí do được tạo trước khi cập nhật bộ lọc. Dữ liệu CTT mẫu chỉ có giao dịch thẻ quốc tế.

- [Excel tổng hợp 12 trường hợp](html-wireframe/partner-reporting-samples/bao-cao-doi-tac-mau.xlsx)
- [PDF tổng hợp 12 trường hợp](html-wireframe/partner-reporting-samples/bao-cao-doi-tac-mau.pdf)
