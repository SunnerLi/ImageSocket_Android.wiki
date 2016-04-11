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
     
* `imageSocket.setOppoPort(12345)`       
</br>   
In this plugin, the implementation of datagram packet is simplify into the detail. But you should give the port number of destination of udp transferring. You should use this function to assign the port number of PC. 
</br>   
</br>   
</br>   
     
* `imageSocket.send(getImage())`      
</br>    
This function would send the image, and the usage is the same as the usual socket. The input of this function is **bitmap object** only. To simplify the implementation, this project didn't support OpenCV Mat image now. You should implement `getImage()` function by yourself that this project didn't provide the function to create the bitmap object.    
</br>   
</br>   
</br>   
     
* `imageSocket.close()`       
</br>    
Close the socket after transferring the image. In detail, it would close the whole five datagram socket.
</br>   
</br>   
</br>   
     