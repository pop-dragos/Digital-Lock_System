# Digital-Lock_System

## 📌 Project Description
This project implements a digital security system for lockers (similar to those used in gyms or malls) using **VHDL**. 
The system allows a user to set a unique 3-character security code to lock and unlock a cabinet. 
The design is optimized for FPGA implementation, utilizing 7-segment displays (SSD), LEDs, and buttons.

## 🛠️ System Functionality
The system operates based on the following functional requirements:
* **Status Signaling**: An LED (**LIBER_OCUPAT**) indicates if the locker is free (LED off) or occupied (LED on).
* **Code Entry Mode**: A dedicated button (**ADAUGA_CIFRA**) initiates the code entry process, signaled by the **INTRODU_CARACTERE** LED.
* **Character Selection**: Users select characters using **UP** and **DOWN** buttons from a predefined set (0-9, A-F).
* **Display**: The current character being entered is shown on a 7-segment display (SSD).
* **Sequential Entry**: After each character, the **ADAUGA_CIFRA** button is pressed to move to the next position. The system supports a 3-character code.
* **Locking Logic**: Upon entering the third character and pressing the confirm button, the SSD clears, and the locker enters the "Locked" state (LIBER_OCUPAT LED turns on).
* **Unlocking Logic**: To unlock, the user must repeat the entry process. If the entered code matches the stored code, the locker opens (LIBER_OCUPAT turns off).
* **Reset Function**: A **RESET** button/switch is available to return the system to its initial state during code entry.

## 🏗️ Hardware Requirements
The implementation is designed for an FPGA development board and utilizes:
* **7-Segment Display (SSD)**: To visualize the characters during input.
* **LEDs**: To signal system states (INTRODU_CARACTERE and LIBER_OCUPAT).
* **Switches/Buttons**: For user interaction (UP, DOWN, ADAUGA_CIFRA, and RESET).

## 🚀 Installation & Simulation
1. **Clone the repository**:
   ```bash
   git clone [https://github.com/username/Locker_Security_VHDL.git](https://github.com/username/Locker_Security_VHDL.git)
