# 💫 DigiSpark Keyboard Automation 💫

A DigiSpark-based project that demonstrates how to emulate a USB keyboard to automate commands on Windows. ⚡️

> **Warning:** This project executes commands that can affect critical system processes. Use only in a safe, controlled environment for educational purposes.

---

## ⚡️ Features

- 🔌 Simulates a USB keyboard using DigiKeyboard library  
- 🖥 Opens Windows Run dialog (`Win + R`)  
- 🖥 Opens Command Prompt with administrator privileges  
- ⌨️ Executes a custom command automatically  
- ⏱ Includes configurable delays between keystrokes

---

## 🛠 Requirements

- DigiSpark USB Development Board  
- Arduino IDE  
- DigiKeyboard library

Install DigiKeyboard library via Arduino IDE Library Manager.

---

## 🚀 Getting Started

1. **Clone the repository:**
```bash
git clone https://github.com/ishantia/DigiSparkKeyboardAutomation.git
```

2. **Open in Arduino IDE:**
- Open `KeyboardAutomation.ino`

3. **Select Board:**
- Tools → Board → Digispark (Default - 16.5 MHz)

4. **Upload the Code:**
- Connect DigiSpark when prompted and upload

5. **Test Carefully:**
- Plug the DigiSpark into a Windows PC in a safe/testing environment  
- Observe the automated keypress sequence

---

## ⚠️ Security Tips

- Only run on a virtual machine or test system  
- Avoid using on your main system as commands may crash Windows  
- Understand what each line in the code does before running

---

## 🌍 Languages Supported

- English 🇬🇧

> Educational purpose only. Modify the code to experiment with safe keyboard automation.

