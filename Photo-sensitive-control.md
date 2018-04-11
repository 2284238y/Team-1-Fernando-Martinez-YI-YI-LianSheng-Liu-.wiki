About Photo sensitive control, the light sensor should be controlled by using the GPIO pin on the Raspberry Pi.

The photo sensitive control system block diagram is below:

<img width="315" alt="2018-04-11 10 49 46" src="https://user-images.githubusercontent.com/37375752/38617051-e5180142-3d8d-11e8-8e20-a08b53ce0a10.png">


(1). Firstly, start the photosensitive control module and display "Photo Transistor started...", and initialize the count with count, defined as 0:

print("Photo Transistor started...")
    stable = 0
    count=0

(2). Secondly, judge the input signal received by GPIO, GPIO should input low-level signal. The program code is as follows：

     inp = GPIO.input(PIN)==GPIO.LOW
        if(not inp):
            stable+=1
        else:
            stable-=1