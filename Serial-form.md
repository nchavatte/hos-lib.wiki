Every byte sequence can be converted into **serial words**, that are grouped in **serial lines**, that constitute **sections**, that are the body of the **serial form** of the byte sequence.

## Serial words

Every 1, 2 or 3-bytes sequence can be converted into a **serial word**, as shown in the following example.

From the byte pair `0F A1`, written `00001111 10100001` in binary notation :
1. A trailing bit, called **parity bit**, is added in order to get an even count of `1` : `00001111 10100001 1` ;
2. Leading `0` are added, if necessary, until the bit count is a multiple of 5, which results in the **word binary form** : `000 00001111 10100001 1` ;
3. Bits are grouped 5 by 5 : `00000 00111 11010 00011` ;
4. Each 5-bits group is converted into a character according to the table below to get the serial word : `AH3D`.

|           | ..000 | ..001 | ..010 | ..011 | ..100 | ..101 | ..110 | ..111 |
|:---------:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| **00...** |  `A`  |  `B`  |  `C`  |  `D`  |  `E`  |  `F`  |  `G`  |  `H`  |
| **01...** |  `I`  |  `J`  |  `K`  |  `L`  |  `M`  |  `N`  |  `O`  |  `P`  |
| **10...** |  `Q`  |  `R`  |  `S`  |  `T`  |  `U`  |  `V`  |  `W`  |  `X`  |
| **11...** |  `Y`  |  `Z`  |  `3`  |  `4`  |  `6`  |  `7`  |  `8`  |  `9`  |

## Serial lines

Every numbered byte sequence, from 1 to 60 bytes, can be converted into a **serial line** as follows :
1. Bytes are grouped 3 by 3 (the last group may contain less than 3 bytes) ;
2. Byte groups are converted into word binary forms ;
3. Sequence number and all word binary forms are aligned on last bit and are bitwise-XOR-ed to get the **line checksum** ;
4. All word binary forms and trailing line checksum are converted into serial words separated with spaces to get the serial line.

## Serial form bodies

Every byte sequence can be converted into a **serial form body**, which is a plain text, as follows :
1. Bytes are grouped 60 by 60 (the last group may contain less than 60 bytes) ;
2. Groups are sequentially numbered, starting with 0 ;
3. Numbered groups are converted into serial lines ;
4. Lines are grouped 25 by 25 to get **sections** (the last section may contain less than 25 lines) ;
5. A **header line** is added at the top of each section (for example, `(Section 12)` is the 12<sup>th</sup> section header line) to get the serial form body.

## Serial forms

The **serial form** of a byte sequence is a plain text formed as follows :
1. The opening line : `----------BEGIN HOS FORM----------`,
2. A line starting with `Content-length: ` followed by the sequence byte count,
3. An empty line,
4. The serial form body,
1. The closing line : `----------END HOS FORM----------`.

Further empty lines may be added wherever in the serial form,
so do further spaces between serial words.
