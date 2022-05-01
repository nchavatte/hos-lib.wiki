Below is a procedure to generate a source file and the related serial form file for the serialization/deserialization testing.

## Base

1. Write sequentially all the 32 serial form characters with their binary forms on 8 lines :
```
A 00000 B 00001 C 00010 D 00011
E 00100 F 00101 G 00110 H 00111
I 01000 J 01001 K 01010 L 01011
M 01100 N 01101 O 01110 P 01111
Q 10000 R 10001 S 10010 T 10011
U 10100 V 10101 W 10110 X 10111
Y 11000 Z 11001 3 11010 4 11011
6 11100 7 11101 8 11110 9 11111
```

2. Complete each line with a character-binary-form pair to get an even count of `1` :
```
A 00000 B 00001 C 00010 D 00011 A 00000
E 00100 F 00101 G 00110 H 00111 F 00101
I 01000 J 01001 K 01010 L 01011 J 01001
M 01100 N 01101 O 01110 P 01111 M 01100
Q 10000 R 10001 S 10010 T 10011 R 10001
U 10100 V 10101 W 10110 X 10111 U 10100
Y 11000 Z 11001 3 11010 4 11011 Y 11000
6 11100 7 11101 8 11110 9 11111 7 11101
```

## Source file generation

1. Start an new plain text file `source.0.b64.txt` with 25 lines of 80 `A`.

2. Remove all serial form characters and every line last bit from result of base step 2 :
```
00000 00001 00010 00011 0000
00100 00101 00110 00111 0010
01000 01001 01010 01011 0100
01100 01101 01110 01111 0110
10000 10001 10010 10011 1000
10100 10101 10110 10111 1010
11000 11001 11010 11011 1100
11100 11101 11110 11111 1110
```

3. Group bits 6 by 6 :
```
000000 000100 010000 110000
001000 010100 110001 110010
010000 100101 010010 110100
011000 110101 110011 110110
100001 000110 010100 111000
101001 010110 110101 111010
110001 100111 010110 111100
111001 110111 110111 111110
```

4. Convert each 6-bits group into base-64 character and write it on a single line :
```
AEQw IUxy QlS0 Y1z2 hGU4 pW16 xnW8 533+
```

5. Complete `source.0.b64.txt` with this line.

6. Convert the base-64 content of this file to bytes and write them into `source.0.bin` with, for example, the following PowerShell scfipt :
```powershell
$b64 = [System.IO.File]::ReadAllText("source.0.b64.txt")
$bytes = [System.Convert]::FromBase64String($b64)
[System.IO.File]::WriteAllBytes("source.0.bin", $bytes)
```

## Serial form file generation

1. Start a plain text file `serial-form.0.txt` as follows :
```
----------BEGIN HOS FORM----------
Content-length: 15124

(Section 1)
```

2. Add 5 paragraphs of 5 lines of 4 groups of 5 words `AAAAA`,
with an empty line before each paragraph,
a triple space after each group
and single spaces between words in groups.

3. Complete these 25 lines respectively with the words from `AAAAA` to `AAAAY`.

4. Add the following line between 2 empty lines :
```
(Section 2)
```

5. Into the result of base step 2, insert a leading line so that this line contains spaces and ends with number 25 in binary form :
```
                                  11001
A 00000 B 00001 C 00010 D 00011 A 00000
E 00100 F 00101 G 00110 H 00111 F 00101
I 01000 J 01001 K 01010 L 01011 J 01001
M 01100 N 01101 O 01110 P 01111 M 01100
Q 10000 R 10001 S 10010 T 10011 R 10001
U 10100 V 10101 W 10110 X 10111 U 10100
Y 11000 Z 11001 3 11010 4 11011 Y 11000
6 11100 7 11101 8 11110 9 11111 7 11101
```

6. Complete with a line so that each bit is XOR of bit column above :
```
                                  11001
A 00000 B 00001 C 00010 D 00011 A 00000
E 00100 F 00101 G 00110 H 00111 F 00101
I 01000 J 01001 K 01010 L 01011 J 01001
M 01100 N 01101 O 01110 P 01111 M 01100
Q 10000 R 10001 S 10010 T 10011 R 10001
U 10100 V 10101 W 10110 X 10111 U 10100
Y 11000 Z 11001 3 11010 4 11011 Y 11000
6 11100 7 11101 8 11110 9 11111 7 11101

A 00000 A 00000 A 00000 A 00000 Z 11001
```

7. Remove all the binary content :
```
ABCDA
EFGHF
IJKLJ
MNOPM
QRSTR
UVWXU
YZ34Y
67897

AAAAZ
```

8. Write serial words on a single line and insert triple space before 6<sup>th</sup> and 9<sup>th</sup> words :
```
ABCDA EFGHF IJKLJ MNOPM QRSTR   UVWXU YZ34Y 67897   AAAAZ
```

9. Complete `serial-form.0.txt` with this line and the following one :
```
----------END HOS FORM----------
```