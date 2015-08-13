# Welcome to the iStorageLocker wiki!

## TCP Package Format：

    Delimiter: 0xAA 0x44
    Payload Length: 4 bytes, little-endian
    Payload...
    Checksum: 1 byte, sum of all bytes above

### Payload Format：
    CommandCode, 1 byte
    BSON Data, Other bytes (empty allowed)

***

## PC->Device
### QueryNodeList

    CommandCode: 0x04
    BSON Data: N/A

#### Device response: 

    ResponseNodeList
    [RfidData] …

### WhoAmI
    CommandCode: 0xFD
    BSON Data: N/A

#### Device response: ResponseWhoAmI

### BarcodeCommand
    CommandCode: 0x20
#### BSON Data:
```
DECLARE_CLASS(StrCommand)
{
public:
    string Command;
};
```             
#### Device response: CommandResponse

***
## Device->PC
### Heartbeat (Active)
    CommandCode 0x00
#### BSON Data:
```
DECLARE_CLASS(HeartBeat)
{
public:
    uint64_t times;
};
```
### ResponseNodeList
    CommandCode: 0x04
#### BSON Data:
```
DECLARE_CLASS(NodeList)
{
public:
    int[] NodeIds;
};
```

### RfidData (Active and passive)
CommandCode: 0x0E
#### BSON Data:
```
DECLARE_CLASS(RfidDataBson)
{
public:
    int NodeId;
    int State;
    string CardId;
    string PresId;
};
```
### ResponseWhoAmI
CommandCode: 0xFD
#### BSON Data:
```
DECLARE_CLASS(SyetemInfo)
{
public:
    string Product;
    uint32_t Version;
    uint32_t CpuId;
    byte[] MacAddress;
};
```

### CommandResponse
CommandCode: 0x14
#### BSON Data:
```
DECLARE_CLASS(CommandResult)
{
public:
    int NodeId;
    int Command;
    bool Result;
};
```

## BarcodeCommand string spec:

* “MAN PUT”                                  Prepare to put a prescription into an empty cabinet
* “MAN PUTID presID”                   Put presID linked prescription into an empty cabinet
* “MAN OPEN”                                Open an empty cabinet for preparing an basket with RFID, in which presID stored
* “MAN OPEN nodeID”                   Force to open the cabinet with nodeID
* “presID”

1. Open corresponding cabinet to get the prescription by presID;
2. After “MAN PUT”, Put presID linked prescription into an empty cabinet.

### BSON Spec: http://bsonspec.org/
