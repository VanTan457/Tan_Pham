- Khởi tạo Mode hiện tại = Manual
- while(1):
- Đọc liên tục trạng thái của Switch lưu vào biến switch_status.
- switch (**Mode hiện tại**):
  collapsed:: true
	- case **Manual**:
	  collapsed:: true
		- Nếu **Switch_status** = Auto: gán **Mode hiện tại** = Auto
		- Nếu **Mode hiện tại** = Manual thì chạy hàm **thực thi Manual()**   // hàm này đọc liên tục nút nhấn lên, xuống trên bảng điều khiển rồi chạy cho đến khi nhả nút v.vv
		- **Current_Auto_State** = STATE_INIT và **Current_Init_Sub**   = SUB_INIT_NETWORK // việc này là để chuẩn bị cho lần nhảy vào auto sắp tới sẽ bắt đầu tại trạng thái khởi tạo của auto, và trong trạng thái khởi tạo ấy là trạng thái khởi tạo mạng
		- break;
	- case **Auto**:
	  collapsed:: true
		- Nếu Flag_Fatal_Error = TRUE: gán **Mode hiện tại** = Fault
		- nếu không thì kiểm tra tiếp nếu **Switch_status** = Manual: gán **Mode hiện tại** = Manual
		- Nếu **Mode hiện tại** = Auto thì chạy hàm **thực thi Auto()** :
		  collapsed:: true
			- switch (**Current_Auto_State**):
			  collapsed:: true
				- case **STATE_INIT**  :  **Current_Auto_State** = [[Run_State_Init()]] :
				  collapsed:: true
					- switch (Current_Init_Sub):
					  collapsed:: true
						- case SUB_INIT_HARDWARE :
						  collapsed:: true
							- res = Process_Init_Hardware()
							- Nếu res = TASK_SUCCESS : Current_Init_Sub = SUB_INIT_NETWORK;
							- Nếu res != TASK_RUNNING:
							  collapsed:: true
								- Nếu (Flag_Fatal_Error == false):
								          Global_Error_Code = (uint8_t)result;
								          Flag_Fatal_Error = true; // Chốt cửa!
							- break;
						- case SUB_INIT_NETWORK:
						  collapsed:: true
							- res = Process_Init_Network()
							- Nếu res = TASK_SUCCESS : Current_Init_Sub = SUB_INIT_DOOR;
							- Nếu res != TASK_RUNNING:
							  collapsed:: true
								- Nếu (Flag_Fatal_Error == false):
								          Global_Error_Code = (uint8_t)result;
								          Flag_Fatal_Error = true; // Chốt cửa!
							- break;
						- case SUB_INIT_CLOSE_DOOR:
						  collapsed:: true
							- res = Process_Init_Close_Door()
							- Nếu res = TASK_SUCCESS : Current_Init_Sub = SUB_INIT_Memory;
							- Nếu res != TASK_RUNNING:
							  collapsed:: true
								- Nếu (Flag_Fatal_Error == false):
								          Global_Error_Code = (uint8_t)result;
								          Flag_Fatal_Error = true; // Chốt cửa!
							- break;
							-
						- case SUB_INIT_MEMORY:
						  collapsed:: true
							- res = Process_Init_Memory()
							- Nếu res == MEM_MAP_BLANK: 
							                  Current_Learn_Sub = SUB_LEARN_CHECK_BOTTOM;
							                  return STATE_SHAFT_LEARNING;
							- Nếu res == MEM_MAP_OK_POST_LOST: 
							                  Current_Learn_Sub = SUB_FIND_HOME_CHECK_BOTTOM;
							                  return STATE_FIND_HOME;
							- Nếu res == MEM_STATUS_PERFECT:
							                  return STATE_IDLE;
							- break;
					- tới đây nếu chưa return thì sẽ return về STATE_INIT (chính nó)
					- break;
				- case **STATE_FIND_HOME**  :  **Current_Auto_State** = **Run_State_Find_Home()** :
				  collapsed:: true
					- switch (Current_Find_Home_Sub):
					  collapsed:: true
						- case SUB_FIND_HOME_CHECK_SOFT_LIMIT_DOWN:
							- res = Process_Find_Home_Check_Soft_Limit_Down()
							- Nếu res = Soft_Limit_Down_Activated : Current_Find_Home_Sub=SUB_FIND_HOME_ESCAPE_BOTTOM;
							- Nếu res = Soft_Limit_Down_Not_actuated : Current_Find_Home_Sub=SUB_FIND_HOME_CREEP_DOWN;
							- break;
						- case SUB_FIND_HOME_ESCAPE_BOTTOM:
							- res = Process_Find_Home_Escape_Bottom()
							- Nếu res = Soft_Limit_Down_Not_actuated : Current_Find_Home_Sub=SUB_FIND_HOME_CREEP_DOWN;
							- break;
						- case SUB_FIND_HOME_CREEP_DOWN:
							- res = Process_Find_Home_Creep_Down()
							- Nếu res = Soft_Limit_Down_Activated: Current_Find_Home_Sub=SUB_FIND_HOME_SYNC_ZERO;
							- break;
						- case SUB_FIND_HOME_SYNC_ZERO:
							- res = Process_Find_Home_Sync_zero()
							- Nếu res = TASK_SUCCESS : return STATE_IDLE;
							- break;
					- tới đây nếu chưa return thì sẽ return về STATE_FIND_HOME (chính nó)
					- break;
				- case **STATE_SHAFT_LEARNING** : **Current_Auto_State** = **Run_State_Shaft_Learning()** :
				  collapsed:: true
					- switch (Current_Shaft_Learning_Sub):
					  collapsed:: true
						- case SUB_SHAFT_LEARNING_CHECK_SOFT_LIMIT_DOWN:
							- res = Process_Shaft_Learning_Check_Soft_Limit()
							- Nếu res = Soft_Limit_Down_Activated : Current_Shaft_Learning_Sub=SUB_SHAFT_LEARNING_ESCAPE_BOTTOM;
							- Nếu res = Soft_Limit_Down_Not_actuated : Current_Shaft_Learning_Sub=SUB_SHAFT_LEARNING_CREEP_DOWN;
							- break;
						- case SUB_SHAFT_LEARNING_ESCAPE_BOTTOM:
							- res = Process_Shaft_Learning_Escape_Bottom()
							- Nếu res = Soft_Limit_Down_Not_actuated : Current_Shaft_Learning_Sub=SUB_FIND_SHAFT_LEARNING_DOWN;
							- break;
						- case SUB_SHAFT_LEARNING_CREEP_DOWN:
							- res = Process_Shaft_Learning_Creep_Down()
							- Nếu res = Soft_Limit_Down_Activated: Current_Shaft_Learning_Sub=SUB_SHAFT_LEARNING_SYNC_ZERO;
							- break;
						- case SUB_SHAFT_LEARNING_SYNC_ZERO:
							- res = Process_Shaft_Learning_Sync_zero()
							- Nếu res = TASK_SUCCESS : Current_Shaft_Learning_Sub=SUB_SHAFT_LEARNING_CLIMB_SCAN
							- break;
						- case SUB_SHAFT_LEARNING_CLIMB_SCAN:
						  id:: 69db4e3d-fbe5-47b1-ab09-d0b657c98cf2
							- res = Process_Shaft_Learning_Climb_Scan()
							- Nếu res = Soft_Limit_Up_Activated: Current_Shaft_Learning_Sub=SUB_SHAFT_LEARNING_SAVE_FLASH
							- break;
						- case SUB_SHAFT_LEARNING_SAVE_FLASH:
							- res = Process_Shaft_Learning_Save_Flash()
							- Nếu res = TASK_SUCCESS: return STATE_IDLE;
					- tới đây nếu chưa return thì sẽ return về STATE_SHAFT_LEARNING (chính nó)
					- break;
				- case **STATE_IDLE**: **Current_Auto_State** = **Run_State_Idle()** :
				  collapsed:: true
					- Target_Status = Target_Selection()
					- Nếu Target_Status = None: return STATE_IDLE; (chính nó)
					- Nếu Target_Status = Here:
					  Current_Shaft_Door_Operation_Sub = {trạng thái đầu của Door Operation}
					  return STATE_DOOR_OPERATION;
					- Nếu Target_Status = Far: 
					  Current_Pretorque_sub = {trạng thái đầu của Pretorque_sub}
					  return STATE_PRETORQUE;
					- tới đây nếu chưa return thì sẽ return về STATE_IDLE; (chính nó)
					- break;
		- break;
	- case **Fault**:
	  collapsed:: true
		- Nếu **Switch_status** = Manual: gán **Mode hiện tại** = Manual, xóa Flag_Fatal_Error và gán **Error_Code** = None // việc xóa cờ lỗi là để tránh sau khi sửa xong vặn switch qua Auto thì không tự động nhảy qua Mode lỗiư
		- Nếu **Mode hiện tại** = Fault thì chạy hàm **thực thi Fault()** // hàm này gồm dừng băm xung, phanh lại, hiển thị mã lỗi lên led
		- break;
-