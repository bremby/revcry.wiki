## Agenda
### Progress
* finished writing RC5 in Janus, but still not haven't run/debugged it
  - the interpreter can't modify array elements, waiting for a fix
* struggling with Cabal, Stack and the interpreter implementations
  - I managed to install both in the end, but, due to lack of experience with Cabal and Stack, it was rather painful
* battling RFun, the differences between the two versions, the interpreter
  - I think I need to write down the grammar
### Questions
* how to specify Peano numbers as arguments? E.g. executing "plus Z (S Z)" should work
  - _Turns out the parser is slightly broken._

