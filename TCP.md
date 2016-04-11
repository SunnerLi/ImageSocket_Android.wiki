TCP mode 
=====================
In TCP mode, it would create one socket to transfer.

Usage
---------------------
The following is the creation of tcp socket. It is just like the usual socket create process.
The first input is the **host address of PC**, and the second input is the **destination port** (PC port). The two input is the same as the usual tcp socket that google provide.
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
Method
------------------------------
The following explain the usage of these function:
* `imageSocket.setProtocol(ImageSocket.TCP)`       
</br>   
This function would set the protocol of the socket. Though the tcp or udp mode would both use the same function name, but it would judge as error if you set the wrong protocol. This plugin provide **ImageSocket.TCP** that can set the socket as tcp mode.       
Notice! This function should be the first function that is called, or the backward function would give error message.  
</br>   
</br>   
</br>   
     
* `imageSocket.getSocket(10)`       
</br>   
As usual TCP socket, the exception would occure if the socket is failed to connect. This function would connect again for several times. The input is **the number of re-connection** while it connect fail. If the connection is built at first time, it won't break and connect again.    
</br>   
</br>   
</br>   
     
* `imageSocket.connect()`       
</br>   
After calling this function, the image socket would try to connect to PC. The `getSocket` function had called connect function in the detail, so you can connect to server without calling this function if you call getSocket first.    
</br>   
</br>   
</br>   
     
* `imageSocket.getInputStream()`       
</br>   
As the usual TCP socket process, you should get the outputStream to transfer the data. So does this plugin.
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
Close the socket after transferring the image.
</br>   
</br>   
</br>   
     
Implementation Rule
------------------------
* The socket can just use one time. After you close the socket, you should create the socket again. If you reuse the socket, the error message would occure. The create way just show follow:
```java
    ImageSocket imageSocket = new ImageSocket(oppositeHost, 12345);    // Fist time to create socket
    ....
    (Some Implementation)
    ....
    imageSocket = new ImageSocket(oppositeHost, 12345);    // create socket again
```    
* After it transfer the image, you should close the socket finally as usual socket implementation.    
</br>   
* If you use TCP socket, the input of `getSocket` can just be integer. **alternative function using would get error too !!!**    
</br>   
