Welcome to the CS2018 wiki!


# FlightCode: Usage and Concept of Operations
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
        }
    }

You can see here that you can model two independent processes using these `if` statements in `loop()`. 