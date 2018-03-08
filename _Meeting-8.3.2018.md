## Agenda
### Progress
* kept reading the sources referenced in the last meeting
  - it's pretty dense and difficult to read without the background
  - I also looked at a few of their cited papers, a bit more useful
* I wrote the basic thesis outline ... [[link|Thesis-outline]]
### Questions
* Am I expected to understand the formal verification in F*/HACL*? I'd like to, but is there time?
* I think it's time to start writing the thesis; I can't keep it all in my head. Should I do that?
* Is there something more to research first?
#### Specific questions
* How to make sure Jana is crypto-safe?
* what is a limb?
* what is ghosting?
* more examples of state leakage other than just leaving data in memory?
* there's not much to do about cache-based leakage, the algorithm designers are responsible for that.
* timing leakage. How do I approach this with a Haskell-interpreted interpreter?
* do we have to re-implement the algorithms cleanly to get the advantages?
  - is Bennett's trick detrimental for our cause?
    - it's sole purpose is when in-place operations are impossible or hard to do, like operating with irreversible operators, so no. I think.