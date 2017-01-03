Create character response from https://github.com/luciano7/aoeo/wiki/Packet-Types

|name|size|description|
|----|----|-----------|
|Unknown 1|8 bytes|Unknown.|

```
struct __unaligned __declspec(align(1)) BRequestCreateNewCharacter
{
  _BYTE field_0[4];
  _DWORD field_4;
  _DWORD field_8;
  _DWORD field_C;
  _DWORD packetData;
  _BYTE field_14;
  _BYTE gap_15[3];
  _DWORD field_18;
  _DWORD field_1C;
  _BYTE field_20;
  _BYTE field_21;
  _BYTE field_22;
  _BYTE gap_23;
  _DWORD field_24;
  _BYTE field_28;
  _BYTE field_29;
  _BYTE gap_2A[2];
  int field_2C; -- beginning of packet response data
  int field_30;
  _DWORD field_34;
  int *field_38;
  _DWORD field_3C;
  int *XMLBufferSize;
  int characterStringData;
  char field_48;
};
```