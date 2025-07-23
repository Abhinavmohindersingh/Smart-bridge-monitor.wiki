
##  Challenges Faced During Implementation  

#### 1. DISCO Bluetooth Instability  
**Problem**  
The STM32 DISCO board exhibited frequent BLE disconnects and unreliable advertising, disrupting data transmission.  

**Resolution**  
- Tried different config settings for handling RAM issues .  
- Tuned advertising intervals to balance power and reliability  

---

#### 2. ESP32 Wi-Fi Driver & Kconfig Conflicts  
**Problem**  
BLE/Wi-Fi coexistence caused compilation failures due to Kconfig conflicts, requiring custom patches for basic functionality.  

**Resolution**  
- Isolated BLE and Wi-Fi components into separate FreeRTOS tasks  
- Rebuilt networking stack using ESP-IDF v5.1-LTS  

---

#### 3. Dual-Role BLE Architecture Complexity  
**Problem**  
Simultaneous GATT client/server roles on the DISCO board led to memory leaks and task starvation.  

**Resolution**  
- Implemented priority-based FreeRTOS task scheduling  
- Added finite state machines for role switching  
- Increased stack sizes by 25% for critical BLE tasks  

---

#### 4. Lost nRF52832 Evaluation Board  
**Problem**  
A misplaced nRF52832 board halted field testing for 48 hours during critical BLE range trials. Could not use Thingy :52 As well .  


---



