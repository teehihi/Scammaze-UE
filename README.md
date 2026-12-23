# SCAMMAZE · 607 → Chú Long

Project Blueprint cho **Unreal Engine 5.9**. Mốc Iteration 4 đang làm dở là `17_LePho`. Bản đồ chơi bắt đầu trong phòng 607, theo hẻm ra đường 3 Tháng 2, qua Pechonimex, khu sạc và showroom VinFast, tới Chú Long Q9 rồi đi tiếp tới giao lộ Lê Hồng Phong. Chú Long Q9 là mốc trong game.

## Mở project

Cài Git LFS và dùng tài khoản có quyền đọc repo.

```sh
git lfs install
git clone https://github.com/teehihi/Scammaze-UE.git
cd Scammaze-UE
git lfs pull
git lfs fsck
```

1. Mở `ScamMazeUE.uproject` bằng Unreal Engine 5.9. Chờ biên dịch shader lần đầu.
2. Trong Content Browser, mở [Lvl_ScamMaze_607_To_ChuLong](Content/ScamMaze607/Lvl_ScamMaze_607_To_ChuLong.umap) trong `Content/ScamMaze607`. Cấu hình khởi động gốc có thể mở `Lvl_FirstPerson`.
3. Chọn Play từ Default Player Start. Dùng WASD để đi, chuột để nhìn, E để mở cửa phòng và Shift để chạy.

Đường dẫn Unreal của map là `/Game/ScamMaze607/Lvl_ScamMaze_607_To_ChuLong`. Bản đối chiếu gần nhất nằm ở `/Game/ScamMaze607_Checkpoints/Lvl_607_I4_17_LePho`. Hãy tiếp tục trên map chính.

## Phạm vi bản lưu

- Map chính, checkpoint, Blueprint, mesh, ánh sáng và vật liệu đã lưu trong Unreal. Nhân vật Alex sử dụng `BP_Alex607` và `GM_607`. Rung camera nằm trong `BP_607_StepView`.
- Cấu hình Mac ở [DefaultDeviceProfiles.ini](Config/DefaultDeviceProfiles.ini). Các thư viện cây, Fab và template chỉ gồm những gói được tham chiếu từ nội dung được giữ lại.
- Asset Unreal được quản lý bằng Git LFS. Giữ repo riêng tư. Kiểm tra quyền sử dụng từng asset bên thứ ba trước khi chia sẻ ra ngoài nhóm.
- Bản lưu không kèm engine, bộ nhớ đệm, file máy cá nhân, dữ liệu đo thô hay repo web. Các file dựng ngoài Unreal vẫn nằm trong workspace gốc.

Xem [ghi chú tiếp tục Iteration 4](ITERATION-4.md) trước khi chỉnh level.
