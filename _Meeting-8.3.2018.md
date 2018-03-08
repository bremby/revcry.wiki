## Agenda
### Progress
* kept reading the sources referenced in the last meeting
  - it's pretty dense and difficult to read without the background
  - I also looked at a few of their cited papers, a bit more useful
* I wrote the basic thesis outline ... [[link|Thesis-outline]]
### Questions
* Am I expected to understand the formal verification in F*/HACL*? I'd like to, but is there time?
  - A: _No, lol._
* I think it's time to start writing the thesis; I can't keep it all in my head. Should I do that?
  - A: _Yes, definitely._
* Is there something more to research first?
  - A: _No._
#### Specific questions
* How to make sure Jana is crypto-safe?
  - A: _We don't. We can make timing-based side channel resistant code, and we can argue about the translated C code from it._
* what is a limb?
  - A: _Maybe a bigint, but it may be relevant to ghosting below._
* what is ghosting?
  - A: _Possibly a hack to make formal verification easier. Reference: [paper](https://www.fstar-lang.org/papers/mumon/paper.pdf), chapter 4. "Translucent abstractions with GHOST"_
* more examples of state leakage other than just leaving data in memory?
  - **dammit I forgot about this**
* there's not much to do about cache-based leakage, the algorithm designers are responsible for that.
  - A: _Correct._
* timing leakage. How do I approach this with a Haskell-interpreted interpreter?
  - A: _See the answer to the first specific question._
* do we have to re-implement the algorithms cleanly to get the advantages?
  - is Bennett's trick detrimental for our cause?
    - it's sole purpose is when in-place operations are impossible or hard to do, like operating with irreversible operators, so no. I think.
      - A: _Correct._