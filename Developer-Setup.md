## Developer setup

If you want to fork this repository and work with it, you'll need to set PlatformIO up a bit differently than you would to merely use this library.

First, fork this repository into your own GitHub space.  Clone it to your local computer.

Open the folder you've cloned this repo into with either VSCode or Atom.  Have PlatformIO create a new project for you, but instead of allowing it to create a new folder, select the folder you've already cloned this repo into.

Set your platformio.ini configuration file up like this:

```ini
; PlatformIO Project Configuration File
;

[platformio]
description = ModularSensors Library
lib_extra_dirs = ., src
src_dir = examples/your_favorite_example

[common]
lib_ignore = .git, .pioenvs, .piolibdeps, .vscode, include, doc, examples, sensor_tests, compile_tests, pioScripts
lib_deps =
    EnviroDIY_DS3231
    EnableInterrupt
    SdFat
    ADS1X15
    Adafruit Unified Sensor
    Adafruit AM2315
    Adafruit BME280 Library
    DHT sensor library
    Adafruit MPL115A2
    OneWire
    DallasTemperature
    Arduino-SDI-12
    KellerModbus
    MS5803
    SensorModbusMaster
    YosemitechModbus
    https://github.com/EnviroDIY/TinyGSM.git
    StreamDebugger
    RTCZero
    Adafruit INA219

[env:mayfly]
upload_port = COM##
monitor_speed = 115200
board = mayfly
platform = atmelavr
framework = arduino
lib_ldf_mode = deep+
lib_ignore = ${common.lib_ignore}, RTCZero
lib_deps = ${common.lib_deps}
           https://github.com/EnviroDIY/SoftwareSerial_ExternalInts.git
           https://github.com/PaulStoffregen/AltSoftSerial.git
           https://github.com/SRGDamia1/NeoSWSerial.git
src_filter =
    +<*> +<../../src> +<../../src/sensors> +<../../src/senders>
; extra_scripts = pioScripts/pio_set_global_flags.py
build_flags =
    -std=c++11
    -DNEOSWSERIAL_EXTERNAL_PCINT
    -DSDI12_EXTERNAL_PCINT
    -DMQTT_MAX_PACKET_SIZE=240
```

While you're working on development, there is *extensive* debugging text built into this library.  More on that is in the [Code Debugging](https://github.com/EnviroDIY/ModularSensors/wiki/Code-Debugging) page.
