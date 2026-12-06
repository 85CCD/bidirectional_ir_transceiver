# Bidirectional IR Transceiver for Air Conditioners (ESPHome)

A compact bidirectional IR transceiver for air conditioners. It's build with ESPHome on a SEEED Studio Xiao ESP32-C5 and designed to integrate with Home Assistent. 

Normal IR blasters only send commands to an air conditioner leaving Home Assistant out of sync when someone used the physical remote. This setup both **transmits and receives** IR signals. It keeps the settings (like temperature) on your airco completely synced to Home Assistant. It also tracks whether the last command came from Home Assistant or the physical remote. There's one limitation of this device: if you set the temperature from Home Assistant, the temperature setting will be updated on the airco unit itself, but it won't change the set temperature displayed on the remote. 

## Features

* **Two-Way Sync:** Controls your Fujitsu AC ("fujitsu_general" platform) from Home Assistant and listens to the physical IR remote to update the settings in real-time.
* **Source Tracking:** Includes a custom template text sensor (`Airco last source`) that shows whether the AC was last adjusted via home assistant or the physical remote. 
* **Modern Hardware:** Built for the **XIAO ESP32-C5** using the `esp-idf` framework. 
* **Secure:** Uses Noise protocol encryption for the Home Assistant API and encrypted Over-The-Air (OTA) updates.

## Bill of Materials (BOM)

| Component | Description / Specs |
| :--- | :--- | 
| **Microcontroller** | Seeed Studio XIAO ESP32-C5 |
| **IR Receiver** | Open-Smart Infrared Receiver Module (38kHz, 940nm) |  
| **IR Transmitter** | IR LED 940nm - 5mm Clear |  
| **Transistor** | NPN Transistor BC547 |  
| **Resistors** | 1kΩ (Base) & 22Ω (LED) | 
| **PCB** | Prototype PCB 5cm × 7cm  |  
| **Wiring** | DuPont Jumper Wires  |  

## Pinout & Wiring

### XIAO ESP32-C5 Connections:
I've used the C5 because I wanted to have 5Ghz wifi capability, you could use pretty much any ESP32 here. 

| Component | XIAO Pin | ESP32 GPIO | Connection Details |
| :--- | :--- | :--- | :--- |
| **IR Transmitter** | `D0` | `GPIO1` | Signal to 1kΩ resistor → Base of BC547 |
| **IR Receiver** | `D1` | `GPIO0` | Signal pin (S/DAT), inverted input with internal pull-up |
| **Power / Ground** | 5V / 3V3 & GND | — | 5V for IR LED circuit; 3V3 for IR Receiver module |

<img width="2016" height="976" alt="all_together" src="https://github.com/user-attachments/assets/6a787729-1370-4c0b-990d-bf2cab4277a8" />

### IR Transmitter Schematic (Perfboard):
We're using a transistor to switch the LED to protect GPIO1. Whenever GPIO1 becomes active it will switch the transistor, which will turn the LED on. The 22Ω resistor is used to limit current to the LED. The 1kΩ resistor is used to limit current from GPIO1. All the parts are soldered to a small PCB, see picture below. 

```text
  5V (XIAO) ────[ 22Ω ]────►|───────┐  (IR LED 940nm: Anode + to Cathode -)
                         IR LED     │
                                    ▼  Collector (C)
  D0 (GPIO1) ───[ 1kΩ ]─────────►| BC547  (Base = B)
                                    │
                                    ▼  Emitter (E)
  GND (XIAO) ───────────────────────┴── GND
```
<img width="779" height="788" alt="IR_emitter" src="https://github.com/user-attachments/assets/b83023c1-eaed-4e35-b2c8-fc82f192cb59" />


### IR Receiver Schematic (Open-Smart IR Module):
This is a basic 38kHz 940nm receiver. As you can see on the picture it has three receivers for wide angle IR reception. It connects using three wires: 3,3v, ground and SIGNAL wire. There was no header soldered to my module so I couldn't use the jumper wires, and instead chose to solder the wires directly to the PCB. 

```text
  Open-Smart IR Receiver          Seeed Studio XIAO ESP32-C5
  ┌────────────────────┐          ┌────────────────────────┐
  │ GND  	       ├─────────►│ GND                    │
  │ VCC                ├─────────►│ 3V3                    │
  │ SIG                ├─────────►│ D1 (GPIO0)             │
  └────────────────────┘          └────────────────────────┘
```

<img width="589" height="553" alt="IR_receiver" src="https://github.com/user-attachments/assets/87a2c32b-2519-4446-abd3-855382b7479d" />


## Setup & Installation

### 1: Configure secrets 
Create or update your secrets.yaml file in your ESPHome root directory with the following entries:

```yaml
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"
airco_api_key: "YOUR_32_BYTE_BASE64_ENCRYPTION_KEY"
```

### 2. Flash to Device
1. Copy `airco-woonkamer.yaml` into your ESPHome configuration folder.
2. Adjust the target AC platform if you are not using a Fujitsu (currently set to "fujitsu_general").
3. Compile and upload to your ESP32 using ESPHome.




## How Source Tracking Works
When Home Assistant sends an IR command, the transceiver inevitably picks up its own transmission. To prevent false triggers:
1. Every incoming raw IR signal logs the current uptime (millis()) to a global variable (last_ir_time) and sets the source sensor to Airco remote.
2. When the climate entity updates (on_state), it checks if more than 1000ms have passed since the last raw IR reception. If so, it identifies the change as originating from Home Assistant.

## On the naming of this project
*"Bidirectional Transceiver"* sounds like a classic pleonasm (like saying *"ATM machine"* or *"PIN number"*—a transceiver by definition both transmits and receives). Technically, this little box is actually a **four-lane bridge between three devices** (Home Assistant, the AC, and the physical remote) using two transceivers—one on WiFi and one on Infrared:
```text
Home Assistant ──(WiFi RX)──► [ ESP32-C5 ] ──(IR TX)──► Fujitsu AC
Home Assistant ◄──(WiFi TX)── [ ESP32-C5 ] ◄──(IR RX)── Physical Remote
```
Since dumb IR air conditioners don't talk back, the ESP32 has to eavesdrop on the remote while speaking for Home Assistant. So while the grammar police might frown, the hardware earns the title!








However, since dumb IR air conditioners don't actually talk back, this device acts as a two-way bridge: **transmitting** to the AC while **receiving** from the physical remote and **syncing** Home Assistant. So the name stays!
