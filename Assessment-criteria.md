- [x] 1.Assessment of the responsiveness of the application in the context of the task / environment.
 
* Answer: In order to assess the responsiveness of the application, for time control: Assumptions about when the curtains rise and fall; For photosensitive control: The sensitivity of the photoresistor in the curtain should be assumed. If both meet the specified rise and fall requirements, the application will be considered responsive.

- [x] 2.Overall latency permitted between physical event and output (control output or display of data).  

* Answer: In this project, only one photoresistor should be used. Latency is not a major concern for this question, both of time control and UI control there are latency, maximum latency in the magnitude of five minutes would be acceptable.

- [x] 3.What is the sampling rate?  

* Answer: The sampling rate defines the number of samples per second that are extracted from the continuous signal and make up the discrete signal. And the sampling rate is 100-300 kHz.

- [x] 4.What bus protocol should be used (I2C, SPI, ...) and why?  

* Answer: I2C should be used, because in this project, each control module works independently.

- [x] 5.How many channels? 

* Answer: There are four channels in this project. 

- [x] 6.Low level implementation: kernel or user space and why?  

* Answer: User space, since it is easier to implement (it is higher level than kernel), and the introduced latency by using the user space is acceptable given the application.

- [x] 7.Data flow from hardware to GUI to output with data formats, latencies, processing and conversions.  
