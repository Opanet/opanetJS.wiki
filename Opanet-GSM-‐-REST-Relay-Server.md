# Opanet GSM - REST Relay Server.  
** The Opanet GSM - REST Relay Server** enables client applications to connect to backend Rest Services without internet access.   
### FEATURES
* 128 Concurrent Connections.     
* 64Kbps Throughput.  
* Network Interfaces: IP, SS7
* Client Runtime (Linux, Windows) 
* Client SDKs (Javascript, C#, Nodejs, java, PHP)

# Javascript SDK
The SDK enables web applications to securely establish a connection with the Opanet GSM - REST Relay Server and make a RESTful request to a backend service without internet access.
## Usage 
<!DOCTYPE html>
    <html lang="en">
    <head>
      <script type="text/javascript" src="http://localhost/signalr/hubs"></script>
      <script type="text/javascript" src="http://localhost/Scripts/opanet.js"></script>
    </head>
    <body>
      <script type="text/javascript">
        opanet.ready(function () {});
      </script>
    </body>
    </html> 

## .connect(address, successHandler, failureHandler) 
Description: Establish a Raw connection with the Relay Server.  

**Address** 
Type: STRING  
A unique number that identifies the Relay Server on a GSM Network.  

**successHandler**  
Type: Function(response)  
A function to execute when connection is successful.

**failureHandler**  
Type: Function(response)    
A function to execute when connection fails.    

     opanet.connect(
    '7600101',
    x=>{console.log(x.sessionId)},
    x=>{console.log(x.message)}
    );  


## .connect(address, privateKey, successHandler, failureHandler) 
Description: Establish a secure (AES 256) connection with the Relay Server.  

**Address** 
Type: STRING  
A unique number that identifies the Relay Server on a GSM Network. 

**privateKey** 
Type: STRING  
Private Key on the Relay Server.  

**successHandler**  
Type: Function(response)  
A function to execute when connection is successful.

**failureHandler**  
Type: Function(response)    
A function to execute when connection fails.    

     opanet.connect(
    '7600101', 
    '2946545a500b46424442150652100116',
    x=>{console.log(x.sessionId)},
    x=>{console.log(x.message)}
    );  

## .send(httpRequest) 
Description: Send HttpRequest via Relay Server.  

**HttpRequest** 
Type: OBJECT  
HttpRequest Object.  

**successHandler**  
Type: Function(response)  
A function to execute when a request is successful.

**failureHandler**  
Type: Function(response)    
A function to execute when a request fails.    

     opanet.send(
    {
       type:'POST',
       url:'https://yourdomain/api',
       data:{ myData:'This is my data' },
       headers: { 'custome-header':'some value' }
    },
    x=>{console.log(x)},
    x=>{console.log(x)}
    );  

## .close(sessionId, successHandler, failureHandler) 
Description: close a connection to the Relay Server.  

**sessionId** 
Type: STRING  
A session identifier.  

**successHandler**  
Type: Function(response)  
A function to execute when the connection is closed.

**failureHandler**  
Type: Function(response)    
A function to execute when connection fails to close.   

 

