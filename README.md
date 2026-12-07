# 32 SERVO CONTROLLER V2 - THIS PRODUCT IS STILL IN DEVELOPMENT (FIRMWARE, PCB or PARTS MAY CHANGE)

![alt text](https://github.com/endurancerc/32_Servo_Controller_v2/blob/main/32SC_V2_FRONT.png?raw=true)
![alt text](https://github.com/endurancerc/32_Servo_Controller_v2/blob/main/32SC_V2_BACK.png?raw=true)

## New Features in V2

- Re-designed layout, better usb-c placement
- Jumper for powering servos from USB-C or powering the board and servos from an external +5VDC source
- STM32 dedicated servo driver (TRUE 12BIT RESOLUTION, a bug was found where the PCA9685 chips do not actually do 12bit for servo pulse widths)
- Onboard microphone and stereo amplifiers. For 4Ohm speakers
- Full color TFT display @ 324x240 resolution
- Onboard GPS/GLONASS receiver
- 5MP OV5640 camera support
- microSD card slot for sequence/music/file storage
- Onboard button pad (the current pad broke during testing after a few button presses). Using a higher quality button/joystick
- Support for many add on I2C sensors: CO2, Air Quality, Thermal Camera, GPS. The I2C expander is QWIIC/STEMMA compatible (must use the proper crossover cable from SparkFun or Adafruit)
- Runs DOOM and other simple games, interactive scenes. Silly stuff just for fun
- Onboard Aircraft Tracker, MP3 Player/Internet Radio via Sonos, Sound recorder, Servo Tester app, IMU to servo app, Face tracker, AI Voice using Gemini, Weather app
