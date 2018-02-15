## Objective
To communicate an Arduino microcontroller to an iPhone 3GS using serial communication.

## Requirements
* iOS device (jailbroken)
* Arduino
* Dock connector
* cable 24 gauge (preferred)
* soldering iron
* solder flux
* PATIENCE

## Useful Links
* [iDevice Dock Connector pin outs](http://pinouts.ru/PortableDevices/ipod_pinout.shtml)
* [A nice 👍 blog post about iPhone serial comm](https://hcgilje.wordpress.com/2010/02/15/iphone-serial-communication/)
* [Video 📹 explaining build of custom iPhone cable](https://mp3.wonderhowto.com/how-to/build-custom-ipod-iphone-cable-245145/)
* [Setting up minicom on an iPhone](http://www.ohscope.com/2009/02/24/serial-port-on-iphone-with-minicom/)
* [StackExchange Question I asked](https://electronics.stackexchange.com/questions/35979/why-isnt-iphone-minicom-reading-serial-data-from-arduino)
* [YouTube - iPhone serial to arduino](https://www.youtube.com/watch?v=5wgSThF9Ueg)

## Setup
* iDevice - iPhone 3GS - iOS 5.1.1 - jailbreak - Absinthe
* Arduino Duemilanova
### Wiring
* I have a wire going from the TX on the Arduino going to a breadboard.
* I have a wire going from the GND on the Arduino to the breadboard.
* I am using two resistors to create a voltage divider outputting a voltage of ~ 3VDC
* pin 13 is hooked up to the ~ 3VDC, and pin 15 on the dock connector is hooked up to GND.
* the Arduino has RX / TX pins which send and receive TTL serial data

## Arduino Sketch
```c
void setup() {
  Serial.begin(9600);
}

void loop() {  
  Serial.println("Hello World!");
  delay(1000);
}
```

## Soldering - Dock Connector
> ⚠️  I'd recommend having a _3rd hand_, _sheet of paper_, and _masking tape_.
<!-- insert image -->
<details>
<summary>📸 iphone dock connector soldering</summary>
<img src="https://raw.githubusercontent.com/wiki/ipatch/KegCop/lib/docker-connecter-soldering-01.png" width="640" alt="iphone dock connector soldering">
</details>

## Testing serial receive _RX_ communication on an iPhone
1. jailbreak iDevice
2. install cydia
3. search for minicom within cydia
4. install minicom
5. launch the minicom with the `root` user
6. set serial port to `/dev/tty.iap`
7. change baud rate to 9600
8. turn off hardware / software flow control

### Procedure
1) hook serial TX on Arduino to pin 13 on iPhone
2) hook serial RX on Arduino to pin 12 on iPhone
3) installed a 1K resistor between the Arduino serial TX and pin 13 on iPhone
4) run the command `cat /dev/tty.iap 9600` to output the message the Arduino is sending on the iPhone screen.

## Notes
* jailbroken apps are installed in the following directory
```fish
/private/var/stash/
```
* app store apps are installed in the following directory
```fish
/private/var/mobile/Applications/
```


>⚠️ Both the serial RX and TX need to be hooked up on an iPhone in order to receive serial messages on an iPhone.

