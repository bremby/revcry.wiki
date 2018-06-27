Introduction
============

Overview of the context, current problems and difficulties, discussion
of current solutions, our solution and its short evaluation.

Analysis
========

In this chapter we look at lightweightedness in cryptography, consider
fundamental properties of reversibility, analyze properties of our
solution and define terminology.

Symmetric / asymmetric cryptography
-----------------------------------
* define both in terms of functions with some input and output
* bijectivity
* security concerns with regards to implementation (side channels)

Reversibility and its implications
----------------------------------
* definition, Landauer's limit
* equality to irreversible programs
* asymmetric crypto is not broken when implemented reversibly
* injectivity / data transformation perspective
* first and second Bennett's tricks (related to equality)
* Janus, RFun, others

Design
======

This chapter defines the inputs and outputs for crypto algorithms,
expected behaviour and goals and finally methods of evaluating those
properties.

* avoiding state information leakage using reversibility
* select some symmetric crypto functions for Janus and shortly describe them
* define I/O, including possible side effects (side channels)
* methods: manual vs. automatic
  * manual: execution observation, assembly analysis, testing
  * automatic: language support (F*, Vale), compiler support (zerostack), memory taint tracking (taintgrind/secretgrind)


Implementation
==============

Here we show our implementations, show their correctness and discuss
them.

* present algorithms in Janus
* argue about the lack of state information leakage
* discuss experience in implementing them
  * Bennett's tricks, following their pseudocode or C code, replacing irreversible code with reversible code

Evaluation
==========

-- I'm not sure what to do here yet.

design
------

implementations
---------------

experiments/testing
-------------------

1) translate Janus to C++
2) compile that to assembly, run under debugger and show there's memory left
3) use zerostack, do the same and show memory zeroed out
4) define the key and plaintext as sensitive for secretgrind and run it on both programs in steps 2 and 3
	- use SG_MAKE_MEM_TAINTED(address, length) in the code

Reflections
===========

Evaluation of our solution in a broader context, usability in practice
and viability of real-world implementation

Related Work
============

obvious

Conclusion
==========

Discussion of results.