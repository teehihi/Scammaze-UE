# Tiếp tục từ 17_LePho

## Mốc đang lưu

- Level chính có 1.093 actor. Vị trí xuất phát vẫn ở phòng 607. `17_LePho` lưu mặt đường, bó vỉa, miệng cống và bồn cây vừa cập nhật.
- Các mốc trước bao gồm sửa normals bốn dãy nhà, thay mặt tiền dọc tuyến, bổ sung chi tiết phòng và hẻm, cửa hàng, đèn giao thông, kính, vật liệu, NPC và rung camera theo tốc độ.
- Trong lần xuất này, Asset Registry đã kiểm cả tham chiếu cứng và mềm. Cả 1.266 gói trong chuỗi phụ thuộc ở `/Game` của level chính đều có mặt trên đĩa. Tổng cộng có 1.552 gói Unreal khi tính thêm checkpoint, nội dung dự án và template cần thiết.
- Cấu hình Android File Server trong bản Git để trống SecurityToken. Không commit khóa cục bộ khi Unreal tạo lại khóa.

## Đã thử trước khi dừng

Một lượt Play trong Editor trước các thay đổi cuối đã mở cửa bằng E và đi qua 70 điểm, dài khoảng 389 m. Cần đi lại trọn tuyến ở mốc hiện tại.

Số đo Standalone trên Mac M4 16 GB, cửa sổ 1600 × 900, sau khởi động nóng. Các hàng SRoad đo ở mốc mặt đường, trước khi cập nhật vỉa hè lần cuối. Thời gian trong bảng tính bằng ms mỗi khung hình.

| Lượt | Giây đo | FPS TB | Trung vị | p95 | p99 | GPU trung vị | Số khung trên 100 ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| S0, đứng yên | 89,8 | 28,85 | 33,65 | 37,45 | 40,49 | 33,27 | 10 |
| SRoad, cùng góc | 102,7 | 39,42 | 25,19 | 27,72 | 30,35 | 24,53 | 3 |
| SRoad, đi lại đoạn phố mẫu | 124,5 | 41,14 | 24,02 | 27,24 | 29,90 | 23,46 | 1 |

Lượt Z18 trong Editor đã so sánh vỉa hè bằng cách bật tắt từng nhóm trong Play. Còn khựng ở một số khung hình. Vẫn cần đo lại Standalone với bản 17 và kiểm tra cảnh báo hàng đợi bóng đổ VSM. Không đổi dung lượng bộ nhớ Nanite giữa lúc chạy.

## Việc còn lại

1. Kiểm tra năm tấm nền của `SM_NhaXa` đang che hai ô sạc EV 01 và 02 cạnh Pechonimex. Bản sửa thử ngoài Editor chưa có trong map. Kiểm tra thêm normals của `SM_LeLHP` và va chạm tại giao lộ.
2. Xem lại khoảng đất và mảng tường trống bên showroom, cạnh trạm xăng và cuối hẻm dịch vụ. Giữ bố cục hiện tại.
3. Chạy lại từ phòng 607 qua Chú Long tới đoạn mở rộng, chụp sáu góc đối chiếu và đo lại Editor, PIE, Standalone. Ghi riêng các lượt chạy sau khi nhập asset và sau khi mở lại sạch.
