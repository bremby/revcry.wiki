## Agenda
### Progress
* pre-selected some algorithms
  - those should be fine in Janus, but may be difficult to implement in rFun; I don't know what to do about that, yet
* implemented encipher function from Simon (NSA), key expansion is not done yet
  - it was a bit tricky at first, but that was just my poor understanding
  - untested
* implemented Speck (NSA)
  - untested
### Questions
* what now, with Simon and Speck?
  - A: _Come up of the outline of the final report. Think of the side channel attacks possible on the implementation of crypto algorithms and discuss it. See Ken's sources below._
* how's the Janus fix coming? (array item in function arguments)
  - A: _It should be ready._
---

* *Ken:*
  - [HACL* is a formally verified cryptographic library in F*](https://github.com/mitls/hacl-star)
  - HACL* is [used in Firefox 57+](https://blog.mozilla.org/security/2017/09/13/verified-cryptography-firefox-57/)
  - Paper presented at ICFP'17: [Verified Low-Level Programming Embedded in F*](https://arxiv.org/abs/1703.00053)
  - See section 3 of [Vale: Verifying High-Performance Cryptographic Assembly Code](https://project-everest.github.io/assets/vale2017.pdf) for an example information leakage analysis
