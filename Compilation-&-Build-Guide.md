# Compilation & Build Guide

Follow these steps to compile the script into a standalone .exe file using PyInstaller.

**Step 1: Install Required Packages**  
Make sure you have Python installed. Then install the required packages:

`pip install requests pyinstaller`
(Note: Tkinter is included with Python by default on Windows.)

**Step 2: Save Your Script**  
Save the code above to a file named main_exe.py.

**Step 3: Create the Executable with PyInstaller**  
Open a command prompt in the directory containing main_exe.py.py and run:

`pyinstaller --onefile --windowed main_exe.py`

Options:  
- **--onefile:** Packages everything into a single executable.  
- **--windowed:** Prevents a console window from opening (since this is a GUI application).

**Step 4: Locate Your .exe File**  
After PyInstaller completes, look in the dist folder (created in your script directory). You'll find duckdns_updater.exe there.

**Step 5: Test the Executable**  
Double-click the executable file to run it. You should see the GUI where you can enter the DuckDNS subdomain, token, and update interval, then use the Start and Stop buttons to control the updater.

**Summary:**  
- **Source Code:** Implements a Tkinter GUI that runs a background job to update DuckDNS.  
- **Compilation:** Use PyInstaller with the provided commands to create a standalone .exe file.  
- **Usage:** The .exe allows the user to input credentials, start/stop the periodic update, and view logs.

This solution is lightweight, efficient, and user-friendly for updating DuckDNS via a Windows executable.
