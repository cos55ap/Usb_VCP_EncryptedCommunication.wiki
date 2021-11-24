The communication with the board is a serial one, it is done through the USB port through the Virtual COM Port technology.
Executing an command involves at least 2 calls transmitted (TX) and 2 incoming calls (RX) paired in the 1 to 1 relationship.
The duration of the whole process is less than 0.5 seconds. 

![Communication](https://github.com/cos55ap/UsbEncryptedComunication/blob/master/SecureTest/Wiki/Commnication.png)

PC <> Board communication is one that involves transmitting the command and then validating it through a secure system using a combination of technologies, as follows:
* The PC sends the execution command to the board;
* Through the 'Rolling code' technology the board transmits a unique and unpredictable combination of 64-bit packets with the role of being validated by the PC (even if it was intercepted, the chance for it to be repeated is purely accidental; the mathematical formula is: 252 combinations taken 8 =>![Result](https://github.com/cos55ap/UsbEncryptedComunication/blob/master/SecureTest/Wiki/CombinationFormula.png));
* As a physical correction, the result obtained is divided by the degree of uniformity of the random method (from tests to packages of 100,000 combinations was 17/252, approx. 7%);
* The PC by applying an algorithm under the ‘Block Cipher’ technique encrypts the 64-bit packet, the result is sent to the board (The ‘Block Cipher’ encryption technique is the basis of the most powerful encryption algorithm used in the field of Wireless communication, A.E.S.) 
![Block Cipher](https://github.com/cos55ap/UsbEncryptedComunication/blob/master/SecureTest/Wiki/BlockCipher.png)
* In principle, the ‘Symmetric Cryptography’ technique validates the received packet using the same encryption algorithm;
* At the time of validation the board has a series of additional security keys such as: 
> * ‘Atomic’ command; if the current communication is interrupted / reset by a new command, a new validation of a new key is required (the old validation is no longer valid);
> * Unique communication; each card has a 64-bit private key which makes a random code encrypted on one card, can not be valid on another card;
> * Timed communication: if the duration of a validation exceeds a short period of time (milliseconds, seconds) the transmitted key is no longer valid;
> * Single restart; for each hardware restart, 2 protection procedures are applied in order not to repeat the same numbering sequences: 
> > * the granulation of the algorithm for generating the unique keys necessary for the ‘Rolling Code’ technique is modified,
> > * the new number starts from a number generated “randomly” previously saved in the EPROM memory of the board
> > * (two boards with the same private key will desynchronize each other by different restarts) 

Communication example:
https://www.youtube.com/watch?v=ANN7epI0SZM