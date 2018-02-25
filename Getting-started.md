In this page will be described setup, configurations and jIRDuino examples.

## 1) Download and install
In first step, you need to setup your Arduino (or compatible) device with IRDuino sketch. Second step is importing jirduino jar file (and configuration folder "data") into your project, using a Java IDE.
 
### Preparing device: build Arduino-based sketch
On hardware side, you can use Arduino (or compatible device). At moment, only IRLib2-based sketch is supported, and you can find it at https://goo.gl/qnMrjz.

### Preparing Java environment: import library into project
On Java side, you need import jirduino JAR file into your projects. In Eclipse IDE, copy jar file in filesystem and import it clicking with right button on project and using Build Path -> Add external archives. Downloadable JARs can be downloaded from irduino-library directory or from releases repository section. Warning: you need 
unpack jirduino-current.zip, import jar file and copy "data/" directory on project root folder.

## 2) Initializing port on Java
Before instantiate IRDevice object, you need configure Arduino port, using a SerialDuino LinkDevice class: ComLinkDevice works with  USB, UART, COM or any wired serial link. 

### For Linux 
You can use ttyUSBx (where x is an integer) for USB wired link with Arduino, and baudrate (often Arduino works to 9600bps). 
<pre>
    /* It return /dev/ttyUSB0 on Linux */
    String port=ComLinkDevice.getPortByName("ttyUSB0");

    /* Port Speed */
    int speedPort=ComLinkDevice.BAUDRATE_9600;
</pre>

For UART link on Raspbian (Raspberry Pi):

<pre>
    /* It return /dev/ttyAMA0 on Linux */
    String port=ComLinkDevice.getPortByName("ttyAMA0");

    /* Port Speed */
    int speedPort=ComLinkDevice.BAUDRATE_9600;
</pre>

### For Windows
You can use COMx (where x is an integer) for USB/COM wired link with Arduino, and baudrate (often Arduino works to 9600bps). 
<pre>
    /* It return COM1 on Windows */
    String port=ComLinkDevice.getPortByName("COM1");

    /* Port Speed */
    int speedPort=ComLinkDevice.BAUDRATE_9600;
</pre>

### Other OS: scanning available port  
You can use static method ComLinkDevice.getPorts() to get available ports on your system. 
<pre>
    /* get first available serial port */
    String port=ComLinkDevice.getPorts()[0];

    /* Port Speed */
    int speedPort=ComLinkDevice.BAUDRATE_9600;
</pre>

## 3) Instantiate IRDevice
Now you need to istantiate IRDevice using an IRDevice's implementation (like IRLib2Device) presents into org.jirduino.drivers package.

<pre>
    /* creating IR virtual device based on IRLib2 Sketch */	
    IRDevice ir=new IRLib2Device(port);

    /* Initializing device */	
    ir.init();

</pre>


## Example 1: IRDuino Sender
Using IRDevice.send() interface, you can send IR signal from Arduino. It require a Signal object as argument. Next code work with some Samsung Tv models, sending NECx POWER signal: 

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

Protocol list are listed as static fields into Protocols class.

## Example 2: IRduino Sniffer
This code receive input data and print them on console, using IRDevice.setPassiveSnifferMode() and IRDevice.waitResponse() methods:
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

     /* Enable Passive Mode (disabling other operations) */	
    ir.setPassiveSnifferMode(true);

    /* Enable Receiver */
    ir.setReceiverEnabled(true);
    
    /* wait for receiving signal and print to console */
    while(true)
       System.out.println(ir.waitResponse());
</pre>


## Example 3: IRDuino Signal Converter
You can convert IR signals using SignalConverter class: it accept a SignalRule table containing source signal and output converted signal, so you can control remote device with another controller. Following code convert 0xE0E040BF NECx  signal into 0xFFEA15 NEC signal:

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

    /* NECx input signal  */
    Signal source=new Signal(Protocols.NECx, "E0E040BF", 32);
    
    /* NEC output signal  */
    Signal source=new Signal(Protocols.NEC, "FFEA15", 32);

    /* Creating new converter instance  and SignalTable */		
    SignalConverter converter=new SignalConverter(new SignalRuleTable(),ir);
    
    /* Adding Rule converter to table */	   
    converter.addRule(source, target);
    
    /* Print events on consoles */
    converter.setDebugModeOn(true);
    
    Thread T1=new Thread(converter);
    T1.start();

</pre>