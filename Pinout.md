# 📌 System Pinout Mapping

Below is the complete hardware pin allocation for the **30-pin ESP32 DevKit v1**. 

> **Note:** The shared SPI bus configuration allows both the GC9A01 and ST7735 displays to coexist without software conflicts, while maintaining full hardware I2S separation for simultaneous audio output and MEMS recording.

---

### 1. ESP32 Core & Power Configuration

| Pin # | **Label** | **ESP32 Pin** | Function |
| :-: | :-: | :-: | :--- |
| 1 | **3V3** | **3V3** | Main 3.3V System Power Output |
| 2 | **GND** | **GND** | System Ground |
| 16 | **EN** | **EN** | Chip Enable / Hardware Reset |
| 29 | **GND** | **GND** | System Ground |
| 30 | **VIN** | **VIN** | Main 5V Power Input |

---

### 2. Audio Output — I2S DAC (`I2S_NUM_0`)
*Compatible with MAX98357A & PCM5102A*

| Pin # | **Label** | **ESP32 Pin** | Function | Software Constant |
| :-: | :-: | :-: | :--- | :--- |
| 24 | **D26** | **GPIO 26** | Bit Clock | `I2S_BCK_PIN` |
| 25 | **D25** | **GPIO 25** | Word Select (Left/Right Clock) | `I2S_LRC_PIN` |
| 7 | **D17** | **GPIO 17** | Serial Data Out | `I2S_DOUT_PIN` |

---

### 3. Audio Input — INMP441 MEMS Microphone (`I2S_NUM_1`)

| Pin # | **Label** | **ESP32 Pin** | Function | Software Constant |
| :-: | :-: | :-: | :--- | :--- |
| 9 | **D18** | **GPIO 18** | Serial Clock | `I2S_MIC_SCK` |
| 10 | **D19** | **GPIO 19** | Word Select / L-R Clock | `I2S_MIC_WS` |
| 15 | **D23** | **GPIO 23** | Serial Data In | `I2S_MIC_SD` |

---

### 4. OLED Display — 0.96" SSD1306 (I2C Bus)

| Pin # | **Label** | **ESP32 Pin** | Function | Software Constant |
| :-: | :-: | :-: | :--- | :--- |
| 11 | **D21** | **GPIO 21** | I2C Data | `SDA` |
| 14 | **D22** | **GPIO 22** | I2C Clock | `SCL` |

---

### 5. Shared SPI Display Bus
*Drives GC9A01 1.28" Round TFT / ST7735 0.96" TFT*

| Pin # | **Label** | **ESP32 Pin** | Function | Software Constant |
| :-: | :-: | :-: | :--- | :--- |
| 27 | **D12** | **GPIO 12** | SPI Data (MOSI / SDA / SDI) | `TFT_MOSI` |
| 28 | **D13** | **GPIO 13** | SPI Clock (SCK / SCL) | `TFT_SCLK` |
| 26 | **D14** | **GPIO 14** | Chip Select | `TFT_CS` |
| 5 | **D4** | **GPIO 4** | Data / Command Control | `TFT_DC` |
| 4 | **D2** | **GPIO 2** | Hardware Reset | `TFT_RST` |
| 3 | **D15** | **GPIO 15** | Backlight Control | `TFT_BL` |

---

### 6. User Inputs & Control Interfaces

#### Primary Rotary Encoder (`Encoder #1`)
| Pin # | **Label** | **ESP32 Pin** | Function |
| :-: | :-: | :-: | :--- |
| 21 | **D32** | **GPIO 32** | Rotary Quadrature Phase A |
| 22 | **D33** | **GPIO 33** | Rotary Quadrature Phase B |
| 23 | **D27** | **GPIO 27** | Integrated Push Button |

#### Secondary / Optional Rotary Encoder (`Encoder #2`)
> **⚠️ Hardware Notice:** GPIO 34, 35, and 36 are input-only pins without internal pull-ups on the ESP32. You must add external **10kΩ pull-up resistors** connected to 3.3V on these lines.

| Pin # | **Label** | **ESP32 Pin** | Function |
| :-: | :-: | :-: | :--- |
| 19 | **D34** | **GPIO 34** | Rotary Quadrature Phase A *(External Pull-Up Required)* |
| 20 | **D35** | **GPIO 35** | Rotary Quadrature Phase B *(External Pull-Up Required)* |
| 17 | **VP** | **GPIO 36** | Integrated Push Button *(External Pull-Up Required)* |

#### Hardware Mode / DAC Switch
| Pin # | **Label** | **ESP32 Pin** | Function |
| :-: | :-: | :-: | :--- |
| 18 | **VN** | **GPIO 39** | Mode Sense Line *(External 10kΩ Pull-Up Required)* |