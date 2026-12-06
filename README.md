# Wi-Fi CNC Pen Plotter (PIC16F876A + Wemos D1 Mini)

A low-cost, open-source CNC pen plotter that draws images, SVG diagrams and handwritten text sent directly from a phone over Wi-Fi. No laptop, no app install and no paid hosting needed.

Built as a graduation project in Power Electronics in Beirut, Lebanon, and documented so students and makers can build it with affordable, easy-to-find parts.

> 🚧 **Status:** Work in progress. Firmware, web interface and documentation are being developed and tested in Proteus before the hardware build.

---

## ✨ Features

### Drawing
- **Image drawing**: converts photos and portraits into shaded line art (hatching)
- **SVG support**: draws engineering and electrical diagrams
- **Text / handwriting mode**: Arabic and English
- **Phone camera**: take a photo and draw it directly

### Control
- **Built-in web page** served from the Wemos D1 Mini (works from any phone browser)
- **Live progress** shown on the phone while drawing
- **Start / Pause** push button on the machine
- **Joystick** for manual drawing
- **RFID card** (RC522) to start the machine
- **Ultrasonic safety stop** when a hand gets too close
- **LCD 1602 (I2C)** status display
- Separate **Logic** and **Motor** power switches

---

## 🧠 System Architecture

    Phone (browser)
         │  Wi-Fi
         ▼
    Wemos D1 Mini (ESP8266)
      - Hosts the web page
      - Receives images / SVG / text
      - Sends G-code line by line
         │  UART
         ▼
    PIC16F876A (main controller)
      - Parses G-code
      - Drives 2 × stepper motors (A4988)
      - Controls pen servo (SG90)
      - LCD, buttons, joystick, RFID, ultrasonic

---

## 🔩 Hardware

| Part | Purpose |
|------|---------|
| PIC16F876A | Main controller (G-code, motors, servo, LCD) |
| Wemos D1 Mini (ESP8266) | Wi-Fi bridge + web server |
| 2 × A4988 | Stepper motor drivers |
| 2 × Stepper motors | X / Y axes |
| SG90 servo | Pen up / down |
| LCD 1602 + I2C module | Status display |
| RC522 RFID module | Start with a card |
| HC-SR04 ultrasonic sensor | Safety auto-stop |
| Joystick module | Manual drawing |
| Push button + 2 switches | Start/Pause, Logic & Motor power |

A custom PCB is being designed for the final build (no breadboard).

---

## 📁 Repository Structure

    /firmware-pic      PIC16F876A firmware (MPLAB X, XC8)
    /firmware-d1mini   Wemos D1 Mini code + web page
    /gcode-tools       Image / SVG / text → G-code converter (Python)
    /simulation        Proteus schematic and simulation files
    /pcb               PCB design files
    /docs              Project guide and wiring notes

---

## 🚀 Getting Started

1. **Simulate** — open the Proteus project in `/simulation` and run it.
2. **Flash the PIC** — open `/firmware-pic` in MPLAB X and program the PIC16F876A.
3. **Flash the D1 Mini** — upload `/firmware-d1mini` using the Arduino IDE.
4. **Connect** — join the plotter's Wi-Fi from your phone and open the web page.
5. **Draw** — upload an image, SVG or type text, then press Start.

---

## 🗺️ Roadmap

- [x] Project idea and system design
- [ ] PIC firmware (G-code, motors, servo, LCD)
- [ ] D1 Mini web interface
- [ ] Image / SVG / text → G-code converter
- [ ] Full Proteus simulation
- [ ] PCB design and fabrication
- [ ] Mechanical build and testing
- [ ] Full documentation (English + Arabic)

---

## 👥 Authors

- **Mohamad Alhadi Abdallah** — Electrical Technician, Power Electronics student
- **Abbas Alawiyeh**

📧 mohamad.abdallah.20052@gmail.com

---

## 📄 License

This project is licensed under the **MIT License**. You are free to use, modify and share it.