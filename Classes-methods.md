## RS485Communicator

##### byte inboxCount()
Return the number of messages in the inbox buffer

##### bool ready()
Return the readyness of the serial interface. Since the library uses the standard serial arduino serial interface, this function return the value of Serial.ready()

##### RS485QueueResult queueMessage(RS485Message *_message);
Append in the send buffer a message. The returned value tells you if something broke during buffer append.
See values of RS485QueueResult  enum for more info.

##### RS485Message* popMessage();
Get the oldest received message. If no message are present in the buffer, a null pointer is returned. The function also remove the message from the buffer, freeing it and making space to accept new messages from the serial bus.

##### unsigned long getSentMessageCount();
Get the count of sent messages

##### unsigned long getRecvMessageCount();
Get the count of received messages

##### unsigned long getLenghtErrorCount();
Get the count of errors related to message lenght mismatch

##### unsigned long getCrcErrorCount();
Get the count of crc error occurred

##### unsigned long getTokenCount();
Get the count of exchanged tokens

##### byte getLocalAddress();
Get the local serial address

#### bool haveWritePermission();
Get the current write permission status

***

## RS485Master

##### RS485Master();
Default constructor for the class
    
##### bool begin(byte _dePin, unsigned long _tokenReturnTimeout = 400, unsigned long _baud = 19200);
Setup the bus slave. 
* *_dePin* is the pin to be used to contro the driver enable signal of the RS485 module.
* *_tokenReturnTimeout* is he token return timeout. See wiki for reference.
* *_baud* is the serial baud value. See Arduino Serial speed for reference.

##### void setSlaveAvailability(byte _addr,bool _present);
Set the presence or absence of a specific address. Only present address will be polled by the library     

##### bool getSlaveAvailability(byte _addr);
Get the presence or absence of a specific address.

##### void loop();
Loop function of the library. Must be called at every main() loop cycle

***

## RS485Slave 

##### RS485Slave();
Default constructor of the class

##### bool begin(byte _dePin, byte _myAddress, unsigned long _baud = 19200);
Setup the bus slave.
* *_dePin* is the pin to be used to contro the driver enable signal of the RS485 module.
* *_myAddress* is the RS485 address to be assigned to this instance
* *_baud* The serial baud value. See Arduino Serial speed for reference
The function return true if the serial begin have success, false otherwise

##### void loop();
Loop function of the library. Must be called at every main() loop cycle

***

## RS485Message 

##### RS485Message();
Default constructor of the class

##### enum MessageType
Enumeration for message type.
Values are: *MessageStandard*, *MessageToken*, *UnknownType*

##### bool setDestinationAddress(byte _address);
Set the destination address of this message. Note that the default address on messages is 0 so you can skip this call if you want to send a message to the master.
* *_address* is the destination address. values from 0 to 254
The function return true if set is success, false otherwise

##### byte getDestinationAddress(); 
Get the destination address of the message.

##### byte getSourceAddress(); 
Get the source address of the message.

   
##### bool setByteArrayPayload(byte _b[], byte _arraySize);
Set the payload from a byte array
* *_b* the byte array containing the values to be set
* *_arraySize* the _b array size
The function return false if something goes wrong. True on success.

##### bool setBytePayload(byte _b, byte _index);
Set a single byte in the payload
* *_b* the byte to be set
* *_index* the index where to put the b byte. must be between 0 and RS485_PAYLOAD_LENGTH-1
The function return false if something goes wrong, especially if you use an index out of bounds. True on success.

##### bool setStringPayload(const String &_s);
Set the payload from a string
* *_s* the string to be set
The function return false if something goes wrong, especially if you try to set a string who don't fit the available bytes. True on success.

##### bool getBytePayload(byte _index, byte* _value);   
Get the a single byte from the payload
* *_index* the index of the payload to be get
The function return false if something goes wrong, especially if you use an index out of bounds. True on success.

##### bool getStringPayload(String* s);   
Get a string from the payload
* *_s* a pointer to the string object to be filled
Return true on success, false otherwise

##### bool getArrayPayload(byte* _value, byte *_length);
Get an array of bytes from the payload, starting from the payload first byte.
* *_value** a pointer to byte array to be filled
* *_length* number of bytes to be read. Must be an appropriate value between 1 and RS485_PAYLOAD_LENGTH-1. 
The function return false if something goes wrong, especially if you try to read too many bytes from the buffer. True on success.

##### void setMessageType(MessageType _t);
Set the message type.
*_t* is a value from **MessageType** enum

##### MessageType getMessageType();
Get the message type. The returned value is a value from **MessageType** enum 
    
##### void clean();
Clean and reset the message. Can be used to reuse the already created structure
    
##### byte getReceivedCrcByte();
Get the crc byte value. Can be used to verify the correctness of the message.


##### RS485Message& operator=(const RS485Message& other);
Operator overload for assignment between messages.