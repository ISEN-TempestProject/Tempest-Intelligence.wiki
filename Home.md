# Current status

### [Hardware](https://github.com/ISEN-TempestProject/Tempest-HWDaemon)
- Everything works !
  - IMU data
    - Compass
    - Roll
    - Yaw speed (ie compass rotation speed)
  - Vane (wind direction)
  - Filtered GPS position
  - Battery voltage probe
  - Servo control (sail and helm)
- Easy to use interface for retrieving data
  - Unix socket (quick localhost communications)
  - TCP/IP socket to have a deported intelligence/logging system
  - __Language independent__

Improvements:
- Dirty codebase (mix of C and C++)
- Socket data are not so easy to serialize/deserialize

### [TCP API](https://github.com/ISEN-TempestProject/Tempest-TCPAPI)
- TCP/IP communication, through network or localhost
- Serialize/deserialize hardware datas
- Written in pure C (for language compatibility)


### [Intelligence](https://github.com/ISEN-TempestProject/Tempest-Intelligence)
- Written in D, because it's much easier than C++ to write and debug, and because we don't learn enough C++ to be fluent with it. Learning D is really easy if you already know (even barely) the main concepts that are found in C++, like templates, iterators, classes, etc...
- Full of unit tests
  - Travis integration (each time you change the code, unit tests are run on a server)
- Good heading calculation
- Good tacking decisions
- Everything __seems__ to work, except the auto pilot

Improvements:
- Not enough tested on water
- Autopilot issues, must implement a PID controller
- Maybe other issues that need testing to be found

### [Launcher](https://github.com/ISEN-TempestProject/Tempest-Launcher)
- Launches Tempest processes
- Re launch them if they crash

Improvements:
- Not maintained
- Not practical for development purpose

----------

# Welcome

Welcome to the project wikiii !

#Authors
* Thomas Abot (Triskell)
* Thibaut Charles (CromFr)

# Index

* [Why D language?](WhyD)
* [Platform-related information](Platform)
* [Environment setup](Env)
* [Building the project](Build)


# TODO
Print stacktrace on segfault (may need to be enabled)
From vibed documentation (bottom)
```d
import etc.linux.memoryerror;
static if (is(typeof(registerMemoryErrorHandler)))
	registerMemoryErrorHandler();
```