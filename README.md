| 16x2 LCD Display        | Shows real-time data                   |
| Power Supply (5V & 12V) | System power                           |
| Proteus 8.17 Software   | Circuit simulation & waveform testing  |



## ⚙️ How It Works

| Temperature (°C) | Fan Status | PWM Signal           | RPM Estimate |
| ---------------- | ---------- | -------------------- | ------------ |
| < 25             | OFF        | 0% Duty Cycle        | 0            |
| 25–30            | Medium     | 50% Duty Cycle       | \~494        |
| > 30             | High       | Constant High (100%) | \~988        |

* PWM is generated in software using Timer0 Interrupts
* Fan speed is driven via L293D based on PWM logic
* LCD shows current temperature and fan status in real-time



## 📷 Screenshots

Insert simulation screenshots or waveform plots here:

![Proteus circuit design](https://github.com/user-attachments/assets/d0a91145-9052-4ffa-a892-57d00be14e0f)

---
OFF Status :
![Screenshot 2025-05-19 041225](https://github.com/user-attachments/assets/0da5b931-3b44-48cd-b0d8-60640d96c88e)
---
OFF Status WaveForm :
![Screenshot 2025-05-19 041258](https://github.com/user-attachments/assets/5b00a82f-a137-470f-8e30-3b6149c783ea)
---
Medium Status :
![Screenshot 2025-05-19 042421](https://github.com/user-attachments/assets/45f9a158-3b2a-49f8-a062-dbc5ca15bdca)
---
Medium Status WaveForm :
![Screenshot 2025-05-19 041335](https://github.com/user-attachments/assets/93ba0965-5a91-44d9-a92d-04524563cb3f)
---
High Status :
![Screenshot 2025-05-19 041817](https://github.com/user-attachments/assets/eb545a2d-ac06-4db2-89aa-3cd84a3b1e02)
---
High Status WaveForm :
![Screenshot 2025-05-19 041608](https://github.com/user-attachments/assets/313c1bc1-1aff-41e2-aaf9-63c2ae5fed12)

## 📷 Screen Recoding

 [Uploading Temp Fan Cont.mp4…](https://github.com/user-attachments/assets/a8a11760-eb19-427a-8a92-a018cb9c9f37)

## 🧠 Key Learning Areas

* Microcontroller programming (Assembly / Embedded C)
