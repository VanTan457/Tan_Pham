- Khởi tạo Mode hiện tại = Manual
- while(1):
  - Đọc liên tục trạng thái của Switch lưu vào biến switch_status.
  
  <details><summary>👉 <b>switch (Mode hiện tại):</b></summary>

  <details><summary>🔻 <b>case Manual:</b></summary>

  - Nếu **Switch_status** = Auto: gán **Mode hiện tại** = Auto
  - Nếu **Mode hiện tại** = Manual thì chạy hàm **thực thi Manual()** // hàm này đọc liên tục nút nhấn lên, xuống trên bảng điều khiển rồi chạy cho đến khi nhả nút v.vv
  - **Current_Auto_State** = STATE_INIT và **Current_Init_Sub** = SUB_INIT_NETWORK // việc này là để chuẩn bị cho lần nhảy vào auto sắp tới sẽ bắt đầu tại trạng thái khởi tạo của auto, và trong trạng thái khởi tạo ấy là trạng thái khởi tạo mạng
  - break;

  </details>

  <details><summary>🔻 <b>case Auto:</b></summary>

  - Nếu Flag_Fatal_Error = TRUE: gán **Mode hiện tại** = Fault
  - nếu không thì kiểm tra tiếp nếu **Switch_status** = Manual: gán **Mode hiện tại** = Manual
  
  <details><summary>🔹 <b>Nếu Mode hiện tại = Auto thì chạy hàm thực thi Auto() :</b></summary>

  <details><summary>🔸 <b>switch (Current_Auto_State):</b></summary>

  <details><summary>▪️ <b>case STATE_INIT  :  Current_Auto_State = Run_State_Init() :</b></summary>

  <details><summary>▫️ <b>switch (Current_Init_Sub):</b></summary>

  <details><summary>➡️ <b>case SUB_INIT_HARDWARE :</b></summary>

  - res = Process_Init_Hardware()
  - Nếu res = TASK_SUCCESS : Current_Init_Sub = SUB_INIT_NETWORK;
  
  <details><summary><b>Nếu res != TASK_RUNNING:</b></summary>

  - Nếu (Flag_Fatal_Error == false):
    - Global_Error_Code = (uint8_t)result;
    - Flag_Fatal_Error = true; // Chốt cửa!

  </details>

  - break;

  </details>

  <details><summary>➡️ <b>case SUB_INIT_NETWORK:</b></summary>

  - res = Process_Init_Network()
  - Nếu res = TASK_SUCCESS : Current_Init_Sub = SUB_INIT_DOOR;
  
  <details><summary><b>Nếu res != TASK_RUNNING:</b></summary>

  - Nếu (Flag_Fatal_Error == false):
    - Global_Error_Code = (uint8_t)result;
    - Flag_Fatal_Error = true; // Chốt cửa!

  </details>

  - break;

  </details>

  <details><summary>➡️ <b>case SUB_INIT_CLOSE_DOOR:</b></summary>

  - res = Process_Init_Close_Door()
  - Nếu res = TASK_SUCCESS : Current_Init_Sub = SUB_INIT_Memory;
  
  <details><summary><b>Nếu res != TASK_RUNNING:</b></summary>

  - Nếu (Flag_Fatal_Error == false):
    - Global_Error_Code = (uint8_t)result;
    - Flag_Fatal_Error = true; // Chốt cửa!

  </details>

  - break;

  </details>

  <details><summary>➡️ <b>case SUB_INIT_MEMORY:</b></summary>

  - res = Process_Init_Memory()
  - Nếu res == MEM_MAP_BLANK: 
    - Current_Learn_Sub = SUB_LEARN_CHECK_BOTTOM;
    - return STATE_SHAFT_LEARNING;
  - Nếu res == MEM_MAP_OK_POST_LOST: 
    - Current_Learn_Sub = SUB_FIND_HOME_CHECK_BOTTOM;
    - return STATE_FIND_HOME;
  - Nếu res == MEM_STATUS_PERFECT:
    - return STATE_IDLE;
  - break;

  </details>

  </details>

  - tới đây nếu chưa return thì sẽ return về STATE_INIT (chính nó)
  - break;

  </details>

  <details><summary>▪️ <b>case STATE_FIND_HOME  :  Current_Auto_State = Run_State_Find_Home() :</b></summary>

  <details><summary>▫️ <b>switch (Current_Find_Home_Sub):</b></summary>

  <details><summary>➡️ <b>case SUB_FIND_HOME_CHECK_SOFT_LIMIT_DOWN:</b></summary>

  - res = Process_Find_Home_Check_Soft_Limit_Down()
  - Nếu res = Soft_Limit_Down_Activated : Current_Find_Home_Sub=SUB_FIND_HOME_ESCAPE_BOTTOM;
  - Nếu res = Soft_Limit_Down_Not_actuated : Current_Find_Home_Sub=SUB_FIND_HOME_CREEP_DOWN;
  - break;

  </details>

  <details><summary>➡️ <b>case SUB_FIND_HOME_ESCAPE_BOTTOM:</b></summary>

  - res = Process_Find_Home_Escape_Bottom()
  - Nếu res = Soft_Limit_Down_Not_actuated : Current_Find_Home_Sub=SUB_FIND_HOME_CREEP_DOWN;
  - break;

  </details>

  <details><summary>➡️ <b>case SUB_FIND_HOME_CREEP_DOWN:</b></summary>

  - res = Process_Find_Home_Creep_Down()
  - Nếu res = Soft_Limit_Down_Activated: Current_Find_Home_Sub=SUB_FIND_HOME_SYNC_ZERO;
  - break;

  </details>

  <details><summary>➡️ <b>case SUB_FIND_HOME_SYNC_ZERO:</b></summary>

  - res = Process_Find_Home_Sync_zero()
  - Nếu res = TASK_SUCCESS : return STATE_IDLE;
  - break;

  </details>

  </details>

  - tới đây nếu chưa return thì sẽ return về STATE_FIND_HOME (chính nó)
  - break;

  </details>

  <details><summary>▪️ <b>case STATE_SHAFT_LEARNING : Current_Auto_State = Run_State_Shaft_Learning() :</b></summary>

  <details><summary>▫️ <b>switch (Current_Shaft_Learning_Sub):</b></summary>

  <details><summary>➡️ <b>case SUB_SHAFT_LEARNING_CHECK_SOFT_LIMIT_DOWN:</b></summary>

  - res = Process_Shaft_Learning_Check_Soft_Limit()
  - Nếu res = Soft_Limit_Down_Activated : Current_Shaft_Learning_Sub=SUB_SHAFT_LEARNING_ESCAPE_BOTTOM;
  - Nếu res = Soft_Limit_Down_Not_actuated : Current_Shaft_Learning_Sub=SUB_SHAFT_LEARNING_CREEP_DOWN;
  - break;

  </details>

  <details><summary>➡️ <b>case SUB_SHAFT_LEARNING_ESCAPE_BOTTOM:</b></summary>

  - res = Process_Shaft_Learning_Escape_Bottom()
  - Nếu res = Soft_Limit_Down_Not_actuated : Current_Shaft_Learning_Sub=SUB_FIND_SHAFT_LEARNING_DOWN;
  - break;

  </details>

  <details><summary>➡️ <b>case SUB_SHAFT_LEARNING_CREEP_DOWN:</b></summary>

  - res = Process_Shaft_Learning_Creep_Down()
  - Nếu res = Soft_Limit_Down_Activated: Current_Shaft_Learning_Sub=SUB_SHAFT_LEARNING_SYNC_ZERO;
  - break;

  </details>

  <details><summary>➡️ <b>case SUB_SHAFT_LEARNING_SYNC_ZERO:</b></summary>

  - res = Process_Shaft_Learning_Sync_zero()
  - Nếu res = TASK_SUCCESS : Current_Shaft_Learning_Sub=SUB_SHAFT_LEARNING_CLIMB_SCAN
  - break;

  </details>

  <details><summary>➡️ <b>case SUB_SHAFT_LEARNING_CLIMB_SCAN:</b></summary>

  - res = Process_Shaft_Learning_Climb_Scan()
  - Nếu res = Soft_Limit_Up_Activated: Current_Shaft_Learning_Sub=SUB_SHAFT_LEARNING_SAVE_FLASH
  - break;

  </details>

  <details><summary>➡️ <b>case SUB_SHAFT_LEARNING_SAVE_FLASH:</b></summary>

  - res = Process_Shaft_Learning_Save_Flash()
  - Nếu res = TASK_SUCCESS: return STATE_IDLE;

  </details>

  </details>

  - tới đây nếu chưa return thì sẽ return về STATE_SHAFT_LEARNING (chính nó)
  - break;

  </details>

  <details><summary>▪️ <b>case STATE_IDLE: Current_Auto_State = Run_State_Idle() :</b></summary>

  - Target_Status = Target_Selection()
  - Nếu Target_Status = None: return STATE_IDLE; (chính nó)
  - Nếu Target_Status = Here:
    - Current_Shaft_Door_Operation_Sub = {trạng thái đầu của Door Operation}
    - return STATE_DOOR_OPERATION;
  - Nếu Target_Status = Far: 
    - Current_Pretorque_sub = {trạng thái đầu của Pretorque_sub}
    - return STATE_PRETORQUE;
  - tới đây nếu chưa return thì sẽ return về STATE_IDLE; (chính nó)
  - break;

  </details>

  </details>

  </details>

  - break;

  </details>

  <details><summary>🔻 <b>case Fault:</b></summary>

  - Nếu **Switch_status** = Manual: gán **Mode hiện tại** = Manual, xóa Flag_Fatal_Error và gán **Error_Code** = None // việc xóa cờ lỗi là để tránh sau khi sửa xong vặn switch qua Auto thì không tự động nhảy qua Mode lỗiư
  - Nếu **Mode hiện tại** = Fault thì chạy hàm **thực thi Fault()** // hàm này gồm dừng băm xung, phanh lại, hiển thị mã lỗi lên led
  - break;

  </details>

  </details>