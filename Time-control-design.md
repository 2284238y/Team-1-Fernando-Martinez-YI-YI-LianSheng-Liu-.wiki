About time control, we use the internal Raspberry Pi clock reset circuit.

The time is set to rise at five in the morning; and curtain drop at 7 pm.

The time control block diagram is below.

<img width="253" alt="2018-04-11 10 49 56" src="https://user-images.githubusercontent.com/37375752/38614908-c1fb8956-3d86-11e8-8e7e-00561b5c8708.png">

The specific control loop procedure is as follows:

(1). Firstly, on the screen shows "Time started..."
     
     '''
     print("Time started...")
     '''