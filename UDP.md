UDP mode 
=====================
In UDP mode, it would create five datagram socket to transfer.

Usage
---------------------
The following is the creation of udp socket. It is just like the usual socket create process.
The first input is the **host address of PC**, and the second input is the **local port** (phone port). The two input is the same as the usual udp datagram socket that google provide.
```java
    String oppositeHost = "192.168.0.100";
    ImageSocket imageSocket = new ImageSocket(oppositeHost, 12345);
```
 </br>
 </br>
 </br>
Other function to send image:
```java
    try {
        imageSocket.setProtocol(ImageSocket.UDP)

            .getSocket(true)
    
            .setOppoPort(12345);                                            

         imageSocket.send(getImage());
         imageSocket.close();
    } catch (IOException e) {
        e.printStackTrace();
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
```
Method
------------------------------