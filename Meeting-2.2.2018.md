## Agenda
### Progress
* thesis contract approved
* TEA/XTEA/XXTEA implemented without too much trouble
* RC5 on the way, seems somewhat more difficult
### Questions
* crypto book - can I still keep it for now?
* reversible multiplication with 32-bit int on the extended playground?
  * can bit shifts be replaced by that multiplication without changing the cryptographic properties?
    * as far as I understand it, they are completely equivalent; let's have bit shift operators in Janus
* extending Janus even more: pointers (mutable references), macros (common expressions), bit rotations
* RC5: key encoding is hard; it may require some crypto analysis on its own, or some complicated code, that will abuse global memory and partially uncall the setup for cleanup
* next steps?