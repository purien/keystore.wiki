# Windows Keystore Demonstration

## What do you need ?
* A windows laptop
* A javacard 3.0.4 (or more)
* A smartcard reader

## Example of javacard: ACOSJ 40K (about 10€)
* https://www.smartcardfocus.com/shop/ilp/id~790/acosj-dual-interface-java-card-40k/p/index.shtml

## Example of smartcard reader: SCR3310 V2 USB (about 15€)
https://www.smartcardfocus.com/shop/ilp/id~864/scr3310-v2-usb-smartcard-reader/p/index.shtml



## Download the software for windows
* https://github.com/purien/keystore/raw/main/DemoWin32.zip
* unzip the zip  archive somewhere

## Flash the javacard
* ./MakeCard/load_tls_se_304.bat
* TLS1.3 server name is ethertrust
* The server echoes incoming messages
* The message "quit" disconnects the server
# 
## Start the TLS server for windows
* ./keystore
* the server runs on port 7777

## Start the openssl client
* ./openssl_client.bat
* type a message ended by RETURN
* the message is echoed by the javacard TLS1.3 server
* "quit" to disconnect
