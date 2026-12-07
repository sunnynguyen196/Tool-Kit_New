# CTT-UC08 — Thêm mới CHP trả đối tác CTT

[Xem đặc tả trong SRS](../srs/SRS-Partner-Fee-CTT.md#ctt-uc08) · [Xử lý thông tin hồ sơ CHP (CTT-UC05)](uc-ctt-05-process-fee-profile.md)

## 2.9.1 Use case

| Mục | Nội dung đặc tả chi tiết |
|---|---|
| **Use Case** | **Thêm mới cấu hình phí đối tác Cổng Thanh Toán (CTT)** |
| **ID** | **CTT-UC08** |
| **Description** | Hỗ trợ Maker thiết lập mới biểu phí đối tác cho phân hệ CTT với 2 loại phí (Phí xử lý giao dịch, Phí thanh toán) và Hoàn trả Thẻ QT/Nội địa; tích hợp công cụ mô phỏng Tính thử phí 🧮; cho phép Lưu nháp (`DRAFT`) hoặc Lưu mới (`NEW`). |
| **Actor** | Maker CTT |
| **Trigger** | Maker bấm button **[+ Thêm mới]** khi đang ở phân hệ Phí đối tác CTT. |
| **Pre-Condition** | Đăng nhập tài khoản Maker; Master Data ngân hàng CTT, mã ngành MCC, thương hiệu thẻ đã sẵn sàng. |
| **Post-Condition** | Bản ghi cấu hình phí CTT được lưu vào CSDL với trạng thái `DRAFT` hoặc `NEW`. |
| **Basic flow** | 1. Người dùng vào menu **[Quản lý cấu hình phí] > [Phí trả đối tác] > [Phí đối tác CTT]** ở thanh menu bên trái.<br>2. Hệ thống hiển thị màn hình danh sách cấu hình phí CTT.<br>3. Người dùng chọn **[Thêm mới]**.<br>4. Hệ thống hiển thị màn hình thêm mới cấu hình phí CTT.<br>5. Maker chọn loại phí, nhập thông tin cấu hình và chọn Lưu mới.<br>6. Hệ thống kiểm tra dữ liệu và lưu cấu hình ở trạng thái NEW. |
| **Alternative flow** | Maker chọn Lưu nháp. Hệ thống lưu cấu hình ở trạng thái DRAFT. |
| **Exception flow** | Khi dữ liệu Lưu mới vi phạm quy tắc kiểm tra, hệ thống hiển thị lỗi để Maker điều chỉnh. Cấu hình chưa chuyển sang NEW. |
| **Business Rules** | Xem mục 2.9.3 Yêu cầu nghiệp vụ chung và mục 2.9.4 Bảng mã lỗi. |
| **Non-functional requirement** | Validate form tức thì; Simulator tính toán $< 500$ms. |

## 2.9.2 Giao diện thêm mới

#### Màn hình Wireframe liên kết

- **CTT-UC08-WF01** — [Phí xử lý giao dịch — áp dụng chung](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4241-15120)
- **CTT-UC08-WF02** — [Phí xử lý giao dịch — riêng theo Thanh toán và Hoàn trả](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4241-15346)
- **CTT-UC08-WF03** — [Phí xử lý giao dịch — Hoàn trả, một bậc](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4242-15691)
- **CTT-UC08-WF04** — [Phí xử lý giao dịch — thẻ nội địa, bậc thang](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4242-15916)
- **CTT-UC08-WF05** — [Phí thanh toán thẻ quốc tế — riêng theo giao dịch và thương hiệu](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4349-474)
- **CTT-UC08-WF06** — [Phí thanh toán thẻ quốc tế — chung theo giao dịch và thương hiệu](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4349-978)
- **CTT-UC08-WF07** — [Phí thanh toán thẻ quốc tế — chung theo giao dịch, riêng theo thương hiệu](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4349-1235)
- **CTT-UC08-WF08** — [Phí thanh toán thẻ quốc tế — riêng theo giao dịch, chung thương hiệu](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4349-1601)
- **CTT-UC08-WF09** — [Phí thanh toán thẻ nội địa — áp dụng chung](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4349-1887)
- **CTT-UC08-WF10** — [Phí thanh toán thẻ nội địa — riêng theo giao dịch](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4349-2127)
- **CTT-UC08-WF11** — [Popup Tính thử phí thanh toán — một mức](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4140-4057)
- **CTT-UC08-WF12** — [Popup Tính thử phí thanh toán — nhiều mức](https://www.figma.com/design/anzawXYrr1f4A8CSrZmZyO/ForWork?node-id=4140-4147)

#### Bảng Đặc tả Từ điển Trường Dữ liệu (Screen Data Dictionary)

Quy ước **M** là bắt buộc, **O** là tùy chọn và **C** là có điều kiện. Với trường nhập, cột M/O/C áp dụng khi Maker chọn **Tạo mới +**.

| Component Name | Data Type | Validation rules (M/O/C) | Editable (Y/N) | Other Validation | Action rules |
|---|---|:---:|:---:|---|---|
| **TAB LOẠI PHÍ** | Tab Group | M | Y | Chọn một tab | Chuyển giữa **Phí xử lý giao dịch** và **Phí thanh toán**. Mỗi tab hiển thị form của loại phí tương ứng. |
| **KHỐI THÔNG TIN CẤU HÌNH** | Container | M | N | Chỉ đọc | Phân hệ theo menu CTT. Khối không có trường Nguồn dữ liệu. |
| **Đối tác / Ngân hàng hưởng phí** | Dropdown list | M | Y | Chọn từ danh mục của phân hệ | Chọn đối tác hưởng phí cho cấu hình. |
| **Phương thức thanh toán** | Dropdown list | M | Y | Chọn một giá trị | Xác định nhóm cấu hình theo PTTT. Các biến thể đã đối chiếu gồm Thẻ quốc tế và Thẻ nội địa. |
| **Loại ngân hàng phát hành** | Dropdown list | M | Y | Chọn một giá trị | Chọn loại NHPH cho cấu hình. Mẫu thẻ quốc tế thể hiện NHPH trong nước. |
| **Cổng TGTT** | Dropdown list | C | Y | Theo biến thể phí thanh toán | Chọn cổng khi biến thể phí thanh toán yêu cầu. |
| **Merchant Category Code (MCC)** | Dual Listbox | C | Y | Chọn ít nhất một mã khi tạo Phí xử lý giao dịch CTT | Chuyển mã giữa danh sách khả dụng và danh sách đã chọn. Khối MCC cũng xuất hiện trong mẫu Thẻ quốc tế của Phí thanh toán. Điều kiện bắt buộc ở mẫu đó cần xác nhận. |
| **Kỳ trả phí** | Dropdown list | M | Y | Chọn một giá trị | Chọn kỳ trả phí. Mẫu đang hiển thị Theo tháng. |
| **Thời gian áp dụng phí** | Date Picker | M | Y | Ngày áp dụng hợp lệ theo mục 2.9.3 | Chọn ngày áp dụng trên form. Kiểm tra giới hạn ngày theo dữ liệu của biến thể. |
| **Trạng thái giao dịch** | Dropdown list | M | Y | Chọn trong danh mục của form | Xác định nhóm trạng thái giao dịch được tính phí. |
| **Đơn vị tiền tệ** | Dropdown list | M | Y | Chọn trong danh mục của form | Hiển thị VND trong các mẫu được đối chiếu. |
| **Thuế VAT** | Numeric Input | M | Y | Dữ liệu phần trăm | Mẫu thể hiện 8%. Dùng mức VAT cấu hình khi tính thử. |
| **Mô tả** | Textbox | O | Y | Văn bản | Nhập mô tả cấu hình. |
| **KHỐI CẤU HÌNH BIỂU PHÍ** | Container | M | N | Chỉ đọc | Hiển thị biểu phí theo tab loại phí đang chọn. |
| **Cách áp dụng phí theo loại giao dịch** | Radio Group | M | Y | Các lựa chọn loại trừ nhau | Chọn áp dụng chung hoặc cấu hình riêng. Khi cấu hình riêng, hiển thị khối tương ứng với từng loại giao dịch. |
| **Loại giao dịch** | Dropdown list | C | Y | Bắt buộc trên biến thể hiển thị trường | Chọn loại giao dịch để hiển thị khối cấu hình tương ứng. |
| **Cách áp dụng phí theo thương hiệu** | Radio Group | C | Y | Theo biến thể Phí thanh toán thẻ quốc tế | Chọn dùng chung hoặc cấu hình riêng theo thương hiệu. |
| **Thương hiệu thẻ** | Dropdown list | C | Y | Khi cấu hình riêng theo thương hiệu | Chọn thương hiệu để khai báo mức phí tương ứng. |
| **Hình thức thu phí** | Dropdown list | C | Y | Theo loại phí và biến thể | Chọn một bậc hoặc bậc thang khi form hỗ trợ. Hiển thị nhóm ô mức phí tương ứng. |
| **Tỷ lệ phí** | Numeric Input | C | Y | Áp dụng với phí theo tỷ lệ (%) | Nhập tỷ lệ phí cho khối hoặc bậc đang cấu hình. |
| **Mức phí tối thiểu (Min)** | Numeric Input | C | Y | Khi áp dụng Min/Max. Min ≥ 0 và Min ≤ Max | Nhập mức sàn. Kiểm tra theo mục 2.9.3. |
| **Mức phí tối đa (Max)** | Numeric Input | C | Y | Khi áp dụng Min/Max. Max ≥ Min | Nhập mức trần. Kiểm tra theo mục 2.9.3. |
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
- **Kiểm tra trùng hiệu lực.** Khi tạo mới, kiểm tra cấu hình cùng đối tác, phương thức thanh toán và loại giao dịch có khoảng thời gian giao nhau với bản ghi ACTIVE hoặc READY. Nếu trùng, hiển thị cảnh báo theo bảng mã lỗi.
- **Tính thử phí.** Maker nhập dữ liệu mô phỏng, xem số phí và quay lại form. Thao tác tính thử chỉ trả kết quả mô phỏng.

#### Chi tiết xử lý thêm mới

1. Bấm [+ Thêm mới] $\rightarrow$ Mở form Thêm mới cấu hình phí CTT.
2. Phân hệ cố định theo menu: `CTT`; không hiển thị trường Nguồn dữ liệu. Maker chọn Đối tác/Ngân hàng thụ hưởng, Kỳ trả phí, Thời gian áp dụng phí, Thuế VAT (8%), Mô tả.
3. Maker cấu hình loại phí CTT tương ứng:
   - *Phí xử lý GD*: Chọn mã ngành MCC (Dual-Listbox), chọn Áp dụng chung hoặc Tách riêng Thanh toán / Hoàn trả.
   - *Phí thanh toán*: Chọn Cổng CTT, PTTT, 1 bậc phí hoặc Bậc thang thương hiệu thẻ (Visa, Master, JCB); nhập Tỷ lệ %, Min, Max.
   - *Biến thể Hoàn trả*: Cấu hình phí hoàn trả Thẻ quốc tế hoặc Thẻ nội địa.
4. *(Tùy chọn)* Bấm **[Tính thử 🧮]** $\rightarrow$ Popup Simulator mô phỏng tiền phí.
5. Bấm **[Lưu nháp]** (lưu `DRAFT`) hoặc **[Tạo mới +]** (validate đủ 100% trường (*) $\rightarrow$ lưu `NEW`).

* **CTT-UC05-CREATE-BR01.1**: Ràng buộc loại trừ tương hỗ (Mutual Exclusivity) giữa Áp dụng chung và Không áp dụng (Áp dụng chi tiết theo loại giao dịch/thương hiệu thẻ).
* **CTT-UC05-CREATE-BR01.2**: Bắt buộc chọn ít nhất 1 mã ngành MCC khi thiết lập Phí xử lý giao dịch CTT.

## 2.9.4 Bảng mã lỗi

| Mã lỗi | Lỗi | Điều kiện | Vị trí hiển thị | Thông báo và hướng xử lý |
|---|---|---|---|---|
| **E-partner-fee-management-001** | Thiếu trường bắt buộc | Maker bấm [Tạo mới +] nhưng bỏ trống các trường đánh dấu sao đỏ (*) như Đối tác, Kỳ trả phí, Ngày áp dụng. | Viền đỏ ô nhập lỗi, hiển thị inline text | *“Vui lòng nhập đầy đủ các thông tin bắt buộc (*)”* — Focus con trỏ chuột vào trường lỗi đầu tiên. |
| **E-partner-fee-management-002** | Min lớn hơn Max | Maker nhập Mức phí tối thiểu > Mức phí tối đa tại cấu hình phí thanh toán hoặc popup tính thử. | Viền đỏ ô Mức phí tối đa | *“Mức phí tối đa phải lớn hơn hoặc bằng mức phí tối thiểu. Vui lòng kiểm tra lại!”* |
| **E-partner-fee-management-003** | Trùng lặp cấu hình hiệu lực | Tạo mới cấu hình có cùng Đối tác, PTTT, Loại GD và khoảng thời gian áp dụng trùng với một cấu hình đang `ACTIVE` hoặc `READY`. | Modal Warning cảnh báo xung đột | *“Cấu hình phí cho Đối tác [Tên đối tác] với phương thức [PTTT] đã tồn tại trong khoảng thời gian này. Vui lòng kiểm tra lại thời gian áp dụng!”* |
| **E-partner-fee-management-004** | Ngày áp dụng không hợp lệ | Maker chọn `Thời gian áp dụng từ` lớn hơn `Thời gian áp dụng đến`, hoặc chọn ngày áp dụng trong quá khứ khi tạo mới. | Viền đỏ ô chọn ngày | *“Thời gian áp dụng từ ngày phải nhỏ hơn hoặc bằng đến ngày và không được nằm trong quá khứ.”* |
| **E-partner-fee-management-009** | Dữ liệu tính thử không hợp lệ | Maker nhập Giá trị giao dịch <= 0 hoặc chứa ký tự chữ cái trong Popup Tính thử phí. | Inline error dưới ô Giá trị GD | *“Giá trị giao dịch phải là số nguyên dương lớn hơn 0. Vui lòng nhập lại!”* |

