# 📌 System Pinout Mapping

Below is the complete hardware pin allocation for the **30-pin ESP32 DevKit v1**. 

> **Note:** The shared SPI bus configuration allows both the GC9A01 and ST7735 displays to coexist without software conflicts, while maintaining full hardware I2S separation for simultaneous audio output and MEMS recording.

---

# 📌 Complete System Pinout & Interconnect Table

Below is the exhaustive, component-by-component wiring guide for every module and pin in the system, including power rails, ground connections, and hardware logic pins.

---

### 1. ESP32 DevKit v1 Board (30-Pin Core)

| Pin # | **Label** | **ESP32 Pin** | Connected To / Function |
| :-: | :-: | :-: | :--- |
| 1 | **3V3** | **3V3** | **3.3V System Power Rail** (Powers OLED, TFTs, INMP441, Encoders, Pull-ups) |
| 2 | **GND** | **GND** | **System Ground Rail** |
| 3 | **D15** | **GPIO 15** | TFT Displays — Backlight Control (`TFT_BL`) |
| 4 | **D2** | **GPIO 2** | TFT Displays — Hardware Reset (`TFT_RST`) |
| 5 | **D4** | **GPIO 4** | TFT Displays — Data/Command (`TFT_DC`) |
| 6 | **RX2** | **GPIO 16** | *Unused / Reserved* |
| 7 | **TX2** | **GPIO 17** | DACs — I2S Data Out (`I2S_DOUT_PIN`) |
| 8 | **D5** | **GPIO 5** | *Unused / Reserved* |
| 9 | **D18** | **GPIO 18** | INMP441 MEMS Mic — Serial Clock (`I2S_MIC_SCK`) |
| 10 | **D19** | **GPIO 19** | INMP441 MEMS Mic — Word Select (`I2S_MIC_WS`) |
| 11 | **D21** | **GPIO 21** | OLED Display — I2C SDA (`SDA`) |
| 12 | **RX0** | **GPIO 3** | *USB Serial RX (Reserved)* |
| 13 | **TX0** | **GPIO 1** | *USB Serial TX (Reserved)* |
| 14 | **D22** | **GPIO 22** | OLED Display — I2C SCL (`SCL`) |
| 15 | **D23** | **GPIO 23** | INMP441 MEMS Mic — Serial Data In (`I2S_MIC_SD`) |
| 16 | **EN** | **EN** | ESP32 Reset Switch |
| 17 | **VP** | **GPIO 36** | Encoder #2 — Push Button (`SW2`) *(Needs external 10kΩ to 3.3V)* |
| 18 | **VN** | **GPIO 39** | 6-Pin Toggle Switch — DAC Mode Sensing *(Needs external 10kΩ to 3.3V)* |
| 19 | **D34** | **GPIO 34** | Encoder #2 — Phase A (`ENC2_A`) *(Needs external 10kΩ to 3.3V)* |
| 20 | **D35** | **GPIO 35** | Encoder #2 — Phase B (`ENC2_B`) *(Needs external 10kΩ to 3.3V)* |
| 21 | **D32** | **GPIO 32** | Encoder #1 — Phase A (`ENC1_A`) |
| 22 | **D33** | **GPIO 33** | Encoder #1 — Phase B (`ENC1_B`) |
| 23 | **D27** | **GPIO 27** | Encoder #1 — Push Button (`SW1`) |
| 24 | **D26** | **GPIO 26** | DACs — I2S Bit Clock (`I2S_BCK_PIN`) |
| 25 | **D25** | **GPIO 25** | DACs — I2S Left/Right Clock (`I2S_LRC_PIN`) |
| 26 | **D14** | **GPIO 14** | TFT Displays — Chip Select (`TFT_CS`) |
| 27 | **D12** | **GPIO 12** | TFT Displays — SPI Data / MOSI (`TFT_MOSI`) |
| 28 | **D13** | **GPIO 13** | TFT Displays — SPI Clock / SCK (`TFT_SCLK`) |
| 29 | **GND** | **GND** | **System Ground Rail** |
| 30 | **VIN** | **VIN** | **Main 5V Power Input Rail** (Powers MAX98357A & PCM5102A) |

---

### 2. Audio Subsystem

#### MAX98357A Amp / DAC Module
| Module Pin | Connection | Notes |
| :--- | :--- | :--- |
| **VIN / VCC** | **VIN (5V Rail)** *(via 6-pin Switch)* | Powered by 5V rail when switch is engaged |
| **GND** | **GND** | Common System Ground |
| **LRC** | **GPIO 25** | `I2S_LRC_PIN` (Shared with PCM5102A) |
| **BCLK** | **GPIO 26** | `I2S_BCK_PIN` (Shared with PCM5102A) |
| **DIN** | **GPIO 17** | `I2S_DOUT_PIN` (Shared with PCM5102A) |
| **GAIN** | **GND / 3V3 / Float** | Configures gain (12dB if connected to GND) |
| **SD / MODE**| **VIN / Float** | Shutdown pin; tie to VIN for active stereo fold |

#### PCM5102A Board Option
| Module Pin | Connection | Notes |
| :--- | :--- | :--- |
| **VCC** | **3.3V / 5V Rail** *(via 6-pin Switch)* | Powered when switch is set to PCM mode |
| **GND** | **GND** | Common System Ground |
| **BCK** | **GPIO 26** | `I2S_BCK_PIN` (Shared with MAX98357A) |
| **DIN** | **GPIO 17** | `I2S_DOUT_PIN` (Shared with MAX98357A) |
| **LCK / LRCK**| **GPIO 25** | `I2S_LRC_PIN` (Shared with MAX98357A) |
| **SCK** | **GND** | System Clock tied to GND for internal PLL generation |

#### INMP441 MEMS Microphone (14mm Circular PCB)
| Module Pin | Connection | Notes |
| :--- | :--- | :--- |
| **VDD** | **3V3 Rail** | 3.3V Logic & Power |
| **GND** | **GND** | Common System Ground |
| **SD** | **GPIO 23** | `I2S_MIC_SD` |
| **SCK** | **GPIO 18** | `I2S_MIC_SCK` |
| **WS** | **GPIO 19** | `I2S_MIC_WS` |
| **L/R** | **3V3 Rail** | **Tied directly to VCC / 3.3V** to set Right Channel output |

# 📌 MPR121 Touch Controller (I2C)

| Module Pin | Connection | Notes |
| :--- | :--- | :--- |
| **VDD** | **3V3 Rail** | 3.3V Logic & Power |
| **GND** | **GND** | Common System Ground |
| **SCL** | **GPIO 4** | Dedicated Software I2C Clock |
| **SDA** | **GPIO 21** | Shared I2C Data Line |
| **IRQ** | **GPIO 5** | Active-low Touch Interrupt |
| **ADDR** | **GND** | Sets I2C Address to `0x5A` |

### 3. Displays

#### 0.96" SSD1306 OLED (I2C)
| Module Pin | Connection | Notes |
| :--- | :--- | :--- |
| **VCC** | **3V3 Rail** | Power supply |
| **GND** | **GND** | Common System Ground |
| **SCL** | **GPIO 22** | I2C Clock |
| **SDA** | **GPIO 21** | I2C Data |

# 📌 GC9A01 1.28" Round TFT / ST7735 0.96" TFT (Shared SPI)

| Module Pin | Connection | Notes |
| :--- | :--- | :--- |
| **VCC** | **3V3 Rail** | Display Logic & Power |
| **GND** | **GND** | Common System Ground |
| **SCL / SCK**| **GPIO 13** | `TFT_SCLK` (Shared SPI Bus) |
| **SDA / MOSI**| **GPIO 12** | `TFT_MOSI` (Shared SPI Bus) |
| **CS** | **GPIO 14** | `TFT_CS` (Chip Select) |
| **DC / RS** | **GPIO 16** | `TFT_DC` (Data / Command) *(Moved to RX2)* |
| **RES / RST**| **GPIO 2** | `TFT_RST` (Hardware Reset) |
| **BLK / LED**| **GPIO 15** | `TFT_BL` (Backlight Control) |

### 4. Control & Interface Switches

#### Rotary Encoder #1 (Primary)
| Module Pin | Connection | Notes |
| :--- | :--- | :--- |
| **VCC** | **3V3 Rail** | Logic High supply |
| **GND** | **GND** | Common System Ground |
| **CLK / A** | **GPIO 32** | Encoder Channel A |
| **DT / B**  | **GPIO 33** | Encoder Channel B |
| **SW**      | **GPIO 27** | Integrated Push Button (Uses ESP32 internal pull-up) |

#### Rotary Encoder #2 (Secondary / Optional)
| Module Pin | Connection | Notes |
| :--- | :--- | :--- |
| **VCC** | **3V3 Rail** | Logic High supply |
| **GND** | **GND** | Common System Ground |
| **CLK / A** | **GPIO 34** | **External 10kΩ pull-up to 3.3V required** |
| **DT / B**  | **GPIO 35** | **External 10kΩ pull-up to 3.3V required** |
| **SW**      | **GPIO 36** | **External 10kΩ pull-up to 3.3V required** |

#### 6-Pin DPDT Toggle Switch (Power & DAC Mode Routing)
| Switch Pin | Connection | Function |
| :--- | :--- | :--- |
| **Pin 1 (Pole 1 In)** | **VIN (5V Rail)** | Main 5V Power Input |
| **Pin 2 (Throw 1A)**  | **MAX98357A VIN** | Power line to MAX98357A |
| **Pin 3 (Throw 1B)**  | **PCM5102A VCC** | Power line to PCM5102A |
| **Pin 4 (Pole 2 In)** | **GPIO 39** | **ESP32 Sense Pin** *(External 10kΩ pull-up to 3.3V)* |
| **Pin 5 (Throw 2A)**  | **GND** | Pulls GPIO 39 LOW when MAX mode is active |
| **Pin 6 (Throw 2B)**  | **NC (Disconnected)** | Allows GPIO 39 to float HIGH (via pull-up) when PCM mode is active |

