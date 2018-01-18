### Installation
1. Clone the repo (so long as you have some form of git installed on Windows)  
`> git clone https://github.com/adolan5/mycmd.git`
2. Copy `mycmd\*` into where you want myCMD to live (I'd recommend `C:\tools\mycmd` or something simple)
3. Download `keypress.exe` from the releases section, and place it in `mycmd\executables`.  
Alternatively, you can compile keypress.exe yourself using MinGW/msys.
4. [Add your `mycmd\scripts` directory to your PATH](https://www.howtogeek.com/118594/how-to-edit-your-system-path-for-easy-command-line-access/).  
This is where your terminal will access the scripts. You do **not** need to add `mycmd\executables` to your path.
5. Rename `scripts\startup_example.bat` to `startup.bat`
6. Configure `scripts\startup.bat` for your environment (set aliases, set installation directories, etc.)