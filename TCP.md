TCP mode 
=====================
In TCP mode, it would create one socket to transfer.

Usage
---------------------
The following is the creation of socket. It is just like the usual socket create process.
The first input is the **host address of PC**, and the second input is the **local port** (phone port).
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
        imageSocket.setProtocol(ImageSocket.TCP)
            .getSocket(10)
            .connect();

        imageSocket.getInputStream();
        imageSocket.send(getImage());    // You should define getImage() function by yourself

        imageSocket.close();
    } catch (IOException e) {
        e.printStackTrace();
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
```
The following explain the usage of these function:
* `imageSocket.setProtocol(ImageSocket.TCP)`       
</br>   
This function would set the protocol of the socket. Though the tcp or udp mode would both use the same function name, but it would judge as error if you set the wrong protocol. This plugin provide **ImageSocket.TCP** that can set the socket as tcp mode.       
Notice! This function should be the first function that is called, or the backward function would give error message.  
</br>   
</br>   

* `imageSocket.getSocket(10)`
* `imageSocket.connect()`
* `imageSocket.send(getImage())`
* `imageSocket.close()`