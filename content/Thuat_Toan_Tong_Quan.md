---
title: 🏗️ Thuật Toán Tổng Quản - Điều Khiển Thang Máy
---

> [!abstract] Mô tả hệ thống
> Tài liệu này trình bày cấu trúc State Machine cho hệ thống điều khiển thang máy 22 tầng, bao gồm các chế độ vận hành và logic xử lý lỗi.

---

### 🕹️ Vòng lặp chính (Main Loop)
- **Khởi tạo:** `Mode hiện tại = Manual`
- **Chu kỳ:** Đọc liên tục trạng thái `Switch_status`.

---

<details open>
<summary><b>1. 🛠️ CASE: MANUAL (Chế độ tay)</b></summary>

- **Chuyển chế độ:** Nếu `Switch_status == Auto` ➔ Gán `Mode hiện tại = Auto`.
- **Thực thi:** Chạy hàm `thực thi Manual()` (Điều khiển Jog lên/xuống).
- **Chuẩn bị:** - `Current_Auto_State = STATE_INIT`
    - `Current_Init_Sub = SUB_INIT_NETWORK`
- `break;`
</details>

<details>
<summary><b>2. 🤖 CASE: AUTO (Chế độ tự động)</b></summary>

- **Kiểm tra an toàn:** Nếu `Flag_Fatal_Error == TRUE` ➔ Gán `Mode hiện tại = Fault`.
- **Thoát chế độ:** Nếu `Switch_status == Manual` ➔ Gán `Mode hiện tại = Manual`.
- **Thực thi:** Gọi hàm `thực thi Auto()`. Bên trong gồm các trạng thái:

    <details style="margin-left: 20px; border-left: 2px solid #3b82f6; padding-left: 10px;">
    <summary>🔄 <b>STATE_INIT: Khởi tạo hệ thống</b></summary>
    
    - **SUB_INIT_HARDWARE:** Kiểm tra phần cứng. Nếu lỗi ➔ Chốt `Flag_Fatal_Error`.
    - **SUB_INIT_NETWORK:** Khởi tạo truyền thông.
    - **SUB_INIT_CLOSE_DOOR:** Đảm bảo cửa đóng an toàn trước khi vận hành.
    - **SUB_INIT_MEMORY:** Kiểm tra dữ liệu Shaft Map.
        - `MEM_MAP_BLANK` ➔ Chuyển sang `STATE_SHAFT_LEARNING`.
        - `MEM_MAP_OK_POST_LOST` ➔ Chuyển sang `STATE_FIND_HOME`.
        - `MEM_STATUS_PERFECT` ➔ Chuyển sang `STATE_IDLE`.
    </details>

    <details style="margin-left: 20px; border-left: 2px solid #3b82f6; padding-left: 10px;">
    <summary>🏠 <b>STATE_FIND_HOME: Tìm điểm gốc</b></summary>
    
    - Kiểm tra giới hạn dưới (Soft Limit Down).
    - Thực hiện quy trình `Creep Down` (bò chậm xuống) cho đến khi chạm sensor Zero.
    - **Kết thúc:** Đồng bộ tọa độ ➔ Chuyển sang `STATE_IDLE`.
    </details>

    <details style="margin-left: 20px; border-left: 2px solid #3b82f6; padding-left: 10px;">
    <summary>📏 <b>STATE_SHAFT_LEARNING: Học hố thang</b></summary>
    
    - Tương tự Find Home nhưng thêm bước `CLIMB_SCAN` (chạy từ đáy lên đỉnh).
    - Ghi nhớ tọa độ các tầng vào Flash.
    - **Kết thúc:** Lưu Flash thành công ➔ Chuyển sang `STATE_IDLE`.
    </details>

    <details style="margin-left: 20px; border-left: 2px solid #3b82f6; padding-left: 10px;">
    <summary>⏸️ <b>STATE_IDLE: Trạng thái chờ</b></summary>
    
    - Quét mục tiêu (`Target_Selection`).
    - **Target == Here:** Mở cửa ➔ Chuyển sang `STATE_DOOR_OPERATION`.
    - **Target == Far:** Chuẩn bị Moment ➔ Chuyển sang `STATE_PRETORQUE`.
    - **None:** Tiếp tục chờ tại `STATE_IDLE`.
    </details>

- `break;`
</details>

<details>
<summary><b>3. ⚠️ CASE: FAULT (Chế độ lỗi)</b></summary>

- **Khôi phục:** Nếu `Switch_status == Manual` ➔ Chuyển về `Manual`, xóa cờ lỗi và mã lỗi.
- **Thực thi:** Gọi `thực thi Fault()`:
    - 🛑 Dừng băm xung (PWM Stop).
    - 🔒 Đóng phanh cơ (Brake Close).
    - 📟 Hiển thị mã lỗi lên LED 7 đoạn.
- `break;`
</details>

---
_Tài liệu được trích xuất từ cấu trúc State Machine dự án ElevControl V2._