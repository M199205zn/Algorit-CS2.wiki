

### **Step 1: Download Python**
1. Open your web browser and go to the official Python website:  
   [https://www.python.org/](https://www.python.org/)

2. Navigate to the **Downloads** section, and the website will detect your operating system automatically. Click on the **"Download Python [version]"** button (e.g., "Download Python 3.11.5").

---

### **Step 2: Run the Installer**
1. Locate the downloaded file in your computer's **Downloads** folder (it will have a name like `python-3.x.x-amd64.exe`).

2. **Double-click** the installer to start the installation process.

---

### **Step 3: Customize Installation**
1. On the first screen:
   - **Check the box** that says **"Add Python to PATH"** (important for running Python from the command line).
   - Click on **"Customize Installation"** (optional) if you want to explore additional features.

2. On the **Optional Features** screen:
   - Ensure all options (like `pip`, `IDLE`, `tcl/tk`, and `Python test suite`) are checked.
   - Click **Next**.

3. On the **Advanced Options** screen:
   - You can select **"Install for all users"** (requires admin rights).
   - Optionally change the installation directory, or leave it as the default (`C:\Users\<YourUsername>\AppData\Local\Programs\Python`).

4. Click **Install** to start the installation process.

---

### **Step 4: Verify Installation**
1. Once the installation is complete, the installer will display a **"Setup was successful"** message. Click **Close**.

2. Open the **Command Prompt**:
   - Press `Windows + R`, type `cmd`, and hit Enter.
   
3. Verify Python installation by typing the following commands:
   - Check the Python version:
     ```cmd
     python --version
     ```
     It should return the installed version (e.g., `Python 3.11.5`).

   - Check if `pip` (Python's package manager) is installed:
     ```cmd
     pip --version
     ```
     It should return the version of `pip` (e.g., `pip 23.0.1`).

---

### **Step 5: Test Python**
1. In the Command Prompt, enter the Python interactive shell:
   ```cmd
   python
   ```
   You will see the Python prompt (`>>>`), indicating Python is ready to use.

2. Type a simple command to test Python:
   ```python
   print("Hello, Python!")
   ```
   You should see the output:
   ```
   Hello, Python!
   ```

3. Exit the Python shell by typing:
   ```cmd
   exit()
   ```

---

### **Step 6: Installing Python Libraries (Optional)**
1. Use `pip` to install additional libraries (e.g., `numpy`, `pandas`, etc.):
   ```cmd
   pip install numpy pandas
   ```

2. Verify the installation of a library:
   ```cmd
   python -c "import numpy; print(numpy.__version__)"
   ```

---

### **Troubleshooting**
1. **Python is not recognized as an internal or external command**:
   - Ensure you checked the box for **"Add Python to PATH"** during installation.
   - If not, manually add Python to the PATH:
     - Open **Control Panel > System > Advanced system settings > Environment Variables**.
     - Under **System Variables**, find and edit the `Path` variable.
     - Add the following paths (replace `PythonXX` with your Python version):
       ```
       C:\Users\<YourUsername>\AppData\Local\Programs\Python\PythonXX\
       C:\Users\<YourUsername>\AppData\Local\Programs\Python\PythonXX\Scripts\
       ```
     - Restart your Command Prompt and verify again.

2. **Update pip**:
   - If `pip` is outdated, update it using:
     ```cmd
     python -m pip install --upgrade pip
     ```
