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
        imageSocket.send(getImage());            // You should define getImage() function by yourself

        imageSocket.close();
    } catch (IOException e) {
        e.printStackTrace();
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
```