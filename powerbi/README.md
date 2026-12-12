# Amazon Delivery BI - Power BI

Thư mục này chứa mã nguồn và tài liệu cộng tác cho báo cáo Power BI.

## Cấu trúc

```text
powerbi/
|-- AmazonDeliveryBI_Overview.pbix   # Bản baseline/backup, không dùng để Git merge
|-- project/
|   |-- AmazonDeliveryBI.pbip        # Project hiện hành dùng để cộng tác
|   |-- AmazonDeliveryBI.pbix        # Bản đóng gói hiện hành để bàn giao
|   |-- AmazonDeliveryBI.Report/     # Định nghĩa năm trang báo cáo
|   `-- AmazonDeliveryBI.SemanticModel/
|-- dax/                             # Tài liệu measure DAX dùng chung
|-- theme/                           # Theme JSON
|-- mockups/                         # Ảnh/mockup tham khảo
|-- mock_data/                       # Dữ liệu mẫu nếu cần
|-- specifications/                  # Đặc tả từng trang
`-- TEAM_WORKFLOW.md                 # Quy trình branch, commit và merge
```

## Bắt đầu

1. Mở `project/AmazonDeliveryBI.pbip` khi cần chỉnh sửa hoặc review source cộng tác.
2. Mở `project/AmazonDeliveryBI.pbix` khi cần kiểm tra bản đóng gói để bàn giao.
3. Cập nhật tham số SQL Server và database trên máy đang chạy, sau đó Refresh trước khi đối chiếu số liệu.
4. Project hiện có bốn trang phân tích nghiệp vụ và một trang `ETL Monitoring`.
5. Khi có thay đổi Power BI, lưu đồng bộ `.pbip`, thư mục `.Report`, `.SemanticModel` và bản `.pbix` bàn giao.
6. Mỗi thành viên làm việc trên feature branch và chỉ commit các file thuộc phần được giao.

Không tạo thủ công nội dung bên trong project PBIP. Power BI Desktop phải là công cụ sinh và cập nhật các file này.

`AmazonDeliveryBI_Overview.pbix` chỉ là bản baseline cũ, không phải bản dùng để nghiệm thu cuối.

Chi tiết xem [TEAM_WORKFLOW.md](TEAM_WORKFLOW.md).
