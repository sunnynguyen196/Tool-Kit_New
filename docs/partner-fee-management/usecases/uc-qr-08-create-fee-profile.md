# QR-UC08 — Thêm mới CHP trả đối tác QRGW

[Xem đặc tả trong SRS](../srs/SRS-Partner-Fee-QRGW.md#qr-uc08) · [Xử lý thông tin hồ sơ CHP (QR-UC05)](uc-qr-05-process-fee-profile.md)

## 2.9.1 Use case

| Mục | Nội dung đặc tả chi tiết |
|---|---|
| **Use Case** | **Thêm mới cấu hình phí đối tác Cổng QRGW VietQR** |
| **ID** | **QR-UC08** |
| **Description** | Cho phép Maker tạo mới biểu phí đối tác cho kênh QRGW (VietQR); hỗ trợ phân tách cấu hình giữa Thu hộ (Pay-In) và Chi hộ (Pay-Out); hỗ trợ QR Tĩnh và QR Động; cấu hình phí riêng biệt cho giao dịch Thanh toán (% có Min/Max) và Hoàn trả (Phí cố định theo GD); hỗ trợ Lưu nháp (`DRAFT`) hoặc Lưu mới (`NEW`). |
| **Actor** | Maker QRGW |
| **Trigger** | Maker bấm button **[+ Thêm mới]** khi đang ở phân hệ Phí đối tác QRGW. |
| **Pre-Condition** | Đăng nhập tài khoản Maker; Master Data đối tác ngân hàng QRGW đã sẵn sàng. |
| **Post-Condition** | Bản ghi cấu hình phí QRGW được lưu vào CSDL với trạng thái `DRAFT` hoặc `NEW`. |
| **Basic flow** | 1. Người dùng vào menu **[Quản lý cấu hình phí] > [Phí trả đối tác] > [Phí đối tác QRGW]** ở thanh menu bên trái.<br>2. Hệ thống hiển thị màn hình danh sách cấu hình phí QRGW.<br>3. Người dùng chọn **[Thêm mới]**.<br>4. Hệ thống hiển thị màn hình thêm mới cấu hình phí QRGW.<br>5. Maker chọn loại phí, nhập thông tin cấu hình và chọn Lưu mới.<br>6. Hệ thống kiểm tra dữ liệu và lưu cấu hình ở trạng thái NEW. |
| **Alternative flow** | Maker chọn Lưu nháp. Hệ thống lưu cấu hình ở trạng thái DRAFT. |
| **Exception flow** | Khi dữ liệu Lưu mới vi phạm quy tắc kiểm tra, hệ thống hiển thị lỗi để Maker điều chỉnh. Cấu hình chưa chuyển sang NEW. |
| **Business Rules** | Xem mục 2.9.3 Yêu cầu nghiệp vụ chung và mục 2.9.4 Bảng mã lỗi. |
| **Non-functional requirement** | Validate form tức thì; Lưu bản ghi mới $< 1.0$ giây. |

## 2.9.2 Giao diện thêm mới

#### Màn hình Wireframe liên kết

- **QR-UC08-WF01** — [Phí xử lý giao dịch — áp dụng chung, một bậc](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4116-18663)
- **QR-UC08-WF02** — [Phí xử lý giao dịch — riêng theo loại giao dịch, bậc thang](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4116-18825)
- **QR-UC08-WF03** — [Phí xử lý giao dịch — riêng theo loại giao dịch, một bậc](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4389-11325)
- **QR-UC08-WF04** — [Phí thanh toán — áp dụng chung, một bậc](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4116-19078)
- **QR-UC08-WF05** — [Phí thanh toán — áp dụng chung, bậc thang](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4390-11790)
- **QR-UC08-WF06** — [Phí thanh toán — riêng theo loại giao dịch, một bậc](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4116-19262)
- **QR-UC08-WF07** — [Phí thanh toán — riêng theo loại giao dịch, bậc thang](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4390-12055)
- **QR-UC08-WF08** — [Popup Tính thử phí thanh toán — một mức](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4140-3754)
- **QR-UC08-WF09** — [Popup Tính thử phí thanh toán — nhiều mức](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4140-3844)

#### Bảng Đặc tả Từ điển Trường Dữ liệu (Screen Data Dictionary)

Quy ước **M** là bắt buộc, **O** là tùy chọn và **C** là có điều kiện. Với trường nhập, cột M/O/C áp dụng khi Maker chọn **Tạo mới +**.

| Component Name | Data Type | Validation rules (M/O/C) | Editable (Y/N) | Other Validation | Action rules |
|---|---|:---:|:---:|---|---|
| **TAB LOẠI PHÍ** | Tab Group | M | Y | Chọn một tab | Chuyển giữa **Phí xử lý giao dịch** và **Phí thanh toán**. Mỗi tab hiển thị form của loại phí tương ứng. |
| **KHỐI THÔNG TIN CẤU HÌNH** | Container | M | N | Chỉ đọc | Phân hệ theo menu QRGW. Khối không có trường Nguồn dữ liệu. |
| **Đối tác / Ngân hàng hưởng phí** | Dropdown list | M | Y | Chọn từ danh mục của phân hệ | Chọn đối tác hưởng phí cho cấu hình. |
| **Cổng / Kênh kết nối thanh toán** | Dropdown list | C | Y | Bắt buộc tại biến thể Phí thanh toán có trường này | Chọn cổng hoặc kênh kết nối thanh toán. Mẫu Phí xử lý giao dịch áp dụng chung không có trường này. |
| **Loại dịch vụ QRGW** | Dropdown list | M | Y | Chọn một giá trị | Chọn Thu hộ QR (Pay-In) hoặc Chi hộ QR (Pay-Out). |
| **Loại QR** | Dropdown list | M | Y | Chọn một giá trị | Chọn QR tĩnh hoặc QR động. |
| **Kỳ trả phí** | Dropdown list | M | Y | Chọn một giá trị | Chọn kỳ trả phí. Mẫu đang hiển thị Theo tháng. |
| **Thời gian áp dụng phí** | Date Picker | M | Y | Ngày áp dụng hợp lệ theo mục 2.9.3 | Chọn ngày áp dụng trên form. Kiểm tra giới hạn ngày theo dữ liệu của biến thể. |
| **Trạng thái giao dịch** | Dropdown list | M | Y | Chọn trong danh mục của form | Xác định nhóm trạng thái giao dịch được tính phí. |
| **Đơn vị tiền tệ** | Dropdown list | M | Y | Chọn trong danh mục của form | Hiển thị VND trong các mẫu được đối chiếu. |
| **Thuế VAT** | Numeric Input | M | Y | Dữ liệu phần trăm | Mẫu thể hiện 8%. Dùng mức VAT cấu hình khi tính thử. |
| **Mô tả cấu hình** | Textbox | O | Y | Văn bản | Nhập mô tả cấu hình. |
| **KHỐI CẤU HÌNH BIỂU PHÍ** | Container | M | N | Chỉ đọc | Hiển thị biểu phí theo tab loại phí đang chọn. |
| **Cách áp dụng phí theo loại giao dịch** | Radio Group | M | Y | Các lựa chọn loại trừ nhau | Chọn áp dụng chung hoặc cấu hình riêng. Khi cấu hình riêng, hiển thị khối tương ứng với từng loại giao dịch. |
| **Loại giao dịch** | Dropdown list | C | Y | Bắt buộc trên biến thể hiển thị trường | Chọn loại giao dịch để hiển thị khối cấu hình tương ứng. |
| **Cách tính ngày áp dụng phí Hoàn trả** | Dropdown list | C | Y | Khi cấu hình giao dịch Hoàn trả | Chọn Ngày phát sinh giao dịch gốc hoặc Ngày giao dịch hoàn trả. |
| **Hình thức thu phí** | Dropdown list | C | Y | Theo loại phí và biến thể | Chọn một bậc hoặc bậc thang khi form hỗ trợ. Với một bậc, giữ bố cục ba ô. Với bậc thang, mỗi hàng gồm nhãn bậc, hai mốc giá trị, cụm mức phí và nút thêm/xóa ở cuối hàng. |
| **Tỷ lệ phí** | Numeric Input | C | Y | Áp dụng với phí theo tỷ lệ (%) | Nhập tỷ lệ phí cho khối hoặc bậc đang cấu hình. |
| **Mức phí tối thiểu (Min)** | Numeric Input | C | Y | Khi áp dụng Min/Max. Min ≥ 0 và Min ≤ Max | Nhập mức sàn. Với phí cố định, ô hiển thị Không áp dụng và không nhận dữ liệu. |
| **Mức phí tối đa (Max)** | Numeric Input | C | Y | Khi áp dụng Min/Max. Max ≥ Min | Nhập mức trần. Với phí cố định, ô hiển thị Không áp dụng và không nhận dữ liệu. |
| **Mức phí cố định** | Numeric Input | C | Y | Khi chọn hình thức phí cố định | Nhập mức tiền phí của cấu hình hoặc bậc tương ứng. |
| **Khoảng giá trị của bậc** | Numeric Input (Từ / Đến) | C | Y | Chỉ hiển thị với bậc thang | Nhập hai mốc cho từng bậc theo tiêu chí tính phí đang chọn. |
| **Nút [Thêm bậc] / [Xóa bậc]** | Button | C | Y | Chỉ hiển thị với bậc thang | Thêm hàng khai báo bậc hoặc xóa bậc tương ứng trên form. |
| **CỤM NÚT TÁC VỤ CHÂN TRANG** | Button Group | M | Y | Theo trạng thái form | Hiển thị Hủy, Tính thử, Lưu nháp và Tạo mới + trên mẫu đối chiếu. |
| **Nút [Hủy]** | Button | O | Y | Click | Mở popup xác nhận hủy thêm mới. Khi xác nhận, quay về danh sách. |
| **Nút [Tính thử]** | Button | O | Y | Click | Mở popup tính thử theo cấu hình một mức hoặc nhiều mức. |
| **Nút [Lưu nháp]** | Button | O | Y | Click | Mở popup xác nhận lưu nháp. Khi lưu thành công, cấu hình ở trạng thái DRAFT. Xem mục 2.9.3. |
| **Nút [Tạo mới +]** | Button | O | Y | Kiểm tra trường bắt buộc và quy tắc tại mục 2.9.3 | Lưu cấu hình ở trạng thái NEW nếu dữ liệu hợp lệ. Nếu có lỗi, hiển thị theo mục 2.9.4. |

#### Bảng đặc tả popup Tính thử phí

| Component Name | Data Type | Validation rules (M/O/C) | Editable (Y/N) | Other Validation | Action rules |
|---|---|:---:|:---:|---|---|
| **KHỐI THÔNG TIN CẤU HÌNH** | Container | M | N | Theo biểu phí đang tính thử | Hiển thị các thông tin cấu hình dùng trong phép tính, gồm hình thức thu phí, VAT và đơn vị tiền tệ theo mẫu popup. |
| **Giá trị giao dịch** | Numeric Input | C | Y | Số nguyên dương. Áp dụng khi mô phỏng theo giá trị giao dịch. | Nhập giá trị giả định để tính phí. |
| **Số lượng giao dịch** | Numeric Input | C | Y | Áp dụng khi mô phỏng theo số lượng giao dịch. | Nhập số lượng giả định theo hình thức thu phí. |
| **Nút [Tính thử]** | Button | O | Y | Kiểm tra dữ liệu mô phỏng theo hình thức đã chọn | Tính theo mức phí hoặc bậc thang, VAT và Min/Max khi áp dụng. |
| **Phí phải trả** | Label | C | N | Chỉ đọc | Hiển thị số phí mô phỏng sau khi tính thành công. |
| **Nút [Đóng]** | Button | O | Y | Click | Đóng popup và quay về form thêm mới. |

## 2.9.3 Yêu cầu nghiệp vụ chung

- **Lưu cấu hình.** Lưu nháp tạo bản ghi DRAFT. Tạo mới kiểm tra các trường bắt buộc theo biến thể đang chọn và tạo bản ghi NEW nếu hợp lệ. Hai thao tác lưu chưa tạo yêu cầu phê duyệt. Maker gửi duyệt theo UC05.
- **Hiệu lực và kiểm tra dữ liệu.** Ngày bắt đầu phải nhỏ hơn hoặc bằng ngày kết thúc và ngày áp dụng khi tạo mới không được nằm trong quá khứ. Với phí tỷ lệ có Min và Max, kiểm tra Min không âm và không vượt Max.
- **Kiểm tra trùng hiệu lực.** Áp dụng mã lỗi trùng hiệu lực trong bảng lỗi chung. Khóa đối chiếu và nội dung thông báo riêng cho QRGW chưa được xác định trong nguồn hiện tại.
- **Phí Hoàn trả cố định.** Khi hình thức thu phí là cố định, Maker nhập mức phí cố định và tỷ lệ phần trăm không bắt buộc.

#### Chi tiết xử lý thêm mới

1. Bấm [+ Thêm mới] $\rightarrow$ Mở form Thêm mới cấu hình phí QRGW.
2. Phân hệ cố định theo menu: `QRGW`; không hiển thị trường Nguồn dữ liệu. Maker chọn Đối tác/Ngân hàng hưởng phí (BIDV QRGW, Napas...), Kỳ trả phí (Theo tháng/quý), Thời gian áp dụng phí, Thuế VAT (8%), Mô tả.
3. Chọn Loại dịch vụ QRGW: `Thu hộ QR (Pay-In)` hoặc `Chi hộ QR (Pay-Out)`.
4. Chọn Loại QR: `QR tĩnh` hoặc `QR động`.
5. Cấu hình chi tiết biểu phí từng loại giao dịch:
   - *Giao dịch Thanh toán*: Chọn hình thức *Theo GTGD (% Tỷ lệ có Min/Max)*, nhập Tỷ lệ % (vd: 0.65%), Mức phí tối thiểu Min (vd: 1.500đ), Mức phí tối đa Max (vd: 30.000đ).
   - *Giao dịch Hoàn trả*: Chọn Cách tính ngày áp dụng phí trên giao dịch (*Ngày phát sinh giao dịch gốc* hoặc *Ngày giao dịch hoàn trả*), chọn Hình thức thu phí *1 bậc phí (Cố định theo GD)*, nhập Mức phí cố định (vd: 1.000đ).
6. Bấm **[Lưu nháp]** (lưu `DRAFT`) hoặc **[Tạo mới +]** (validate đủ 100% trường (*) $\rightarrow$ lưu `NEW`).

* **QR-UC05-CREATE-BR01.1**: Ràng buộc biểu phí giao dịch Thanh toán: Mức phí tối thiểu (Min) phải $\le$ Mức phí tối đa (Max).
* **QR-UC05-CREATE-BR01.2**: Đối với phí Hoàn trả QRGW: Nếu cấu hình theo phí cố định thì không bắt buộc nhập tỷ lệ %.

## 2.9.4 Bảng mã lỗi

| Mã lỗi | Lỗi | Điều kiện | Vị trí hiển thị | Thông báo và hướng xử lý |
|---|---|---|---|---|
| **E-partner-fee-management-001** | Thiếu trường bắt buộc | Maker bấm [Tạo mới +] nhưng bỏ trống các trường đánh dấu sao đỏ (*) như Đối tác, Kỳ trả phí, Ngày áp dụng. | Viền đỏ ô nhập lỗi, hiển thị inline text | *“Vui lòng nhập đầy đủ các thông tin bắt buộc (*)”* — Focus con trỏ chuột vào trường lỗi đầu tiên. |
| **E-partner-fee-management-002** | Min lớn hơn Max | Maker nhập Mức phí tối thiểu > Mức phí tối đa tại cấu hình phí thanh toán. | Viền đỏ ô Mức phí tối đa | *“Mức phí tối đa phải lớn hơn hoặc bằng mức phí tối thiểu. Vui lòng kiểm tra lại!”* |
| **E-partner-fee-management-003** | Trùng lặp cấu hình hiệu lực | Trùng phạm vi và thời gian hiệu lực. Điều kiện đối chiếu riêng QRGW cần xác nhận. | Modal Warning cảnh báo xung đột | Hiển thị cảnh báo xung đột. Câu thông báo riêng QRGW cần xác nhận. |
| **E-partner-fee-management-004** | Ngày áp dụng không hợp lệ | Maker chọn `Thời gian áp dụng từ` lớn hơn `Thời gian áp dụng đến`, hoặc chọn ngày áp dụng trong quá khứ khi tạo mới. | Viền đỏ ô chọn ngày | *“Thời gian áp dụng từ ngày phải nhỏ hơn hoặc bằng đến ngày và không được nằm trong quá khứ.”* |

