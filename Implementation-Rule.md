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
