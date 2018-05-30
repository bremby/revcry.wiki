# Lightweight Crypto in Reverse

## Planning

1. select algorithms [1-2 day(s)]
  - block ciphers
  - hashing functions
  - stream ciphers
  - more?
2. implement them in Janus [? weeks]
  - note down what's difficult, how the language could be improved, interpreter bugs, programming techniques (e.g. Bennett's trick) any other thoughts
3. if possible, implement them in RFun [? weeks]
  - note down the same points
  - discuss differences between RFun versions 1, 2 and currently developed 3
4. look into linear Haskell (Hask-LL) [~3 days]
  - does it make Haskell reversible? why?
5. discuss RFun v3 development, maybe join the effort if the other side is interested
6. search through literature for more sources [~2 weeks]

### Also to do:
[X] read the book

## Meetings
* [[Meeting 02.2.2018|_Meeting-2.2.2018]]
* [[Meeting 15.2.2018|_Meeting-15.2.2018]]
* [[Meeting 22.2.2018|_Meeting-22.2.2018]]
* [[Meeting 01.3.2018|_Meeting-1.3.2018]]
* [[Meeting 08.3.2018|_Meeting-8.3.2018]]
* [[Meeting 15.3.2018|_Meeting-15.3.2018]]
* [[Meeting 20.3.2018|_Meeting-20.3.2018]]
* ~~[[Meeting 29.3.2018|_Meeting-29.3.2018]]~~
* [[Meeting 05.4.2018|_Meeting-5.4.2018]]
* [[Meeting 12.4.2018|_Meeting-12.4.2018]]
* [[Meeting 19.4.2018|_Meeting-19.4.2018]]
* [[Meeting 25.4.2018|_Meeting-25.4.2018]]
* [[Meeting 09.5.2018|_Meeting-9.5.2018]]
* [[Meeting 16.5.2018|_Meeting-16.5.2018]]
* [[Meeting 23.5.2018|_Meeting-23.5.2018]]
* [[Meeting 30.5.2018|_Meeting-30.5.2018]]

## Sources
### Lightweight crypto
* [Lightweight Cryptography](https://www.cryptolux.org/index.php/Lightweight_Cryptography) (wiki-like source)
* [State of the Art in Lightweight Symmetric Cryptography](https://eprint.iacr.org/2017/511.pdf)
### Algorithms
* RC5: [The RC5 Encryption Algorithm](http://people.csail.mit.edu/rivest/Rivest-rc5rev.pdf)
### Reversible languages
* Janus:
  * [A reversible programming language and its invertible self-interpreter](https://dl.acm.org/citation.cfm?doid=1244381.1244404)
  * [Clean Translation of an Imperative Reversible Programming Language](https://link.springer.com/chapter/10.1007/978-3-642-19861-8_9)
* RFun:
  * [Towards a Reversible Functional Language](https://link.springer.com/chapter/10.1007/978-3-642-29517-1_2)
  * [Interpretation and programming of the reversible functional language RFUN](https://dl.acm.org/citation.cfm?id=2897345&dl=ACM&coll=DL&CFID=1023439525&CFTOKEN=89380681)
  * [presentation on reversibility and RFun](http://www.diku.dk/~robin/papers/nwpt2015_slides.pdf)
* Theseus:
  * [Theseus: A high-level language for reversible computing](https://www.cs.indiana.edu/~sabry/papers/theseus.pdf)
### Other
* [Reversible Computation and Reversible Programming Languages](https://www-sciencedirect-com.ep.fjernadgang.kb.dk/science/article/pii/S1571066110000204?_rdoc=1&_fmt=high&_origin=gateway&_docanchor=&md5=b8429449ccfc9c30159a5f9aeaa92ffb)
* [Towards Reversible Computation in Erlang](https://arxiv.org/pdf/1608.05521.pdf)
* [Functional Programming and Security](https://arxiv.org/pdf/1201.5728.pdf)
* [Minimizing garbage size by generating reversible simulations](http://ieeexplore.ieee.org.ep.fjernadgang.kb.dk/document/6424599/)
* [Fundamentals of reversible flowchart languages](https://www-sciencedirect-com.ep.fjernadgang.kb.dk/science/article/pii/S030439751500691X?_rdoc=1&_fmt=high&_origin=gateway&_docanchor=&md5=b8429449ccfc9c30159a5f9aeaa92ffb&ccp=y)
* [Programming Techniques for Reversible Comparison Sorts](https://link.springer.com/chapter/10.1007/978-3-319-26529-2_22)
* [Snow3G in Haskell](https://blog.srinivasan.biz/software/lte-crypto-safe-stateful-computations-purely-functional-language-haskell)
* [Public-key cryptography in functional programming context](https://arxiv.org/pdf/1003.1387.pdf)
* [Retrofitting Linear Types](https://www.microsoft.com/en-us/research/wp-content/uploads/2017/03/haskell-linear-submitted.pdf)
* [Reversible Computing: Fundamentals, Quantum Computing, and Applications](http://onlinelibrary.wiley.com.ep.fjernadgang.kb.dk/book/10.1002/9783527633999)
* Reversible Computing: International workshops
* [Reversible random number generator](https://arxiv.org/pdf/1305.1805v2.pdf)
* [Randomness Requirements for Security](https://tools.ietf.org/html/rfc4086#section-6.1.3)
* [CFP for Reversible Computation Conference](http://www.reversible-computation.org/2018/images/rc2018_cfp.pdf)
* [PhD dissertation, Design of Reversible Computing Systems](http://www.diku.dk/forskning/phd-studiet/phd/PhDThesis_VladlenaGorbunova_2010_part1.pdf/Dissertation_public.pdf/) (note the perfect link.)

***
### Other
[[meeting template|_Meeting-template]]