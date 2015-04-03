### Turn on Internet Connection Sharing after you ran setup (third option) in the app:

If it says "The hosted network started." please turn on ICS (if you haven't done so before).

1. Go to control panel
2. Search "Network Connections"
3. Click on "View Network Connections"
4. Right click on your internet connection (not the hotspot you created)
5. Click "Properties"
6. Go to "Sharing" tab
7. Enable only the first option, then select Home networking connection
8. In there you should select your created WiFi Hotspot
Tip: Name of the created Wifi Hotspot is over the SSID (mountaindew) in your network connections

### Check that you can host WiFi:

Open Command Prompt and check if your PC can be a Wifi Hotspot using this command:

    netsh wlan show drivers

Then look for a line "Hosted network Supported"
- Yes means you can host WiFi
- No means you can not host Wifi and that there is no way you can do so through your current WiFi adapter (not even using external apps) - To host Wifi using your PC you will have to buy external Wifi adapter with such capabilities.

### If you setup everything right and you can host WiFi (and it does appear on other devices), yet no internet connection is shared:

1. Hit **Win+R** (Win is the windows logo next to Ctrl and Alt on your keyboard)
2. Type **services.msc** into the textbox
3. Look for *Internet Connection Sharing* in the list of services
4. Right click, Properties
5. Set Startup type to **Automatic (Delayed Start)**
6. Click OK
7. Right click, Stop
8. Right click, Start
9. Open WifiHotspot app, stop the wifi hotspot (if you haven't done so already)
10. Re-open WifiHotspot app again and start the hotspot.
11. Internet connection should be shared now through your Wifi, if it isn't, try restarting the PC and starting the hotspot again afterwards.