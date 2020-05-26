## Channel table
This script calls a channel table in the ETL analyzer. Copy the channel table "[TV-USA-ATSC.CHT](/johnneuhaus/fsCapture/blob/master/TV-USA-ATSC.CHT)" to `C:\R_S\instr\catv\channel_tables` in the ETL analyzer.

## Windows
 1. Download and install Python from python.org on the computer that will be running this script.
 2. Issue the following at a CMD prompt to install required Python modules:

    `pip install openpyxl pyvisa pyvisa-py ntplib`

 3. Save fsCapture.py to the computer. I put it in C:\Shared\batch_files\fsCapture.py but you can put it elsewhere.
 4. Create a new shortcut on the desktop to the location of the script:  `python.exe C:\Shared\batch_files\fsCapture.py`

## Linux
Install Python and the modules listed above. Save the script to your computer. Launch it with a command like this: 

`env python3 ~/bin/fsCapture.py info ~/.fscapture/fsCapture.INI`

The first argument to the script is the log detail and can be 'debug' or 'info'. The second argument is the INI file. The log is stored in the same directory as the INI file.

## Measurement results folder
The measurement results files are stored to a location on the ETL analyzer. The script starts with a default location of `Z:\Measurement_results`. If that location can't be found, the script prompts for an alternate location. This path is from the point of view of the ETL analyzer. If the location is a network drive, the ETL may not find it after a reboot. If the script says the the location can't be found, just press ENTER and it will usually find it on the second try.