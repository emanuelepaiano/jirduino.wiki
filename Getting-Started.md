Here there are explained some examples applications based on Jirduino library

## Example 1: IRDuino Sender
Using IRDevice.send() interface, you can send IR signal from Arduino. 

<pre>
    String port=ComLinkDevice.getPortByName("ttyUSB0")

    int speedPort=ComLinkDevice.BAUDRATE_9600;

    ComLinkDevice port=new ComLinkDevice(port, speedPort);
		
    IRDevice ir=new IRLib2Device(port);
		
    ir.init();
		
    ir.sendData(new Signal(Integer.valueOf(args[2]), args[3], Integer.valueOf(args[4])));
</pre>


## Example 2: IRDuino Signal Converter

## Example 3: IRduino Sniffer