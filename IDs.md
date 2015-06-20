Device's number
---------------
Device number is set by input from pins A0 and A1, which can be tied
to VCC, GND, or left open. No two motee's with same id can be attached
to same microcontroller.

|  ID  |  A1 pin  |  A0 pin  |
| :--: | :------: | :------: |
| 0    | GND      | GND      |   
| 1    | GND      | open     |   
| 2    | GND      | VCC      |   
| 3    | open     | GND      |   
| 4    | open     | open     |   
| 5    | open     | VCC      |   
| 6    | VCC      | GND      |   
| 7    | VCC      | open     |   
| 8    | VCC      | VCC      |   

In most cases device's id is written on it. 
