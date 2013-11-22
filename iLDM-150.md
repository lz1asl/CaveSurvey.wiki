iLDM Bluetooth Protocol
-----------------------

Establish connection:
- Discover the device
- Cancel the discovery
- Get BluetoothSocket as a client calling createInsecureRfcommSocketToServiceRecord to 00001101-0000-1000-8000-00805F9B34FB (see http://developer.android.com/reference/android/bluetooth/BluetoothDevice.html - createInsecureRfcommSocketToServiceRecord(UUID))


Sending a message:
- Prepare command as a hexadecimal String and encode to byte array - "D5 F0 " + command + " 0D" (spaces only for visibility), where command codes vary from "E0" to "EF"
- Write to the BluetoothSocket.getOutputStream()

Handle response:
- Thread to retry reading in a byte buffer
- Messages are 25b long?
- Starting "-43" bytes are removed
- 25th byte should be 13 (data validation) 
- Valid packet is extracted
- bytes:
  - byte 4: error code
  - byte 7: measure unit, index for " ", "m", "in", "in+", "ft", "ft&in"

MeterMode Commands:
- 0 = Single
- 1 = Continuous
- 2 = Area
- 3 = Volume
- 4 = TwoTriangle
- 5 = ThreeTriangle1
- 6 = ThreeTriangle2
- 7 = DipDistance
- 8 = Addition
- 9 = subtraction
- 10 = Timing
- 11 = Stakeout
- 12 = AutoHorizontal
- 13 = AutoVertical
- 14 = AutoThreeTriangle1
- 15 = AutoThreeTriangle2