---
type: feature-spec
feature: partner-reporting
status: draft
updated: 2026-12-02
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

### 2.1 Bộ lọc

| Trường | Kiểu / lựa chọn |
|---|---|
| Loại báo cáo | Phí xử lý giao dịch; Phí thanh toán |
| Mã đối tác | Nhập / tra cứu mã đối tác |
| Kỳ tính phí | Tháng; Ngày |
| Loại giao dịch | Tất cả; Thanh toán; Hoàn trả |
| Thời gian tính phí | Từ ngày – Đến ngày |

### 2.2 Bảng kết quả

Các cột: **STT, Mã đối tác, Tên đối tác, Tên loại phí, Loại giao dịch, Kỳ tính phí, Thời gian tính phí, Số lượng, Giá trị giao dịch, Tổng phí, Thao tác**.

Số lượng là số giao dịch trong kỳ; Giá trị giao dịch là tổng giá trị giao dịch trong kỳ; Tổng phí là tổng phí tương ứng.

## 3. Báo cáo đối tác CTT

CTT dùng cùng luồng tìm kiếm, kết quả và xem chi tiết như QRGW, bổ sung:

### 3.1 Bộ lọc bổ sung

| Trường | Kiểu / lựa chọn |
|---|---|
| Phương thức thanh toán | Tất cả; Thẻ quốc tế; Thẻ nội địa; Tài khoản ngân hàng |

### 3.2 Bảng kết quả bổ sung

Thêm cột **Phương thức thanh toán**. Khi phương thức thanh toán được lọc là **Thẻ quốc tế**, hiển thị thêm cột **Thương hiệu thẻ** (ví dụ: Visa, MasterCard, JCB). Với phương thức khác, không hiển thị cột Thương hiệu thẻ.

Các cột chung và quy tắc tính Số lượng, Giá trị giao dịch, Tổng phí được kế thừa từ báo cáo QRGW.

## 4. Thao tác xem chi tiết

Mỗi dòng kết quả có menu **⋮ Thao tác** với action **Xem chi tiết**. Chọn action mở màn báo cáo thống kê dạng chứng từ/bảng, theo định dạng mẫu được cung cấp. Nội dung chi tiết lấy theo dòng báo cáo đã chọn và bao gồm:

- Mã đối tác, Tên đối tác
- Loại báo cáo / Tên loại phí, Loại giao dịch
- Kỳ tính phí, Thời gian tính phí (Từ ngày – Đến ngày)
- Số lượng, Giá trị giao dịch, Tổng phí
- Riêng CTT: Phương thức thanh toán; nếu là Thẻ quốc tế thì có Thương hiệu thẻ

Màn chi tiết có nút **Đóng** để quay về bảng kết quả. Số liệu mẫu trong bản preview chỉ phục vụ minh họa giao diện.

## 5. Bản xem trước

Mở [preview báo cáo đối tác](html-wireframe/partner-reporting-preview.html). Chuyển tab CTT/QRGW, tìm kiếm, mở menu ba chấm và chọn **Xem chi tiết** để xem luồng báo cáo.
