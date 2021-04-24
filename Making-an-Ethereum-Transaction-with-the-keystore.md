## Download the demo software kit for Windows

* Download the zip file (keystore-demo.zip) and unzip it.  <br>
-- If JAVA is already installed in your PC, download https://github.com/purien/keystore/blob/main/keystore-demo.zip <br>
-- If JAVA is not installed in your PC, download https://1drv.ms/u/s!Ap4-JxQjUzcfa5npqwHaJFPZu0E?e=Enc8bT  (which includes the JDK, 65MB)
* Modify the file keystore_demo/eth/mypp.txt with your Ropsten Testnet private key.

## Update the GasPrice

Run the command _**GAS_PRICE.bat**_. 

You should get something like: <br>
..\jre\bin\java   -jar ./eapi.jar  ethapi.test.main api-ropsten.etherscan.io 0 null 2 .\a_gasprice.txt <br>
>>https://api-ropsten.etherscan.io/api?module=gastracker&action=gasoracle <br>
<<{"status":"1","message":"OK-Missing/Invalid API Key, rate limit of 1/5sec applied","result":{"LastBlock":"12302127","SafeGasPrice":"55","ProposeGasPrice":"56","FastGasPrice":"57"}}<br>
GasPrice (GWEI): 56 <br>
copy .\a_gasprice.txt  .\eth\mygasprice.txt <br>

* The demo software uses the Ethereum Developer APIs; you can create free Api-Key Token.
* See https://ropsten.etherscan.io/apis for more details.

## Transfer your private key in the keystore

Run the command: _**Make_Key_Keystore.bat**_

You should get something like:

Opening the network script a_net.txt <br>
peer has no cert! <br>
SSL version is TLSv1.3 <br>
SSL cipher suite is TLS_AES_128_CCM_SHA256 <br>
SSL curve name is SECP256R1 <br>
Session timeout set to 500 seconds <br>
Client Random : 2C62632C5D72499C03F7A559A613C778F9BFF57125428D94C6908CC0503BC5FE <br>
TLS1.3 Client is connected <br>
>c 3 >c03 <br>
OK <br>
>X 3 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef >X030123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef <br>
OK <br>
>p 3 >p03
04202C445C1A6CB61BFB30CE153012A4B262A508543C302842A8A31948698A336188979AC26937B41000B4EFA35EC7C4AD6C8A7C829253A760F812D80C0AABC88C  <br>
Public Key: 04202C445C1A6CB61BFB30CE153012A4B262A508543C302842A8A31948698A336188979AC26937B41000B4EFA35EC7C4AD6C8A7C829253A760F812D80C0AABC88C <br>
Ether Address: 34BB44177675C09E7AE4D25F3ECC166F4357C92D <br>

* Your Ethereum Address is written in the file keystore_demo/eth/myeth.txt

## Create a Transaction

Run the script _**Make_transaction_Keystore.bat**_

You should get something like:

From: PublicKey= 04202C445C1A6CB61BFB30CE153012A4B262A508543C302842A8A31948698A336188979AC26937B41000B4EFA35EC7C4AD6C8A7C829253A760F812D80C0AABC88C <br>
From: ETH Address= Len: 20 <br>
34BB44177675C09E7AE4D25F3ECC166F4357C92D <br>
the file a_trans.bin has been successfully verified <br>

* Your transaction is stored in the file a_trans.bin

## Send your transaction to the blockchain

Run the command Send_Transaction.bat

You should see somethings like:

>>https://api-ropsten.etherscan.io/api?module=proxy&action=eth_sendRawTransaction&hex=0xF87101850D09DC3000830186A09434BB44177675C09E7AE4D25F3ECC166F4357C92D808C48656C6C6F20576F726C64211BA0D8D0F54A6D6C11CCF1C3EC59C39A46B0D0ED38C770C29C08708FBBF7EC68BE7A051AA56582720C6996D0E4A53EB0DC58EB1525ADEB4EB9C4DC801F9BCEB89984F <br>
<<{"jsonrpc":"2.0","result":"0x0da510c201b189dd93804cde2bdedc09d015a32ee3ca4972b129d375eb83da56","id":1} <br>
TransactionId: 0x0da510c201b189dd93804cde2bdedc09d015a32ee3ca4972b129d375eb83da56 <br>

* Your transaction identifier is 0x0da510c201b189dd93804cde2bdedc09d015a32ee3ca4972b129d375eb83da56

## Retreive your transaction in the blockchain

Run the command _**View_Transaction.bat**_

* This command lauches the URL https://ropsten.etherscan.io/tx/0x0da510c201b189dd93804cde2bdedc09d015a32ee3ca4972b129d375eb83da56














