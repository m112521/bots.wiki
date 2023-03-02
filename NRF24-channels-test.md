Channels tested separately (one at a time) 
``` c++
// The following settings remained permanent
radio.setDataRate (RF24_1MBPS); 
radio.setPALevel (RF24_PA_HIGH);
radio.openWritingPipe (0x1234567890LL);  
```
***

| Channel  | Status  |
|---|---|
| 1 | works |   
| 2 | works |   
| 3 | works |  
| 4 | works |   
| 5 | works |   
| 6 | works |  
| 7 | works |   
| 8 | works |   
| 9 | works |  
| 10 | works |   
| 11 | works |   
| 12 | works |   


