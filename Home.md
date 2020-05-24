fsCapture.py is a script written to automate the collection of field strength data with the R&S ETL Analyzer in Osborn Engineering's field measurements truck. The analyzer is fed from a calibrated antenna at the top of the truck's 30-foot collapsible mast. At each measurement location, a series of measurements is made and captured by taking a screen shot of each measurement. Then, field strength and GPS coordinates are recorded in a CSV file during a 100-foot run.

When the script is run for the first time, it prompts for settings:

        Path for INI file does not exist:
        '/home/neuhaus/.fscapture'

        1 — Create the path '/home/neuhaus/.fscapture'
        2 — Enter a different path
        3 — Use default '/home/neuhaus/.fscapture'
        Q — Quit

        Type a choice and press ENTER >>

        File name specified was: fsCapture.INI
        File does not exist in /home/neuhaus/.fscapture

        1 — Create this file 'fsCapture.INI'
        2 — Enter a different file name
        Q — Quit
        Type a choice and press ENTER >>

        Enter the IP address of the ETL analyzer >> 

After the script connects to the instrument, it displays the main menu:

        **** MAIN MENU ****    Control Script for Rohde & Schwarz ETL Analyzer
        ———— WARNING ————    ETL time is -7.9 seconds different from computer.
              N — Compare computer time to NTP server
              1 — Set ETL date/time from computer
              2 — enter Call Sign [XXXX] and Channel [8]
              3 — enter Measuring Location [RxxxMxx]
              4 — enter Test position [B]
              5 — enter Truck Heading []
                    Truck antenna to transmitter []
              6 — Overview
              7 — Spectrum
              8 — Constellation Diagram
              9 — Modulation Errors
             10 — Eye Diagram
             11 — Echo Pattern
             12 — Capture Screen Shots
             13 — Measure Log — START CAPTURE
             14 — Site Checklist
             15 — Screen Shot of current screen

              Q — Quit

                    GPS
                          Lat, Lon: 40.78201, -74.444765
                          Altitude: 83.377 m
                          Number of satellites: 12


             Type a choice and press ENTER >>

Menu item 12 will make 6 different measurements of the received signal and record them as screen shots. 

Menu item 13 will start collecting field strength values, either for a duration as entered by the user, or until ENTER is pressed again.

Menu item 14 will prompt the user for information about site conditions and then export it, along with the GPS coordinates and the instrument identification, to an Excel file.


