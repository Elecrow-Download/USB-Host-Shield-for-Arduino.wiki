USB Host Shield is an inexpensive development board designed to be used in embedded applications which required USB Host functionality. The board supports USB 2.0 full/low speed operation. Primary target platform is Arduino, however, it can also be used with any other micro equipped with SPI interface. This board's layout is now compatible with much more Arduino compatible boards - not only UNO and Duemilanove, but also big Mega and Mega 2560 work with Standard variant of this shield out of the box. Of course it is compatible with Crowduino, too.

![1](https://www.elecrow.com/wiki/images/thumb/1/1a/USB_Host_Shield_for_Arduino.jpg/400px-USB_Host_Shield_for_Arduino.jpg)

Features

1.Arduino, Crowduino, Seeeduino, Arduino Mega and Crowduino Mega compatible.

2.SPI interface.

3.Power Supply:5 v.

Usage

Hardware Installation

Assemble these parts together like the picture below. And mount the shield onto your Arduino/Crowduino.

![2](https://www.elecrow.com/wiki/images/thumb/d/d5/USB_Host_Shield.jpg/600px-USB_Host_Shield.jpg)

Software Programming

1.First you have to make sure that Ardunio 1.6.6 has already been installed on your computer.

2.Download the USB Host Shield 2.0 library here [http://www.elecrow.com/wiki/index.php?title=File:USB_Host_Shield_2.0-master.zip](1) and unzip it into the libraries file of Arduino via this path: ..\arduino-1.6.6\libraries.

3.Open the code directly by the path:File -> Example ->USB_Host_Shield_2.0->HID->USBHIDBootMouse.


#include <hidboot.h>
#include <usbhub.h>
 
 // Satisfy the IDE, which needs to see the include statment in the ino too.
 #ifdef dobogusinclude
 #include <spi4teensy3.h>
 #include <SPI.h>
 #endif
  
 class MouseRptParser : public MouseReportParser
 {
 protected:
 	void OnMouseMove	(MOUSEINFO *mi);
 	void OnLeftButtonUp	(MOUSEINFO *mi);
 	void OnLeftButtonDown	(MOUSEINFO *mi);
 	void OnRightButtonUp	(MOUSEINFO *mi);
 	void OnRightButtonDown	(MOUSEINFO *mi);
 	void OnMiddleButtonUp	(MOUSEINFO *mi);
 	void OnMiddleButtonDown	(MOUSEINFO *mi);
 };
 void MouseRptParser::OnMouseMove(MOUSEINFO *mi)
 {
    Serial.print("dx=");
    Serial.print(mi->dX, DEC);
    Serial.print(" dy=");
    Serial.println(mi->dY, DEC);
 };
 void MouseRptParser::OnLeftButtonUp	(MOUSEINFO *mi)
 {
    Serial.println("L Butt Up");
 };
 void MouseRptParser::OnLeftButtonDown	(MOUSEINFO *mi)
 {
    Serial.println("L Butt Dn");
 };
 void MouseRptParser::OnRightButtonUp	(MOUSEINFO *mi)
 {
    Serial.println("R Butt Up");
 };
 void MouseRptParser::OnRightButtonDown	(MOUSEINFO *mi)
 {
    Serial.println("R Butt Dn");
 };
 void MouseRptParser::OnMiddleButtonUp	(MOUSEINFO *mi)
 {
    Serial.println("M Butt Up");
 };
 void MouseRptParser::OnMiddleButtonDown	(MOUSEINFO *mi)
 {
    Serial.println("M Butt Dn");
 };
 
 USB     Usb;
 USBHub     Hub(&Usb);
 HIDBoot<HID_PROTOCOL_MOUSE>    HidMouse(&Usb);
 
 uint32_t next_time;
 
 MouseRptParser                               Prs;
 
 void setup()
 {
    Serial.begin( 115200 );
 #if !defined(__MIPSEL__)
    while (!Serial); // Wait for serial port to connect - used on Leonardo, Teensy and other boards with built-in USB CDC serial connection
 #endif
    Serial.println("Start");

    if (Usb.Init() == -1)
        Serial.println("OSC did not start.");

    delay( 200 );

    next_time = millis() + 5000;

    HidMouse.SetReportParser(0,(HIDReportParser*)&Prs);
 }
 
 void loop()
 {
  Usb.Task();
 }

4.Upload the Code

![3](https://www.elecrow.com/wiki/images/thumb/d/d0/USB_Host1.jpg/400px-USB_Host1.jpg)

5.Open the serial monitor. Control the mouse, you can see some information of the mouse.

![4](https://www.elecrow.com/wiki/images/thumb/b/bd/USB_Host.png/400px-USB_Host.png)
