General
=====================
There are some general function that you can use in both mode.

Method
------------------------------
The following explain the usage of these function:
* `imageSocket.getSendTime()`       
</br>   
This function would tell you the time that you spend in sending. **You should use it after you send the image.**
</br>   
</br>   
</br>   
     
* `imageSocket.disableLog()`       
</br>   
This function would disable the log of this plugin. There're two option you can assign. `ImageSocket.forbid_all` would close the whole log included the error message. I don't recommend you assign this parameter during your development. `ImageSocket.forbid_verbose` would close the verbose log only. We only provide these two parameter, you can add the external one and pull it to this project.
</br>   
</br>   
</br>   
     