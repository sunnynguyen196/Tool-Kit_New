---
type: srs-flows
feature: cybs
updated: 2026-12-16
---

# CYBS — Flows

## Flow: Tạo và đẩy báo cáo riêng cho từng MC (Activity)
**Trigger**: Job chạy theo lịch hằng ngày.
**Related UC**: TBD
**Related FR**: TBD
**Related E**: TBD — API lỗi, thiếu file MC hoặc lỗi đẩy SFTP.

```mermaid
flowchart TB
  Start((Job bắt đầu)) --> ReportDate[Xác định ngày báo cáo theo múi giờ đã cấu hình]
  ReportDate --> CheckExisting[2. Kiểm tra file ngày báo cáo trên SFTP]
  CheckExisting --> AllExisting{"Đã có đủ file hợp lệ cho tất cả MC?"}
  AllExisting -->|Có| EndAlready((4. Kết thúc))
  AllExisting -->|Không| SelectMC[3. Lấy danh sách MC còn thiếu file]
  SelectMC --> CallAPI[5. Gọi CYBS Reporting API cho MC]
  CallAPI --> ApiResult{"Kết quả API"}
  ApiResult -->|Có dữ liệu| SavePage[13. Kiểm tra và lưu trang dữ liệu]
  ApiResult -->|Không có dữ liệu| WriteEmpty[6. Tạo file rỗng hợp lệ]
  ApiResult -->|Lỗi tạm thời| Retry[11. Retry lại job]
  SavePage --> PageFull{"Số dòng trả về đạt limit?"}
  PageFull -->|Có| NextPage[14. Gọi lấy tiếp giao dịch còn thiếu; tăng offset]
  NextPage --> CallAPI
  PageFull -->|Chưa| WriteFile[7. Tạo file riêng cho MC và ngày]
  WriteEmpty --> WriteFile
  WriteFile --> Upload[8. Đẩy file lên SFTP]
  Upload --> MarkMC[9. Đánh dấu MC đã hoàn tất]
  MarkMC --> CheckAll[10. Đối chiếu file với danh sách MC]
  CheckAll --> AllMC{"Đủ file cho mọi MC?"}
  AllMC -->|Có| EndSuccess((12. Kết thúc))
  AllMC -->|Không| Retry
  Retry --> RetryCount[15. Tăng số lần MC thực hiện gọi lấy báo cáo lên 1]
  RetryCount --> SelectMC
```

### Mô tả luồng theo sơ đồ đã cập nhật

#### Bắt đầu — Đến thời điểm chạy job

Job được kích hoạt theo lịch hằng ngày và xác định ngày báo cáo theo múi giờ đã cấu hình. Mọi bước kiểm tra file, gọi API và đặt tên file sau đó đều dùng cùng ngày báo cáo này.

#### Bước 1 — Đến thời điểm chạy job

Đây là điểm bắt đầu của lần chạy theo lịch. Job khởi tạo ngữ cảnh ngày báo cáo và trạng thái xử lý cho các MC.

#### Bước 2 — Kiểm tra file ngày báo cáo trên SFTP

Job lấy danh sách MC đã cấu hình và kiểm tra file cuối tương ứng với từng MC, ngày báo cáo và loại báo cáo trên SFTP. Chỉ file đúng định dạng, đúng ngày và đã upload hoàn chỉnh mới được coi là hợp lệ; file tạm hoặc upload dở dang được xem như chưa có.

#### Điểm quyết định — Đã đủ file hợp lệ của mọi MC?

- **Có**: chuyển đến Bước 4 và kết thúc lần chạy; không gọi lại API.
- **Không**: chuyển đến Bước 3 để xác định MC còn thiếu file.

#### Bước 3 — Lấy danh sách MC còn thiếu file

Job đối chiếu từng MC trong cấu hình với các file hợp lệ đã tìm được ở Bước 2, lập danh sách MC chưa có file. Job chỉ gọi API cho các MC trong danh sách thiếu; các MC đã có file hợp lệ được giữ nguyên và bỏ qua.

#### Bước 5 — Gọi CYBS Reporting API cho MC

Job chọn MC cần xử lý, đặt `offset = 0`, dùng `limit` và tham số ngày/report đã cấu hình rồi gọi CYBS Reporting API. Các trang tiếp theo vẫn được gọi cho cùng MC và ngày, với `offset` tăng dần. Khi chuyển sang MC khác, job khởi tạo phân trang riêng cho MC đó.

#### Điểm quyết định — Kết quả API

- **Có dữ liệu**: chuyển đến Bước 13 để kiểm tra và lưu trang.
- **Không có dữ liệu**: chuyển đến Bước 6. Chỉ coi là không có giao dịch khi response xác nhận đúng trường hợp này; report/MID không hợp lệ hoặc lỗi quyền không được chuyển thành file rỗng.
- **Lỗi tạm thời**: chuyển đến Bước 11 để retry. Nếu đã hết số lần retry theo cấu hình, ghi nhận MC chưa hoàn tất và kết thúc job ở trạng thái chưa thành công.

#### Bước 13 — Kiểm tra và lưu trang dữ liệu

Job kiểm tra mã response, cấu trúc trang, `pageResults` và danh sách `requestDetails`. Số giao dịch thực nhận phải khớp số dòng được response khai báo. Trang hợp lệ được lưu tạm gắn với đúng MC, ngày và offset; trang lỗi hoặc sai số lượng không được cộng vào dữ liệu hoàn chỉnh của MC.

#### Điểm quyết định — Số dòng trả về đạt `limit`?

- **Có**: trang có thể còn dữ liệu tiếp theo; chuyển đến Bước 14 để tăng offset và gọi tiếp.
- **Chưa**: trang trả ít hơn `limit`, xác nhận đã đến trang cuối; chuyển sang xử lý tạo file cho MC.
- Nếu trang cuối có đúng `limit` dòng thì vẫn gọi thêm trang sau; response rỗng hợp lệ là dấu hiệu xác nhận đã lấy hết dữ liệu.

#### Bước 14 — Gọi lấy tiếp các giao dịch còn thiếu (tăng offset)

Job tăng `offset` theo số dòng đã nhận ở trang trước, giữ nguyên MC, ngày và các tham số truy vấn khác, rồi quay lại Bước 5 để gọi trang tiếp theo. Các trang tiếp tục được nối vào dữ liệu tạm của MC cho đến khi xác nhận hết dữ liệu.

#### Bước 6 — Tạo file rỗng hợp lệ

Khi CYBS xác nhận MC không có giao dịch trong ngày, job tạo file rỗng nhưng vẫn có header/schema chuẩn và tên file theo MC + ngày. Sau đó chuyển đến Bước 7 như trường hợp có dữ liệu.

#### Bước 7 — Tạo file riêng cho MC và ngày

Khi đã thu đủ tất cả trang, job tổng hợp dữ liệu tạm, lọc chỉ giữ giao dịch thanh toán và hoàn trả có trạng thái thành công theo tiêu chí đã cấu hình, rồi tạo một file riêng cho MC và ngày báo cáo. Job kiểm tra file đọc được, đúng header/schema và số dòng khớp dữ liệu sau lọc. Không có giao dịch thành công thì tạo file rỗng hợp lệ.

#### Bước 8 — Đẩy file lên SFTP

Job upload file vào thư mục SFTP của ngày báo cáo. File nên được chuyển lên bằng tên tạm để tránh bị nhận diện là hoàn chỉnh khi đang upload. Nếu upload lỗi, file cuối không được công bố và MC chưa được đánh dấu hoàn tất.

#### Bước 9 — Đánh dấu MC đã hoàn tất

Sau khi upload thành công, job xác nhận file cuối tồn tại trên SFTP và vượt qua kiểm tra hoàn chỉnh đã cấu hình (ví dụ kích thước hoặc số dòng). Chỉ khi đó job mới đánh dấu MC hoàn tất. Dữ liệu tạm dở dang của MC lỗi phải được làm sạch hoặc lấy lại từ `offset = 0` ở lần thử sau để tránh thiếu hoặc trùng trang.

#### Bước 10 — Đối chiếu file với danh sách MC

Job so sánh lại danh sách MC cấu hình với file cuối hợp lệ trên SFTP cho ngày báo cáo, không dựa riêng vào trạng thái xử lý trong bộ nhớ.

#### Điểm quyết định — Đủ file cho mọi MC?

- **Có**: chuyển đến Bước 12 và kết thúc thành công.
- **Không**: chuyển đến Bước 11 để retry các MC còn thiếu hoặc chưa hoàn tất; giữ nguyên file hợp lệ của các MC đã xong.

#### Bước 11 — Retry lại job

Job retry theo chính sách retry đã cấu hình, chỉ xử lý MC/trang còn thiếu hoặc lỗi. Mỗi lần thử được kiểm soát bằng bộ đếm; lỗi không phục hồi được hoặc hết số lần retry được ghi nhận để lần chạy sau có thể tiếp tục. Không đánh dấu job thành công khi còn MC thiếu file.

#### Bước 15 — Đánh dấu số lần MC thực hiện gọi lấy báo cáo tăng lên 1

Job tăng bộ đếm số lần gọi/retry gắn với MC trước lần thử tiếp theo. Bộ đếm này dùng để giới hạn retry và theo dõi lỗi. Khi đạt giới hạn cấu hình, dừng retry MC đó trong lần chạy hiện tại và trả trạng thái job chưa hoàn tất.

#### Bước 4 — Kết thúc vì file đã đủ

Job kết thúc sớm sau khi kiểm tra ở Bước 2 thấy đã có file hợp lệ cho mọi MC. Không phát sinh lần gọi CYBS mới.

#### Bước 12 — Kết thúc sau khi xử lý

Job kết thúc thành công sau khi Bước 10 xác nhận mỗi MC trong cấu hình đều có đúng một file cuối hợp lệ trên SFTP cho ngày báo cáo. Mỗi MC có một file riêng; không tạo file tổng hợp chung. Nếu thiếu file hoặc có MC thất bại thì job kết thúc chưa hoàn tất, để lần chạy sau tiếp tục.

**Related sources**: [Purchase and Refund Details API](https://developer.cybersource.com/docs/cybs/en-us/reporting/developer/all/rest/reporting/reporting_api/reporting-ondemand-purchase-refund-download.html) · [Response model fields](https://rubydoc.info/gems/cybersource_rest_client/0.0.83/CyberSource/ReportingV3PurchaseRefundDetailsGet200Response)

