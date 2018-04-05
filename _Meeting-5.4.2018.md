## Agenda
### Progress
* [[here's the agenda for last week|_Meeting-29.3.2018]]
* wrote another bit for the conference paper, pushed into a separate branch "section2"
* finished debugging the rotation under modular arithmetic; I don't deal with numbers that are negative in 32bit int
* implemented Salsa20 and Chacha20. Salsa is weird, Chacha is much nicer
### Questions
* how do we deal with the rotations? I can either:
  - not use modular arithmetic provided by Janus and enforce it manually in code - *stupid*
  - co-implement (with Michael) rotations as a binary operator in Janus/Jana - may be difficult due to rotations in Haskell, unsure about it, but it looks like Haskell doesn't support it natively, the code is commented out
  - co-implement (with Michael) unsigned ints as a type - may be difficult, Jana assumes Int whenever possible
  - ignore them for now (leave the code broken)
  - A: _add types and operators and document it in the thesis._
* I think there are 3 things I need to do before we submit the application for the conference paper:
  - [X] ~~implement Chacha20, because I think that should be the algorithm to compare between implementations~~
  - [X] ~~work on the actual paper text for submission~~ (done until meeting, needs criticizing)
  - [ ] evaluate translation to Vale, as discussed previously.
    - A: _manually implement some algorithm(s) in Vale and see how it goes._

