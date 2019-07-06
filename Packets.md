# About RS Packets

## Overview
- the `client.java` class has the logic for decoding incoming `ServerPackets` using methods like `readByte()`, `readInt()`, etc from the `Buffer.java` class
- the `Buffer.java` class also contains methods for transposing varying bytes; some packets need different transposing than others, and some need none

### Packets
- `opcode`
- `length`
 - `VARIABLE_SHORT`(-2) - reads length as unsigned short
 - `VARIABLE_BYTE`(-1) - reads length as unsigned byte
 - `FIXED`(#)
- `direction`
 - `client->server`
 - `server->client`

---

## RSmod Packets (packets.yml)

### Direction
- `client->server` <u>(in-packets)</u> definitions are housed in `ClientPacket.java`
- `server->client` <u>(out-packets)</u> definitions are inside `ServerPacket.java`

### Message
- `message` - implementation consists of a `Message` and potentially unique `Encoder`
 - `Encoders` implement the outgoing structure for `ServerPackets`
- `type` - depends on packet definition length
        length to type
        -2 -> VARIABLE_SHORT
        -1 -> VARIABLE_BYTE
         # -> FIXED
- `opcode` - single byte (0 to 255 in decimal)
- `length`(if type is `FIXED`)

### Structure
> documentation courtesy of Graham and found in gg.rsmod.net package classes

read from top to bottom and includes:
- `name`
- `sign`(optional)
 - `UNSIGNED`
 - `SIGNED`(assumed default)
- `order`(optional)  - refers to the Endianness
 - `LITTLE` - byte order is reversed (low to high)
 - `MIDDLE` - also known as Mid-Little Endian (CDAB order)
 - `INVERSED_MIDDLE` - also known as Mid-Big Endian (BADC order)
 - `BIG`(assumed default) - standard byte order (high to low)
- `type` - byte size
 - `BYTE`
 - `SHORT`
 - `TRI_BYTE`
 - `INT`
 - `LONG`
 - `BYTES`
 - `SMART`
 - `STRING`
><details>
><summary>size from byte lengths</summary>
>BYTE - 1 byte in length<br>
>SHORT - 2 bytes in length<br>
>TRI_BYTE - 3 bytes in length<br>
>INT - 4 bytes in length<br>
>LONG - 8 bytes in length<br>
>BYTES - variable length (first struct unsigned byte determines type/size)<br>
>SMART -
>STRING - variable length ending with \0 byte
></details>
- `trans` - represents the transformation applied to the given field's bytes
 - `ADD` - Adds `128` to the value when it is written, takes `128` from the value when it is read (also known as type-A or Additive Offset Transformation)
 - `SUBTRACT` - Subtracts the value ***from*** `128` (also known as type-S or Subtractive Offset Transformation)
 - `NEGATE` - Negates the value (also known as type-C or Complimentary Transformation)
 - `NONE`(assumed default) - No transformation is done
