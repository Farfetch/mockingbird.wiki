## Configuring Device

1. <a href="#iOS">iOS</a>
1. <a href="#android">Android</a>

<a name='iOS'/>

## iOS

The following steps are applied for real device and simulator as well.

### Configuring device or simulator

1. Go to Settings app
1. Tap wi-fi menu
1. Select the same network as computer running mockingbird
1. On HTTP PROXY tap ‘Configure Proxy’
1. Select 'Manual'
1. Set the Server Ip (computer Ip) and Port: `8080`. Save!
1. Done!

### Installing certificate

After configure your device, open Mockingbird. Then:

1. On top-right side, start the server by clicking on 'Server' and 'Proxy' 
1. On device or simulator, open the browser and go to: `mitm.it`
1. Tap the target platform to install certificate
1. After installation, go to device's Settings app
1. Tap on `GENERAL > PROFILE`, select mitmproxy profile and finish installation
1. Tap On `GENERAL > ABOUT > CERTIFICATE`, go to Trust Settings and activate mitmproxy
1. Done!

<a name='android'/>

## Android

The following steps are applied for real device and simulator as well.

### Configuring device or simulator

1. Go to Settings app
1. Tap on Connections
1. Tap wi-fi menu
1. Select the same network as computer running mockingbird
1. Open the connection’s config screen
1. Select 'Advanced'
1. Select 'Manual' on Proxy item
1. Set the Server Ip (computer Ip) and Port: `8080`. Save!
1. Done!

### Installing certificate

After configure your device, open Mockingbird. Then:

1. On top-right side, start the server by clicking on 'Server' and 'Proxy' 
1. On device or simulator, open the browser and go to: `mitm.it`
1. Tap the target platform to install certificate
1. Set a certificate name and tap OK
1. Done!
