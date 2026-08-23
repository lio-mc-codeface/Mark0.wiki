v1.1 (didnt work)
+-------+-----------+-----------+-----------------------------------------------------------------------------------+
| Pin # |   Label   | ESP32 Pin | Function                                                                          |
+-------+-----------+-----------+-----------------------------------------------------------------------------------+
|   1   |    3V3    |    3V3    | 3.3V System Power Rail (Powers Screens, SD, MPR121, Encoder, Mic)                 |
|   2   |    GND    |    GND    | System Ground Rail                                                                |
|   3   |    D15    |  GPIO 15  | SPI Screen #2 — Chip Select (TFT2_CS - ST7789)                                    |
|   4   |    D2     |  GPIO 2   | TFT Displays — Shared Hardware Reset (TFT_RST)                                    |
|   5   |    D4     |  GPIO 4   | WS28xx LED Strip — Data Line (LED_DATA)                                           |
|   6   |    RX2    |  GPIO 16  | TFT Displays — Shared Data/Command (TFT_DC)                                       |
|   7   |    TX2    |  GPIO 17  | MAX98357A DAC — I2S Audio Data Out (I2S_DOUT_PIN)                                 |
|   8   |    D5     |  GPIO 5   | MPR121 Touch Controller — Active-Low Interrupt (IRQ)                              |
|   9   |    D18    |  GPIO 18  | Shared SPI Clock (TFT1_SCLK, TFT2_SCLK, SD_CLK)                                   |
|  10   |    D19    |  GPIO 19  | Shared SPI MISO (SD_MISO=DO)                                                      |
|  11   |    D21    |  GPIO 21  | Shared I2C Data Line (SDA) — OLED Screen #3 & MPR121                              |
|  12   |    RX0    |  GPIO 3   | Reserved — USB Serial RX                                                          |
|  13   |    TX0    |  GPIO 1   | Reserved — USB Serial TX                                                          |
|  14   |    D22    |  GPIO 22  | Shared I2C Clock Line (SCL) — OLED Screen #3 & MPR121                             |
|  15   |    D23    |  GPIO 23  | Shared SPI MOSI (TFT1_SDA, TFT2_MOSI, SD_MOSI=DI)                                |
|  16   |    EN     |    EN     | ESP32 Reset Switch                                                                |
|  17   |    VP     |  GPIO 36  | General Pushbutton #1 (BTN_1) (Input-only, needs ext. 10kΩ to 3.3V)               |
|  18   |    VN     |  GPIO 39  | 6-Pin Toggle Switch — DAC Mode Sensing (Input-only, needs ext. 10kΩ to 3.3V)      |
|  19   |    D34    |  GPIO 34  | Rotary Encoder — Pushbutton (ENC_SW) (Input-only, needs ext. 10kΩ to 3.3V)        |
|  20   |    D35    |  GPIO 35  | I2S MEMS Mic — Serial Data In (I2S_MIC_SD) (Input-only)                           |
|  21   |    D32    |  GPIO 32  | Rotary Encoder — Phase A (ENC_A)                                                  |
|  22   |    D33    |  GPIO 33  | Rotary Encoder — Phase B (ENC_B)                                                  |
|  23   |    D27    |  GPIO 27  | I2S MEMS Mic — Serial Clock (I2S_MIC_SCK)                                         |
|  24   |    D26    |  GPIO 26  | MAX98357A DAC — I2S Bit Clock (I2S_BCK_PIN)                                      |
|  25   |    D25    |  GPIO 25  | MAX98357A DAC — I2S Left/Right Clock (I2S_LRC_PIN)                                |
|  26   |    D14    |  GPIO 14  | SPI Screen #1 — Chip Select (TFT1_CS - GC9A01)                                    |
|  27   |    D12    |  GPIO 12  | I2S MEMS Mic — Word Select / L/R Clock (I2S_MIC_WS)                                |
|  28   |    D13    |  GPIO 13  | SD Card — Chip Select (SD_CS)                                                     |
|  29   |    GND    |    GND    | System Ground Rail                                                                |
|  30   |    VIN    |    VIN    | Main 5V Power Rail (Powers MAX98357A Amplifier & WS28xx LEDs)                     |
+-------+-----------+-----------+-----------------------------------------------------------------------------------+

v1

Pin # | Label | ESP32 Pin | Function
:-: | :-: | :-: | :---
1 | **3V3** | **3V3** | **3.3V System Power Rail (Powers Screens, SD, MPR121, Encoder, Mic)**
2 | **GND** | **GND** | **System Ground Rail**
3 | **D15** | **GPIO 15** | **SPI Screen #2 — Chip Select (TFT2_CS - ST7789)**
4 | **D2** | **GPIO 2** | **TFT Displays — Shared Hardware Reset (TFT_RST)**
5 | **D4** | **GPIO 4** | **WS28xx LED Strip — Data Line (LED_DATA)**
6 | **RX2** | **GPIO 16** | **TFT Displays — Shared Data/Command (TFT_DC)**
7 | **TX2** | **GPIO 17** | **MAX98357A DAC — I2S Audio Data Out (I2S_DOUT_PIN)**
8 | **D5** | **GPIO 5** | **MPR121 Touch Controller — Active-Low Interrupt (IRQ)**
9 | **D18** | **GPIO 18** | **Shared SPI Clock (TFT1_SCLK, TFT2_SCLK, SD_CLK)**
10 | **D19** | **GPIO 19** | **Shared SPI MISO (SD_MISO=DO)**
11 | **D21** | **GPIO 21** | **Shared I2C Data Line (SDA) — OLED Screen #3 & MPR121**
12 | **RX0** | **GPIO 3** | **Reserved — USB Serial RX**
13 | **TX0** | **GPIO 1** | **Reserved — USB Serial TX**
14 | **D22** | **GPIO 22** | **Shared I2C Clock Line (SCL) — OLED Screen #3 & MPR121**
15 | **D23** | **GPIO 23** | **Shared SPI MOSI (TFT1_SDA, TFT2_MOSI, SD_MOSI=DI)**
16 | **EN** | **EN** | **ESP32 Reset Switch**
17 | **VP** | **GPIO 36** | **General Pushbutton #1 (BTN_1) (Input-only, needs ext. 10kΩ to 3.3V)**
18 | **VN** | **GPIO 39** | **6-Pin Toggle Switch — DAC Mode Sensing (Input-only, needs ext. 10kΩ to 3.3V)**
19 | **D34** | **GPIO 34** | **General Pushbutton #2 (BTN_2) (Input-only, needs ext. 10kΩ to 3.3V)**
20 | **D35** | **GPIO 35** | **I2S MEMS Mic — Serial Data In (I2S_MIC_SD) (Input-only)**
21 | **D32** | **GPIO 32** | **Rotary Encoder — Phase A (ENC_A)**
22 | **D33** | **GPIO 33** | **Rotary Encoder — Phase B (ENC_B)**
23 | **D27** | **GPIO 27** | **I2S MEMS Mic — Serial Clock (I2S_MIC_SCK)**
24 | **D26** | **GPIO 26** | **MAX98357A DAC — I2S Bit Clock (I2S_BCK_PIN)**
25 | **D25** | **GPIO 25** | **MAX98357A DAC — I2S Left/Right Clock (I2S_LRC_PIN / Shared Mic WS)**
26 | **D14** | **GPIO 14** | **SPI Screen #1 — Chip Select (TFT1_CS - GC9A01)**
27 | **D12** | **GPIO 12** | **Rotary Encoder — Pushbutton (ENC_SW)**
28 | **D13** | **GPIO 13** | **SD Card — Chip Select (SD_CS)**
29 | **GND** | **GND** | **System Ground Rail**
30 | **VIN** | **VIN** | **Main 5V Power Rail (Powers MAX98357A Amplifier & WS28xx LEDs)**



V0

# 📌 System Pinout Mapping

Below is the complete hardware pin allocation for the **30-pin ESP32 DevKit v1**. 

> **Note:** The shared SPI bus configuration allows both the GC9A01 and ST7735 displays to coexist without software conflicts, while maintaining full hardware I2S separation for simultaneous audio output and MEMS recording.

---

# 📌 Complete System Pinout & Interconnect Table

Below is the exhaustive, component-by-component wiring guide for every module and pin in the system, including power rails, ground connections, and hardware logic pins.

---

# 📌 Complete System Pinout & Interconnect Table

Below is the exhaustive, component-by-component wiring guide for every module and pin in the system, including power rails, ground connections, and hardware logic pins.

---

### 1. ESP32 DevKit v1 Board (30-Pin Core)

| Pin # | **Label** | **ESP32 Pin** | Function |
| :-: | :-: | :-: | :--- |
| 1 | **3V3** | **3V3** | **3.3V System Power Rail** (Powers OLED, TFTs, INMP441, MPR121, Encoders) |
| 2 | **GND** | **GND** | **System Ground Rail** |
| 3 | **D15** | **GPIO 15** | TFT Displays — Backlight Control (`TFT_BL`) |
| 4 | **D2** | **GPIO 2** | TFT Displays — Hardware Reset (`TFT_RST`) |
| 5 | **D4** | **GPIO 4** | MPR121 Touch Controller — Dedicated Software I2C Clock (`SCL`) |
| 6 | **RX2** | **GPIO 16** | TFT Displays — Data/Command (`TFT_DC`) |
| 7 | **TX2** | **GPIO 17** | DACs — I2S Data Out (`I2S_DOUT_PIN`) |
| 8 | **D5** | **GPIO 5** | MPR121 Touch Controller — Active-Low Interrupt (`IRQ`) |
| 9 | **D18** | **GPIO 18** | INMP441 MEMS Mic — Serial Clock (`I2S_MIC_SCK`) |
| 10 | **D19** | **GPIO 19** | INMP441 MEMS Mic — Word Select (`I2S_MIC_WS`) |
| 11 | **D21** | **GPIO 21** | Shared I2C Data Line — OLED & MPR121 (`SDA`) |
| 12 | **RX0** | **GPIO 3** | *USB Serial RX (Reserved)* |
| 13 | **TX0** | **GPIO 1** | *USB Serial TX (Reserved)* |
| 14 | **D22** | **GPIO 22** | OLED Display — I2C Clock (`SCL`) |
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
| Pin # | **Label** | **ESP32 Pin** | Function |
| :-: | :-: | :-: | :--- |
| -- | **VIN / VCC** | **VIN** | Powered by 5V rail via 6-pin Switch |
| 2 | **GND** | **GND** | Common System Ground |
| 25 | **LRC** | **GPIO 25** | `I2S_LRC_PIN` (Shared with PCM5102A) |
| 24 | **BCLK** | **GPIO 26** | `I2S_BCK_PIN` (Shared with PCM5102A) |
| 7 | **DIN** | **GPIO 17** | `I2S_DOUT_PIN` (Shared with PCM5102A) |
| -- | **GAIN** | -- | Configures gain (GND = 12dB) |
| -- | **SD / MODE** | -- | Tie to VIN for active stereo fold |

#### PCM5102A Board Option
| Pin # | **Label** | **ESP32 Pin** | Function |
| :-: | :-: | :-: | :--- |
| -- | **VCC** | -- | Powered via 6-pin Switch (3.3V or 5V rail) |
| 2 | **GND** | **GND** | Common System Ground |
| 24 | **BCK** | **GPIO 26** | `I2S_BCK_PIN` (Shared with MAX98357A) |
| 7 | **DIN** | **GPIO 17** | `I2S_DOUT_PIN` (Shared with MAX98357A) |
| 25 | **LCK / LRCK** | **GPIO 25** | `I2S_LRC_PIN` (Shared with MAX98357A) |
| -- | **SCK** | **GND** | System Clock tied to GND for internal PLL generation |
| -- | **H1L (FORMAT)** | **GND (L)** | Set data format to Standard I2S |
| -- | **H2L (DEMP)** | **GND (L)** | Turn off De-emphasis filtering |
| -- | **H3L (XSMT / Mute)** | **3.3V (H)** | Disable soft mute (Unmuted audio output) |
| -- | **H4L (FMT Select)** | **GND (L)** | Enable normal internal clock operation |

#### INMP441 MEMS Microphone (14mm Circular PCB)
| Pin # | **Label** | **ESP32 Pin** | Function |
| :-: | :-: | :-: | :--- |
| 1 | **VDD** | **3V3** | 3.3V Logic & Power |
| 2 | **GND** | **GND** | Common System Ground |
| 15 | **SD** | **GPIO 23** | `I2S_MIC_SD` |
| 9 | **SCK** | **GPIO 18** | `I2S_MIC_SCK` |
| 10 | **WS** | **GPIO 19** | `I2S_MIC_WS` |
| 1 | **L/R** | **3V3** | Tied directly to VCC / 3.3V to set Right Channel output |

---

### 3. Displays & Touch Subsystem

#### MPR121 Touch Controller (I2C)
| Pin # | **Label** | **ESP32 Pin** | Function |
| :-: | :-: | :-: | :--- |
| 1 | **VDD** | **3V3** | 3.3V Logic & Power |
| 2 | **GND** | **GND** | Common System Ground |
| 5 | **SCL** | **GPIO 4** | Dedicated Software I2C Clock |
| 11 | **SDA** | **GPIO 21** | Shared Hardware I2C Data Line |
| 8 | **IRQ** | **GPIO 5** | Active-Low Touch Interrupt |
| -- | **ADDR** | **GND** | Sets I2C Address to 0x5A |

#### 0.96" SSD1306 OLED (I2C)
| Pin # | **Label** | **ESP32 Pin** | Function |
| :-: | :-: | :-: | :--- |
| 1 | **VCC** | **3V3** | 3.3V System Power Supply |
| 2 | **GND** | **GND** | Common System Ground |
| 14 | **SCL** | **GPIO 22** | Hardware I2C Clock |
| 11 | **SDA** | **GPIO 21** | Shared Hardware I2C Data Line |

#### GC9A01 1.28" Round TFT / ST7735 0.96" TFT (Shared SPI)
| Pin # | **Label** | **ESP32 Pin** | Function |
| :-: | :-: | :-: | :--- |
| 1 | **VCC** | **3V3** | Display Logic & Power |
| 2 | **GND** | **GND** | Common System Ground |
| 28 | **SCL / SCK** | **GPIO 13** | `TFT_SCLK` (Shared SPI Bus) |
| 27 | **SDA / MOSI** | **GPIO 12** | `TFT_MOSI` (Shared SPI Bus) |
| 26 | **CS** | **GPIO 14** | `TFT_CS` (Chip Select) |
| 6 | **DC / RS** | **GPIO 16** | `TFT_DC` (Data / Command) |
| 4 | **RES / RST** | **GPIO 2** | `TFT_RST` (Hardware Reset) |
| 3 | **BLK / LED** | **GPIO 15** | `TFT_BL` (Backlight Control) |

---

### 4. Control & Interface Switches

#### Rotary Encoder #1 (Primary)
| Pin # | **Label** | **ESP32 Pin** | Function |
| :-: | :-: | :-: | :--- |
| 1 | **VCC** | **3V3** | Logic High Supply |
| 2 | **GND** | **GND** | Common System Ground |
| 21 | **CLK / A** | **GPIO 32** | Encoder Channel A |
| 22 | **DT / B** | **GPIO 33** | Encoder Channel B |
| 23 | **SW** | **GPIO 27** | Integrated Push Button (Uses ESP32 internal pull-up) |

#### Rotary Encoder #2 (Secondary / Optional)
| Pin # | **Label** | **ESP32 Pin** | Function |
| :-: | :-: | :-: | :--- |
| 1 | **VCC** | **3V3** | Logic High Supply |
| 2 | **GND** | **GND** | Common System Ground |
| 19 | **CLK / A** | **GPIO 34** | Encoder Channel A *(External 10kΩ pull-up required)* |
| 20 | **DT / B** | **GPIO 35** | Encoder Channel B *(External 10kΩ pull-up required)* |
| 17 | **SW** | **GPIO 36** | Integrated Push Button *(External 10kΩ pull-up required)* |

#### 6-Pin DPDT Toggle Switch (Power & DAC Mode Routing)
| Pin # | **Label** | **ESP32 Pin** | Function |
| :-: | :-: | :-: | :--- |
| 30 | **Pin 1 (Pole 1 In)** | **VIN** | Main 5V Power Input Rail |
| -- | **Pin 2 (Throw 1A)** | -- | Power line routed to MAX98357A VIN |
| -- | **Pin 3 (Throw 1B)** | -- | Power line routed to PCM5102A VCC |
| 18 | **Pin 4 (Pole 2 In)** | **GPIO 39** | ESP32 Mode Sense Line *(External 10kΩ pull-up required)* |
| 2 | **Pin 5 (Throw 2A)** | **GND** | Pulls GPIO 39 LOW when MAX mode is active |
| -- | **Pin 6 (Throw 2B)** | -- | Disconnected; allows GPIO 39 to float HIGH for PCM mode |


#### SD card
<img width="438" height="488" alt="image" src="https://github.com/user-attachments/assets/c5f898d4-72ad-4e07-9056-e0ad96d515d6" />

Full-Size SD Pin # | SD Card Label | SPI Function | Connection Target
:-: | :-: | :-: | :---
1 | **CD/DAT3** | **CS** | **GPIO 5** (Dedicated SD CS)
2 | **CMD** | **DI (MOSI)** | **SDA Header Pin / GPIO 12** (Shared MOSI)
3 | **VSS1** | **GND** | **GND Header Pin**
4 | **VDD** | **3.3V** | **3.3V VCC Header Pin (DO NOT USE 5V!)**
5 | **CLK** | **SCLK** | **SCL Header Pin / GPIO 13** (Shared SCK)
6 | **VSS2** | **GND** | **GND Header Pin**
7 | **DAT0** | **DO (MISO)** | **GPIO 4 Pin** (Dedicated MISO)
8 | **DAT1** | **NC** | Not Connected
9 | **DAT2** | **NC** | Not Connected

