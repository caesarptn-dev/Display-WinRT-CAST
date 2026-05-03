# Display-WinRT-CAST
=================================[======================](https://caesarptn-dev.github.io/Display-WinRT-CAST/)
  NOW CASTING — Setup Guide
  PC x64 Server  +  Windows RT ARM32 Viewer
=======================================================

WHAT YOU GET
------------
  receiver.py     — runs on your x64 PC, captures the screen
                    and streams it over Wi-Fi as MJPEG
  index.html — open this in IE11 on your RT device to
                    view the stream

-------------------------------------------------------
STEP 1 — Set up the PC (x64)
-------------------------------------------------------

1. Make sure Python is installed:
   https://python.org/downloads
   (Check "Add Python to PATH" during install)

2. Install required packages:
   Open Command Prompt and run:

     pip install flask pillow mss

3. Copy receiver.py to a folder on your PC, e.g.:
     C:\Users\YourName\Documents\casting\receiver.py

4. Run the server:
     cd C:\Users\YourName\Documents\casting
     python receiver.py

5. You will see output like:
     ======================================================
       NOW CASTING — Screen Receiver Server
     ======================================================
       Local viewer  : http://localhost:5000
       RT device URL : http://192.168.1.XX:5000
     ======================================================

   NOTE DOWN the RT device URL — you will need this IP!

6. Open http://localhost:5000 in your browser to confirm
   the stream is working on the PC first.

-------------------------------------------------------
STEP 2 — Set up the RT device (Windows RT ARM32)
-------------------------------------------------------

Option A — Use the HTML served from the PC (easiest):
  1. Note the IP shown when you ran receiver.py
     e.g. http://192.168.1.42:5000
  2. Open IE11 on your RT device
  3. Go to that URL in IE11
  4. The viewer page will load automatically
  5. The stream should start immediately

Option B — Use the standalone display-rt.html file:
  1. Copy display-rt.html to a USB drive
  2. Plug into your RT device
  3. Open IE11
  4. Open the file from the USB drive
  5. Type the PC IP:port in the input box
     e.g.  192.168.1.42:5000
  6. Click Connect

-------------------------------------------------------
FIREWALL — IMPORTANT
-------------------------------------------------------

Windows Firewall may block the connection.
On your PC, run this in Command Prompt as Administrator:

  netsh advfirewall firewall add rule name="Now Casting" ^
    protocol=TCP dir=in localport=5000 action=allow

Or: go to Windows Firewall > Advanced Settings >
    Inbound Rules > New Rule > Port > TCP 5000 > Allow

-------------------------------------------------------
BOTH DEVICES MUST BE ON THE SAME WI-FI NETWORK
-------------------------------------------------------

CONFIGURATION (optional — edit receiver.py top section)
--------------------------------------------------------
  STREAM_FPS     = 15    # frames per second
  STREAM_QUALITY = 40    # JPEG quality 1-95
  STREAM_SCALE   = 0.5   # 0.5 = half resolution (recommended for RT)
  PORT           = 5000

  Lower FPS + Quality + Scale = better performance on RT

-------------------------------------------------------
TROUBLESHOOTING
-------------------------------------------------------

"pip not recognized"
  → Reinstall Python and check "Add to PATH"

"ModuleNotFoundError: mss"
  → Run: pip install mss pillow flask

RT device can't connect
  → Check both devices are on the SAME Wi-Fi
  → Check Windows Firewall (see above)
  → Try pinging the PC from RT: ping 192.168.1.XX

Stream is slow / choppy on RT
  → Lower STREAM_FPS to 8
  → Lower STREAM_QUALITY to 25
  → Lower STREAM_SCALE to 0.35

IE11 shows blank screen
  → IE11 does support MJPEG streams natively
  → Make sure you're using http:// not https://
  → Try refreshing after a few seconds
RECOMMENDED TO OPEN WITH OTTER BROWSER
=======================================================
