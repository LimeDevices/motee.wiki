Device's number
---------------
Device number is set by input from pins A0 and A1, which can be tied
to VCC, GND, or left open. No two motee's with same id can be attached
to same microcontroller.

|  ID  |  A1 pin  |  A0 pin  | Address | 
| :--: | :------: | :------: | :-----: | 
| 0    | GND      | GND      | 0xC0    | 
| 1    | GND      | open     | 0xC2    | 
| 2    | GND      | VCC      | 0xC4    |
| 3    | open     | GND      | 0xC6    |
| 4    | open     | open     | 0xC8    |
| 5    | open     | VCC      | 0xCA    |
| 6    | VCC      | GND      | 0xCC    |
| 7    | VCC      | open     | 0xCE    |
| 8    | VCC      | VCC      | 0xD0    |


In most cases device's id is written on it. 
