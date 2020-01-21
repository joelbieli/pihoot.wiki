# Pi

<img width="1129" alt="Annotation 2020-01-21 093502" src="https://user-images.githubusercontent.com/31879715/72792686-b7a3f700-3c39-11ea-922d-c962963dda92.png">

## Quick Start
### When using SenseHat
- Turn your Raspberry pi with the attached SenseHat interface on and assure that it is connected to the same network as your host computer. If you dont know how to do that, please see the instruction manual of your device.
- Go to the Pi codebase under pihoot/pi and replace all occurences of "GPIOButtonManager" with "SenseHatButtonManager" and all occurences of "GPIOLedManager" with "SenseHatLedManager" if present in the "gamemanager.py".
- Execute "main.py" by using the following command: "python3 main.py".
- The Pi should now show the startup animation and is attempting to connect to the server.

### When using GPIO
- Build your device like shown here
<img width="702" alt="Annotation 2020-01-21 093725" src="https://user-images.githubusercontent.com/31879715/72792940-18333400-3c3a-11ea-8de9-d904341787cc.png">

- Go to the Pi codebase under pihoot/pi and replace all occurences of "SenseHatButtonManager" with "GPIOButtonManager" and all occurences o "SenseHatLedManager" with "GPIOLedManager" if present in the "gamemanager.py".
- Execute "main.py" by using the following command: "python3 main.py"
- The Pi should now show the startup animation and is attempting to connect to the server.
