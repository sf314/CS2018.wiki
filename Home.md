Welcome to the CS2018 wiki!


## FlightCode: Usage and Concept of Operations
Deploy `FlightCode.ino` to the Teensy board. Refer to the EE team's wiring diagrams for most current pinout. This file should be kept as clean as possible. 


The `setup()` function runs first after all dependencies and global objects are created. It is guaranteed to run once before starting main operations. Therefore, it is the best place to initialize variables and configure hardware. This is the place to call your hardware's `config()` function and run any other functions required to set voltages, pins, initial states, etc. In terms of CanSat, `setup()` is where we must also restore variables from the previous session; this protects us from unexpected power loss during flight. These variables include ground altitude, mission time, packet count, and possibly the previous state.

The `loop()` function will run infinitely from top to bottom as fast as possible. You can therefore run several things concurrently (as if they each had a dedicated thread, for instance). This can be done by checking the current time using `millis()`, and computing a duration -- if this duration is exceeded, then run the code. In the below example, I check for serial commands constantly (no wait duration), and run main code every 1 second:

    void loop() {
        // checked on every loop
        if (Serial.available()) {
            parse();
        }
        
        // checked on every loop
        if (millis() - prevTime >= 1000) {
            mainCode(); // runs every 1 sec
            prevTime = millis();
        }
    }

You can see here that you can model two independent processes just with `if` statements within `loop()`. You can implement many of these 'concurrent' processes in order to ensure that complex tasks are accomplished at predefined intervals. For instance, the main code may only need to run once a second, but maybe you want the LED to blink every quarter second (or even at a variable rate). These two processes will not collide if they are done in this concurrent fashion. However, be aware that any single function should not take a long time to complete (it would be better to just avoid the use of `delay()` in the first place). Otherwise, it may affect other processes. 


## The Source Folder: Abstracting the code
The subfolder called `src` holds class definitions for each subsystem.

The `src` folder solves two problems in creating software: testing and deployment. Normally, you would just paste a source file in the same directory as your main code, and do a simple `#include "file.h"` to expose its contents. However, if you want to test a file for use with an Arduino, you'd have to create and run this test file elsewhere (in some different subdirectory). Then you'd edit the code, and then paste the final contents with your main code. Instead of doing that, we're going to ensure that your source files can be tested and deployed to main from the same location! We do this by organizing our file directory. 

    FlightCode.ino
    src/
        Alt/
            Alt.ino
            CSAlt.cpp
            CSAlt.h
        Temp/
            Temp.ino
            CSTemp.cpp
            CSTemp.h

You can see here that within the source directory are subdirectories named after each subsystem. Within the subsystem subdirectories are: 1) you source files, and 2) your test driver (.ino). Note that Arduino requires the driver code to be in a directory with the same name; this is why test code in the root directory would not work well. 

With this system you can test your source code with a test driver, and still use that same source with `FlightCode`. Your test driver can use the normal `#include "CSTemp.h"`, but `FlightCode` will have to use the relative path `#include "src/Temp/CSTemp.h"` in order to access it.