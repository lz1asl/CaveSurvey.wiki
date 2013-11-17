iLDM Bluetooth Protocol
-----------------------

Establish connection:
- Discover the device
- Cancel the discovery
- Get BluetoothSocket as a client calling createInsecureRfcommSocketToServiceRecord to 00001101-0000-1000-8000-00805F9B34FB (see http://developer.android.com/reference/android/bluetooth/BluetoothDevice.html - createInsecureRfcommSocketToServiceRecord(UUID))


Sending a message:
- Prepare command as a hexadecimal String and encode to byte array - "D5 F0 " + str + " 0D" (spaces only for visibility), where command codes vary from "E0" to "EF"
- Write to the BluetoothSocket.getOutputStream()

Handle response:
- Thread to retry reading in a byte buffer
- Messages are 24b long?
- Starting "-43" bytes are removed
- 24th byte should be 13 (data validation) 
- Valid packet is extracted
