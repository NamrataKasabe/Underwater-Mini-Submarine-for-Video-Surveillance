#Underwater-Mini-Submarine-for-Video-Surveillance

UNDERWATER MINI SUBMARINE FOR VIDEO SURVEILLANCE

ESP32-Based Wi-Fi Controlled Underwater ROV

---

1. COMPONENTS REQUIRED

Sr. No.| Component| Quantity
1| ESP32 Development Board| 1
2| L298N Motor Driver Module| 2
3| DC Underwater Thrusters| 3
4| 7.4V Li-ion Battery| 1
5| Buck Converter| 1
6| Action Camera| 1
7| Waterproof Transparent Enclosure| 1
8| Connecting Wires| As required
9| Waterproof Cable Glands| As required
10| Mounting Brackets| As required
11| Waterproof Sealant| As required
12| Propeller Guards| As required

Approximate project cost: ₹8,600.

---

2. HARDWARE ARRANGEMENT

The submarine consists of three propulsion motors:

- Left horizontal thruster: forward and backward propulsion.
- Right horizontal thruster: forward and backward propulsion.
- Vertical thruster: upward and downward propulsion.

The two horizontal motors are mounted on opposite sides of the frame. The vertical motor is mounted underneath the frame.

The action camera is mounted in a position that provides a clear view of the underwater surroundings.

The ESP32 and motor driver circuits are installed inside the waterproof electronics enclosure.

---

3. ELECTRICAL CONNECTIONS

3.1 ESP32 to L298N Motor Driver 1

The following is a proposed GPIO allocation for a reproducible implementation.

ESP32| L298N Driver 1
GPIO 26| IN1
GPIO 27| IN2
GPIO 25| IN3
GPIO 33| IN4
GND| GND

Motor connections:

L298N| Motor
OUT1| Left thruster terminal 1
OUT2| Left thruster terminal 2
OUT3| Right thruster terminal 1
OUT4| Right thruster terminal 2

3.2 ESP32 to L298N Motor Driver 2

ESP32| L298N Driver 2
GPIO 14| IN1
GPIO 12| IN2
GND| GND

Motor connections:

L298N| Motor
OUT1| Vertical thruster terminal 1
OUT2| Vertical thruster terminal 2

Unused motor-driver outputs must remain disconnected.

3.3 Power Supply Connections

The 7.4V battery supplies the motor power circuit.

Battery / Power Circuit| Connection
Battery positive| Fused motor power distribution
Battery negative| Common power ground
Motor supply positive| L298N motor supply terminal
Motor supply negative| L298N GND
Regulated 5V supply| ESP32 VIN/5V input, if supported by the board
Regulated logic supply| L298N logic supply, according to module requirements
ESP32 GND| Common ground

Important electrical precautions:

1. Never connect the battery directly to the ESP32 3.3V pin.
2. Verify the output voltage of the buck converter with a multimeter before connecting the ESP32.
3. Check the L298N module's onboard 5V regulator and jumper configuration before supplying external logic power.
4. Use a fuse and a battery protection system appropriate for the battery pack.
5. Verify that the thruster current is within the L298N's practical current and thermal limits. L298N modules may be unsuitable for high-current underwater thrusters.
6. Test the circuit without propellers before operating it.
7. Do not power motors through the ESP32 board.

Note: The pin allocation above is a proposed wiring plan, not a verified copy of the original prototype's wiring.

---

4. MOTOR CONTROL LOGIC

The three motors are controlled using the ESP32 and L298N motor drivers.

Command| Left Motor| Right Motor| Vertical Motor
Forward| Forward| Forward| OFF
Backward| Reverse| Reverse| OFF
Left| Reverse| Forward| OFF
Right| Forward| Reverse| OFF
Up| OFF| OFF| Forward
Down| OFF| OFF| Reverse
Stop| OFF| OFF| OFF

If the physical thrusters are mounted in opposite orientations, motor polarity or software direction mapping must be adjusted during testing.

---

5. ESP32 PROGRAMMING

Software Required

- Arduino IDE
- ESP32 Board Package
- USB data cable
- ESP32 development board

Programming Procedure

1. Install Arduino IDE.
2. Open Arduino IDE.
3. Open Preferences.
4. Add the ESP32 board package URL.
5. Open Boards Manager.
6. Search for ESP32.
7. Install the Espressif ESP32 package.
8. Connect the ESP32 using USB.
9. Select the correct ESP32 board.
10. Select the appropriate COM port.
11. Upload the firmware.
12. Open Serial Monitor to check the Wi-Fi status.

The firmware must implement:

- Wi-Fi access point creation.
- HTTP server initialization.
- Directional command handling.
- GPIO output control.
- Motor stopping when a stop command is received.
- A failsafe that stops motors when control communication is lost.

---

6. WEB-BASED CONTROL INTERFACE

The smartphone interface is hosted by the ESP32.

Interface Development

The web interface uses:

- HTML for page structure.
- CSS for layout and styling.
- JavaScript for button interaction and sending commands.

Interface Controls

Button| Command
UP| Forward
DOWN| Backward
LEFT| Left
RIGHT| Right
ASCEND| Upward movement
DESCEND| Downward movement
STOP| Stop all thrusters

Web Interface Working

1. The ESP32 creates a Wi-Fi access point.
2. The smartphone connects to the ESP32 network.
3. The operator opens the ESP32's local IP address in a browser.
4. The control webpage loads.
5. When a button is pressed, JavaScript sends an HTTP request to the ESP32.
6. The ESP32 processes the requested command.
7. The GPIO pins control the L298N motor drivers.
8. The corresponding thrusters operate.

The web interface and firmware must use matching HTTP endpoint names and command values.

---

7. WATERPROOF ENCLOSURE ASSEMBLY

1. Select a transparent waterproof enclosure of sufficient size.
2. Place the ESP32 and motor drivers inside.
3. Mount the battery separately in a protected and secured compartment.
4. Route motor cables through appropriately rated waterproof cable glands.
5. Seal all cable entry points.
6. Secure the enclosure to the submarine frame.
7. Mount the horizontal thrusters on the left and right sides.
8. Mount the vertical thruster underneath.
9. Install the action camera.
10. Check the balance and buoyancy of the assembled vehicle.
11. Perform a leak test before installing powered electronics.

Safety: A transparent plastic box is not automatically pressure-rated. Use an enclosure designed and tested for the intended underwater depth. Do not operate an ordinary sealed electronics box at depth without pressure testing.

---

8. POWER SUPPLY

The system uses a 7.4V Li-ion battery.

The battery provides power to the motor-driver supply circuit. A buck converter provides regulated voltage for the electronics as required.

Before assembly:

- Check battery polarity.
- Measure battery voltage.
- Verify buck converter output.
- Check common ground connections.
- Confirm that all components receive their rated supply voltage.
- Confirm that the battery can safely supply the combined motor current.

---

9. TESTING PROCEDURE

Test 1: ESP32

- Connect the ESP32 to the computer.
- Upload the program.
- Check whether the Wi-Fi access point appears.

Test 2: Motor Driver

- Test each motor driver separately.
- Verify forward and reverse rotation.
- Check for excessive heating.

Test 3: Individual Thrusters

- Test the left thruster.
- Test the right thruster.
- Test the vertical thruster.

Test 4: Web Interface

- Connect a smartphone to the ESP32 Wi-Fi.
- Open the control webpage.
- Test every directional button.
- Check the STOP command.

Test 5: Waterproofing

- Perform an enclosure leak test without powered electronics.
- Inspect seals and cable glands.
- Check the enclosure after testing.

Test 6: Underwater Operation

- Begin in a shallow, controlled test environment.
- Use a tether and keep recovery access available.
- Check movement and stability.
- Record video using the action camera.

---

10. TROUBLESHOOTING

Problem| Possible Cause
ESP32 not connecting| Incorrect Wi-Fi settings or power supply
Motor not rotating| Wiring error or insufficient supply
Motor rotating in opposite direction| Motor polarity reversed
ESP32 restarting| Battery voltage drop or inadequate regulator
Driver overheating| Excessive motor current
Webpage not opening| Incorrect IP address or Wi-Fi connection
Thrusters not responding| Incorrect GPIO mapping or HTTP command mismatch
Water entering enclosure| Damaged seals or cable glands
Submarine tilting| Incorrect weight distribution or buoyancy

---

11. PROJECT FEATURES

- ESP32-based wireless control.
- Smartphone-operated web interface.
- Three-thruster propulsion arrangement.
- Forward and backward movement.
- Left and right turning.
- Upward and downward movement.
- Action-camera-based video recording.
- Waterproof electronics enclosure.

---

12. FUTURE IMPROVEMENTS

- Live video transmission.
- Depth measurement.
- Water-quality monitoring.
- Obstacle detection.
- Battery-level monitoring.
- Improved underwater communication.
- Automatic depth stabilization.

---

13. PROJECT DETAILS

Project Name: Underwater Mini Submarine for Video Surveillance

Project Type: Embedded Systems / IoT / Robotics

Microcontroller: ESP32

Motor Driver: L298N

Communication: Wi-Fi

Programming Platform: Arduino IDE

Control Interface: HTML, CSS and JavaScript

Power Source: 7.4V Li-ion Battery

Approximate Project Cost: ₹8,600

Institution: Government Polytechnic, Solapur

Academic Year: 2025–2026

---

14. REPOSITORY STRUCTURE

Underwater-Mini-Submarine/
│
├── README.md
│
├── Code/
│   └── submarine.ino
│
├── Web_Interface/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── Circuit_Diagram/
│   └── connections.png
│
├── Images/
│   ├── submarine.jpg
│   ├── internal-circuit.jpg
│   ├── motor-assembly.jpg
│   └── underwater-testing.jpg
│
└── Documentation/
    └── project-report.pdf

END OF DOCUMENTATION