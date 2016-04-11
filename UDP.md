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
The following explain the usage of these function:
* `imageSocket.setProtocol(ImageSocket.UDP)`       
</br>   
This function would set the protocol of the socket. Though the tcp or udp mode would both use the same function name, but it would judge as error if you set the wrong protocol. This plugin provide **ImageSocket.UDP** that can set the socket as udp mode.       
Notice! This function should be the first function that is called, or the backward function would give error message.  
</br>   
</br>   
</br>   
     
* `imageSocket.getSocket(true)`       
</br>   
If the udp socket got interruption, it might not release the port number. After you create the udp socket object by constructor, the port number that you had assigned might be occupied. This function would get the other available port number automatically. The input of this function is the boolean object if help you get another one. If you set as false, the function would give exception directly if the port is unavailable.  
</br>   
</br>   
</br>   
     