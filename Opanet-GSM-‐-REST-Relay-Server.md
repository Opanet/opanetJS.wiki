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
      <script type="text/javascript" src="http://localhost/Scripts/jquery-1.9.1.js"></script>
      <script type="text/javascript" src="http://localhost/Scripts/jquery.signalR-2.2.2.min.js"></script>
      <script type="text/javascript" src="http://localhost/signalr/hubs"></script>
      <script type="text/javascript" src="http://localhost/Scripts/opanet.js"></script>
    </head>
    <body>
      <script type="text/javascript">
        opanet.ready(function () {});
      </script>
    </body>
    </html> 