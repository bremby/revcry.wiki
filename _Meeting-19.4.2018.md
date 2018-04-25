## Agenda
### Progress
* took time off to rest, now I'm back in business
* worked a bit on the TEA alg, did more research into how Vale code works

### Questions (perhaps more targeted at myself)
* what's the preferred way of implementing stuff in Vale? E.g. array access seems ambiguous, you either use the high-level []-operator or the low-level Store instructions with array pointer, offset and sizeof(type).
  - A: _The high-level expressions are likely valid only in pre/postconditions and ghost/inline expressions as verification calculations._
* on a related note, how do we encode the properties we want to check?
  * do we want to prove anything else than the fact that we clean up?
    - A: _No._
  * where do we store data from the perspective of Vale? *mem, memory, stack*?
    - A: _Global data in heap, temporary data on stack._
