## Agenda
### Progress
* thesis contract approved
* TEA/XTEA/XXTEA implemented without too much trouble
* RC5 on the way, seems somewhat more difficult
### Questions
* crypto book - can I still keep it for now?
  - A: _yes, until April_
* reversible multiplication with 32-bit int on the extended playground?
  * can bit shifts be replaced by that multiplication without changing the cryptographic properties?
    * as far as I understand it, they are completely equivalent; let's have bit shift operators in Janus
* extending Janus even more: pointers (mutable references), macros (common expressions), bit rotations
  - A: _pointers are probably irreversible, or unhelpful; macros can be done using a preprocessor like cpp or m4; bit rotations are probably fine_
* RC5: key encoding is hard; it may require some crypto analysis on its own, or some complicated code, that will abuse global memory and partially uncall the setup for cleanup
  - A: _both are possibilities, but let's not bother with it for now. One idea though: maybe the crypto algorithms could be written better, since the RC5 key extension loop is not very readable and the authors themselves admit it's difficult to reverse it. So far it looks like the non-reversibility stems from the lack of understanding of what's really going on rather than on some cryptographic property._
* next steps?
  - A: _try implementing something in rFun, look for more literature on crypto in functional languages, maybe do a RC5-look-alike algorithm for now._