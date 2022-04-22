**Serial form** of a byte sequence (named "input bytes") is a plain text following rules below :

**1. &ndash;**
A **serial character** represents a 5-bits sequence according to the following table :

|           | ..000 | ..001 | ..010 | ..011 | ..100 | ..101 | ..110 | ..111 |
|:---------:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| **00...** |  `A`  |  `B`  |  `C`  |  `D`  |  `E`  |  `F`  |  `G`  |  `H`  |
| **01...** |  `I`  |  `J`  |  `K`  |  `L`  |  `M`  |  `N`  |  `O`  |  `P`  |
| **10...** |  `Q`  |  `R`  |  `S`  |  `T`  |  `U`  |  `V`  |  `W`  |  `X`  |
| **11...** |  `Y`  |  `Z`  |  `3`  |  `4`  |  `6`  |  `7`  |  `8`  |  `9`  |

**2. &ndash;**
A **serial word** is a sequence of 2, 4 or 5 serial characters.
It then represents a sequence of 10, 20 or 25 bits.

**3. &ndash;**
**Core** of a serial word is the largest joint subsequence of the bit sequence represented by this word, so that :
1. subsequence does not contain sequence last bit ;
2. subsequence length is a multiple of 8.

**4. &ndash;**
In a bit sequence represented by a serial word, every bit before the core is `0`.

**5. &ndash;**
A bit sequence represented by a serial word has an even number of `1`.

**6. &ndash;**
A serial word represents a byte sequence whose bits are the core of this word.

**7. &ndash;**
A **serial word group** is a sequence of 5 5-characters serial words.
Word separator is a single space.

**8. &ndash;**
A **serial line** is a sequence of 4 serial groups.
Group separator is a triple space.

**9. &ndash;**
A **paragraph** is a sequence of 5 serial lines.
Line separator is a single LF or CRLF.

**10. &ndash;**
A **section header** is the following sequence on a single plain text line :
* `(Section `,
* the section number,
* `)`

**11. &ndash;**
A **section** is a sequence header followed by 5 paragraphs.
There are single empty lines between header and first paragraph, and between paragraphs.

**12. &ndash;**
Sections are sequentially numbered, starting with 1.

**13. &ndash;**
A **content part** is a sequence of sections, so that :
1. Last section of the part may contain less than 5 paragraphs ;
2. Last paragraph of this last section may contain less than 5 serial lines ;
3. Last line of this last paragraph may contain less than 4 serial word groups ;
4. Last group of this last line may contain less than 5 serial words ;
5. Last word of this last serial word group may contain less than 5 characters ;
6. Section separator is a pair of empty lines.

**14. &ndash;**
A **serial form** is the following sequence :
1. a content part, which represents input bytes,
2. 2 empty lines,
3. a line of 10 hyphens,
4. a hash part, which is a partial serial line that represents bytes of the SHA-256 hash of input bytes.