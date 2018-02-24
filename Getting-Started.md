Here there are explained some examples applications based on Jirduino library
## Download and install



## Initialize Device
Before instantiate IRDevice object, you need con config Arduino port, using a SerialDuino LinkDevice class: ComLinkDevice works with  USB, UART, COM or any wired serial link. 

### For Linux 
You can use ttyUSBx (where x is an integer) for USB wired link with Arduino, and baudrate (often Arduino works to 9600bps). 
<pre>
    /* It return /dev/ttyUSB0 on Linux */
    String port=ComLinkDevice.getPortByName("ttyUSB0");

    /* Port Speed */
    int speedPort=ComLinkDevice.BAUDRATE_9600;
</pre>

If you connected Arduino on UART Raspberry Pi:

<pre>
    /* It return /dev/ttyAMA0 on Linux */
    String port=ComLinkDevice.getPortByName("ttyAMA0");

    /* Port Speed */
    int speedPort=ComLinkDevice.BAUDRATE_9600;
</pre>

## Example 1: IRDuino Sender
Using IRDevice.send() interface, you can send IR signal from Arduino. 

<pre>
    /* It return /dev/ttyUSB0 on Linux */
    String port=ComLinkDevice.getPortByName("ttyUSB0")

    /* Port Speed */
    int speedPort=ComLinkDevice.BAUDRATE_9600;

    /* Creating Arduino port by ComLinkDevice interface */
    ComLinkDevice port=new ComLinkDevice(port, speedPort);

    /* creating IR virtual device based on IRLib2 Sketch */	
    IRDevice ir=new IRLib2Device(port);

    /* Initializing device */	
    ir.init();

     /* Sending POWER commands on Samsung TV */		
    ir.sendData(new Signal(Protocols.NECx, "E0E040BF", 32));
</pre>


## Example 2: IRDuino Signal Converter

## Example 3: IRduino Sniffer