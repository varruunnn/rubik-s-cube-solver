# 🧩 Rubik's Cube Solver

An automated Rubik's Cube solving system that bridges computer vision, web-based manual configuration, algorithmic solving, and microcontroller-driven hardware execution.

---

## ✨ Features

* **📷 Automated Color Scanning:** Detects the current sticker colors of each face of the Rubik's Cube (`Color scanner and solution`).
* **🎨 Manual Color Selector:** Allows users to manually input or correct cube face colors (`Manual color selector`).
* **🌐 Web Interface & Format Conversion:** Provides an interactive web UI (`web interface`) and translates cube states into standard solver formats (`Web format conversion and solution`).
* **🎯 Custom Pattern Generation:** Supports solving or scrambling the cube into custom target patterns (`Custom Pattern`).
* **🔄 Moves Mapping & Arduino Execution:** Maps standard cube notation (e.g., `U`, `D`, `L`, `R`, `F`, `B`) to physical motor/servo sequences (`Moves Mapping`) and executes them via Arduino (`ARDUNI LOGIC`).

---

## 📁 Project Structure

```text
rubik-s-cube-solver-main/
├── ARDUNI LOGIC                       # Microcontroller firmware for controlling motors/servos
├── Color scanner and solution         # Camera-based color detection and solving logic
├── Manual color selector              # UI/script for manual cube state entry
├── web interface                      # Frontend interface for interacting with the solver
├── Web format conversion and solution # Translates web UI state into solver-compatible strings
├── Moves Mapping                      # Maps standard Rubik's notation to hardware actuator steps
├── Custom Pattern                     # Logic for generating/solving toward custom cube patterns
└── README.md                          # Project documentation
```

---

## ⚙️ How It Works

1. **State Capture:** Input the scrambled cube state either automatically using the **Color Scanner** or manually through the **Manual Color Selector / Web Interface**.
2. **Format Conversion & Solving:** The captured colors are converted into a standardized cube representation, and the solving algorithm computes the optimal move sequence (either to a solved state or a **Custom Pattern**).
3. **Moves Mapping:** Standard Rubik's Cube moves are translated into hardware-specific motor commands.
4. **Physical Execution:** The move sequence is sent to the Arduino, where the **Arduino Logic** drives the actuators to physically solve the cube.

---

## 🚀 Getting Started

### Prerequisites
* **Hardware:** Arduino board (e.g., Uno/Mega), motors/servos, power supply, and a camera/webcam (if using the color scanner).
* **Software:** 
  * [Arduino IDE](https://www.arduino.cc/en/software)
  * Python 3.x (with OpenCV / solver dependencies, depending on your scanner/solver scripts)
  * A modern web browser (for the web interface)

### Setup & Usage
1. **Clone the repository:**
   ```bash
   git clone https://github.com/varruunnn/rubik-s-cube-solver.git
   cd rubik-s-cube-solver
   ```
2. **Upload Arduino Firmware:**
   * Open `ARDUNI LOGIC` in the Arduino IDE (rename with a `.ino` extension if needed).
   * Select your board and COM port, then click **Upload**.
3. **Run the Solver / Web Interface:**
   * Launch the `web interface` in your browser or run the `Color scanner and solution` / `Manual color selector` script (add `.html` or `.py` extensions as appropriate for your environment).
   * Connect to the Arduino serial port and execute the generated solution moves.

---

## 💡 Tip for Repository Organization
Consider adding file extensions (e.g., `.ino`, `.py`, `.html`) to the files in the repository so GitHub automatically applies syntax highlighting and makes them easier to open directly in IDEs.
