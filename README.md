# QuickEst
QuickEst estimates the development effort for software projects, helping teams forecast resources and timelines with greater accuracy and reliability.

## Installation and Configuration

### 1. Prerequisites
- **Python:** Version **3.10.14** (other versions may work but are not tested). [Download Python](https://www.python.org/downloads/).
- **Screen resolution:** Minimum **2560x1600** for optimal user experience.

---

### 2. Installation (Windows, Linux, macOS via Terminal)

1. **Install Python**
   Ensure Python 3.10.14 is installed:
   ```bash
   python --version
   ```
   If not, download it from [python.org](https://www.python.org/downloads/).

2. **Set up a virtual environment**
   ```bash
   python -m venv venv
   ```
   Activate it:
   - **Linux/macOS:**  
     ```bash
     source venv/bin/activate
     ```
   - **Windows:**  
     ```powershell
     .\venv\Scripts\activate
     ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   python main.py
   ```

---

### 3. Installation on macOS (Executable, arm64 only)

1. **Move the app**
   - Open `QuickEst.dmg` and drag the app into the **Applications** folder.
   - Double-click the app to start verification.

2. **Allow the app in Security settings**
   - Go to **Apple Menu → System Settings → Privacy & Security**.
   - When the app stops bouncing in the Dock, look for the “Open Anyway” option in the **Security** section.
   - If it doesn’t appear, right-click the app → **Force Quit** → try again.
   - Click **Open Anyway** and confirm.

For more details, see [Apple’s support article](https://support.apple.com/en-us/102445#:~:text=Change%20the%20app%20security%20settings...).

---

### 4. Notes
- Linux and Windows support is expected but not extensively tested.
- Lower resolutions than **2560x1600** may affect UI rendering.
- For issues, contact: **quickest.app.info@gmail.com**.

With these steps, we hope you can successfully install and configure our application on your preferred operating system. We appreciate your patience and understanding as we continue to improve the compatibility and functionality of our tool.
