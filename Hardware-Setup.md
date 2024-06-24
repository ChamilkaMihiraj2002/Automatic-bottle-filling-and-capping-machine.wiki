# Hardware Setup

## Components
- Arduino Mega
- Nema 17 Stepper Motor
- Servo Motor (SG90)
- Water Pump
- Flow Sensor
- Proximity Sensors
- Infrared (IR) Sensors
- LCD (LiquidCrystal_I2C)
- Keypad
- Buzzer
- Relays
- Conveyor Motor

## Wiring Diagram
Provide a detailed wiring diagram (a schematic image would be beneficial here).

## Pin Configuration
List the pin configuration for each component as per the code.

```markdown
### Pin Configuration
- **Proximity Sensor**: Pin 3
- **Start Point IR Sensor**: Pin 0
- **Bottle Check IR Sensor**: Pin 22
- **Cap Check IR Sensor**: Pin 2
- **Flow Sensor**: Pin 7
- **Buzzer**: Pin 24
- **Nema 17 Motor**
  - Step Pin: 5
  - Direction Pin: 6
  - Enable Pin: 4
- **Conveyor Motor**: Pin 9
- **Capper Motor**: Pin 10
- **Water Pump**: Pin 8
- **Servo Motor**: Pin 11
- **LCD**: Address 0x27, 16x2
- **Keypad**
  - Row Pins: 19, 18, 17, 16
  - Column Pins: 15, 14, 13, 12
