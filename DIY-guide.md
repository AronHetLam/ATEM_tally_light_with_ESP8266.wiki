# Introduction to DIY guide.
Even though this is a DIY electronics project, no coding is required at all, and only a limited amount of soldering is needed. The D1 mini board (with the ESP8266 WiFi module) handles powering the chip via USB, and enables uploading the firmware over the same USB connection from PC or Mac.

Josh from [@Budget Church Livestreaming](https://www.youtube.com/@budget-church-livestreaming) has made a great tutorial, covering the main parts of the build process. Check out his [video](https://www.youtube.com/watch?v=238HlUx3dgI)!

[<img src="https://img.youtube.com/vi/238HlUx3dgI/mqdefault.jpg" alt="Josh's video tutorial" width="250px">](https://www.youtube.com/watch?v=238HlUx3dgI)

## Parts Needed
As I bought my parts of a small Danish website those links would be invalid for most people. Instead, here are some Amazon links to similar components (__DISCLAIMER:__ I take no responsibility for the components you choose to buy, you do so at your own risk!).

- [D1 mini (ESP8266)](https://www.az-delivery.de/en/collections/esp8266/products/d1-mini?variant=28983931474) - Make sure to get one with 4M Bytes of flash (not D1 mini lite with only 1M Byte flash!)<br>Optionally you can get the [D1 mini pro (ESP8266)](https://www.amazon.com/Mayata-Pro-16-esp8266-wireless-antenna/dp/B07G9HZ5LM/ref=sr_1_4?keywords=d1%2Bmini%2Bpro&qid=1637686888&sr=8-4&th=1) instead which should have better WiFi range as it has an external antenna.
- [RGB LED - Common Cathode](https://www.amazon.com/EDGELEC-Tri-Color-Multicolor-Diffused-Resistors/dp/B077XGF3YR/ref=sr_1_2?dchild=1&keywords=RGB+led&qid=1593845014&sr=8-2) - I was able to buy them separately at home, but on Amazon i can only find packs with 100 LEDs...
- [Three 120 ohm resistors per unit.](https://www.amazon.com/EDGELEC-Resistor-Tolerance-Resistance-Optional/dp/B07HDF7FYK/ref=sr_1_4?dchild=1&keywords=120+ohm+resistor&qid=1593907466&sr=8-4) (120 ohm resistors is what I had laying around...)
- USB to Micro USB cable and a 5V power source (one per unit).
- And of cause solder and a soldering iron.

## Soldering the circuit

The circuit itself is quite simple, but the size of it can make the soldering process a bit tricky. Having something to hold the components in place while soldering is a great help.

The LED has four pins - RED, GROUND, GREEN and BLUE - with the GROUND pin being the longest one. The pins for the colors needs to be connected with a resistor, or else the LED will burn out too soon as the voltage would be too high. To avoid shorts you should insulate the connections to the LED with eg. shrink flex or electrical tape.

Connecting it as explained in the below table makes is possible to not have to cross any wires on the back of the D1 mini to the LED, as shown on the picture (Yellow being the GREEN pin). (I used 120 ohm resistors i had laying around which lowers the voltage enough - I think the 430 Ohm resistors included in the LED packet linked above would lover the voltage too much, and make for a weak light, if not no light at all. However, I'm not an expert in this area, and haven't done any tests...). 

D1 mini pin | resistor | LED pin
------------|----------|--------
D0 | 120 Ohm | RED
G | None | GROUND
D1 | 120 Ohm | BLUE
D2 | 120 Ohm | GREEN

<img src="img/IMG_20200626_151429.jpg" alt="LED wiring (Yellow being the GREEN pin)" width="300px">

Support for a 2nd LED has later been added to the project. It can optionally be connected as described in the following table.

D1 mini pin | resistor | LED pin
------------|----------|--------
D4 | 120 Ohm | RED
G | None | GROUND
D5 | 120 Ohm | GREEN
D6 | 120 Ohm | BLUE

Neopixels are also supported, and would be connected as such:

D1 mini pin | LED strip pin
------------|--------
D7 | Data in
5V | 5V
G | Ground

With Neopixels, be aware of how many LEDs you connect, regarding performance impact and how much current they draw. Currently the limit is set to 1000 LEDs, which theoretically take [30ms to update each time](https://github.com/FastLED/FastLED/wiki/Interrupt-problems), which is a lot when the ESP also needs time to process WiFi and tally data. The less LEDs the better performance, but as long as the WiFi stuff gets to run at least every 50ms it should be fine.

Regarding current, please do your own reseach, as many solutions, products and tutorials exists. Some say max 10 LEDs! My main problem is that I don't have a LED strip to test with myself.

If you have addressable LEDs other than Neopixels, that are compatible with the FastLED library, you can change that in the code manually. (look for `FastLED.addLeds<NEOPIXEL, DATA_PIN>(leds, settings.neopixelsAmount)`).

## Driver
In order for the D1 mini to connect with your computer you need to install the following driver:
- https://www.wemos.cc/en/latest/ch340_driver.html

## Flashing the firmware

Try out the new [Web installer](https://aronhetlam.github.io/ATEM_tally_light_with_ESP8266/install) if you use de described pin configuration, and don't need to change any of the code. In this case you can skip the **Arduino IDE** step.

Otherwise, press the arrow below, and flash the board through the **Arduino IDE**.

<details>
<summary><h2>Arduino IDE</h2></summary>

The Arduino IDE is used to program the D1 mini. You can download it for free at https://www.arduino.cc/en/Main/Software

Once the Arduino IDE is installed three things needs to be done before we can program the D1 mini.

### 1. setup ESP board manager
In in order for the Arduino IDE to be able to program the D1 mini it needs a board manager to do so.

1. Open the __Arduino__ IDE you just installed
2. Open the __preferences__ window by selecting Files -> Preferences
3. Copy and paste the following link into the "__Additional Boards Manager URLs:__" field.

    `https://arduino.esp8266.com/stable/package_esp8266com_index.json`

    Then close the preferences window.

4. Open the __Boards Manager__ window in Tools -> Board:"_board name_" -> Boards Manager...
5. search for __esp8266__, select version `2.7.4`, and click install. Once done, close the Boards Manager window.
    
    __NOTE__: using version `2.7.4` is important if you want to use Neopixels. 

6. Select "__LOLIN(WEMOS) D1 R2 & mini__" in the list of boards through Tools -> Board:"_board name_" -> ...
7. Select "__v2 Higher Bandwith__" in the list of lwIP variants through Tools -> lwIP Variant:"_variant_" -> ...

### 2. Install FastLed library
Since support for Neopixels was added, the program needs the FastLED library.
1. Open the __Library Manager__ in Sketch -> Include Library -> Manage Libraries.
2. Search for __FastLED__ and click install. Once done, close the Library Manager.

### 3. Download Tally light program files
Finally we need to download the the files containing the program for the tally light.

1. Download the latest release [here](https://github.com/AronHetLam/ATEM_tally_light_with_ESP8266/releases/latest). Select __Source code (zip)__ and extract the zip files once the download has completed.
2. Open the __Arduino__ sketch folder. By default created in __Documents/Arduino__ on your computer by the Arduino IDE.
3. Copy and paste the __libraries__ and __ATEM_tally_light__ folder from the download into the __Arduino__ folder (A libraries folder might be there, in that case the content should merge. If not, copy the content of the libraries folder into the Documents/Arduino/libraries folder)

### Programming the D1 mini
By now you should be all set to program the D1 mini by following these steps.

1. Open the __ATEM_tally_light.ino__ file with the Arduino IDE (placed in Documents/Arduino/ATEM_tally_light/ATEM_tally_light.ino)
2. Check which COM ports ports are currently available in the Arduino IDE in Tools -> port -> _list of COM ports_ (if none, don't worry)
3. Connect the D1 mini to your computer with a usb cable, and __select__ the new COM port that came up. You should now be connected to your board.
4. Hit the __upload__ button (2nd button, with an arrow pointing right) and wait for the upload to finish. This can take a few minutes and red text will be shown in the console at the bottom of the window. It might show a few warnings but this is normal. The important part is that a small LED on the D1 mini board should start blinking after a while, and the tally LED will flicker in red, while the console prints out how far it is with uploading the program. It will tell you when it's done in the blue bar above the console. If it fails the bar will turn orange and give an error message.

__Note:__ You can reset the WiFi settings of the chip by selecting "_Sketch + WiFi Settings_", and all settings by selecting "_All Flash Contents_" in the list under Tools -> Erase Flash: "_setting_" -> ...

Remember to select "_Only Sketch_" again, so that future uploads doesn't erase settings unintentionally. 

</details>

## Initial setup
Once the program is uploaded to the ESP8266 the setup is done with a webpage it serves over WiFi where you are able to see status details, and perform the basic setup.

1. Wait for the LED to turn __white__ (if it turns __pink__ instead, see [Unable-to-access-setup-page?](#unable-to-access-setup-page))
2. Connect to the network named "__Tally light setup__" and open [192.168.4.1](HTTP://192.168.4.1) in a browser.
3. Set tally name, number & mode, WiFi name & password, IP addresses for the tally light, and the IP address of your switcher or another tally unit already connected.

    <img src="img/Setup_page.jpg" alt="Setup webpage" width="600px">

    __WARNING:__ Do NOT leave the tally lights IP addresses static with values 255. A fresh chip will result in tallyNo and IPs being set to 255, which gives for an invalid configuration resulting in you being unable to reach the setup page. __Preferably__ you set a valid static IP, which you also add in your router, so that it doesn't collide with other devices. Disabling static IP will make it harder for you to change settings later on, as you need to find the IP address via the router first.

4. Hit __Save Changes__. You should get a success message. Wait for 5-10 seconds whereafter it reboots with the new settings applied. 

    You can now access the setup page by entering the IP address assigned to the tally light while connected to the same network.

Once set up correctly, it will automatically connect to your WiFi and switcher when powered on. 

**Congratulations**, you're all set up! 🎉

### Like my work?
Consider supporting by bying me a coffee

<a href="https://www.buymeacoffee.com/aronhetlam" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>

## Unlimited tally lights
To get around the ATEM switchers' connection limit of 5-8 clients, v2.0 introduced Tally Server functionality. This makes the system only require one connection from the switcher. An example setup is shown in the diagram below, where arrows indicate the direction of tally data from swtcher/tally unit to client tally unit.

<img src="img/Example_setup.jpg" alt="Example setup with tally server functionality">

NOTE: As this brings a lot of flexibility with how to connect the units, bear in mind that the ESP8266 isn't that powerful, and is limited to 5 clients each. (In some cases 5 might even be too many).

## Unable to access setup page?
The "Tally light setup" network will be available if the tally light is unable to connect to WiFi, which is signalled with the light being white. When it's connected to a network, you need to access the setup page through it's assigned IP address. There are multiple options if you don't know the IP address.
* Locate the IP address through you routers client list. See your routers manual for how to.
* Connect the tally light to your computer, and open the Arduino IDE. Select the correct COM port, and open the serial monitor (top right button). Select "115200 baud" bottom right in the window, and press the reset button on the tally light. Once connected to WiFi it will print the IP settings.
* Reset the WiFi settings.

### Reset WiFi settings
If the IP settings are invalid, you'd need to either move the tally light out of range of your network or reset the WiFi settings in order to access the "Tally light setup" network.

To reset the WiFi settings select "_Sketch + WiFi Settings_" in Tools -> Erase Flash: "_setting_" -> ... and reupload the program.
