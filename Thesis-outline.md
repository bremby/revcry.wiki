## Introduction

## Weaknesses in cryptographic algorithms

In this chapter we discuss how are cryptographic algorithms attacked 
and what we currently do about it.

### Information leakage

### Minimizing information leakage

## Reversibility

Reversible computing is not a new concept, but it is still uncommon and 
unexplored. Let us look at what it means and what it applies to.

### History
- history,
- proof of expressive power,
- proof of thermal dissipation by information erasure

### Applications 
- fitting section name?
- McCarthy, Bennett

## Cryptography in a reversible setting

The combination of cryptography and reversibility has some nice 
implications. These are the topic of this chapter.

### Duality of encryption/decryption

### Lack of state information leakage

## Janus

Janus is the most useful reversible language yet. In this chapter we 
look at how it works and give examples, including some cryptographic 
algorithms.

### Syntax and rules
- is this section worth it?

### Why is it reversible?
- because operators +=, -= and ^= are reversible and because of the rule that 
the variable on the left side cannot be on the right side

## Other reversible languages

Janus is not the only reversible language. What are the others and how 
do they compare?

### Why is rFun reversible?
- can't remember, but future-me will figure it out again

## Programming in a reversible language

A chapter with practical tips on programming reversibly.

## Improvements to reversible languages

Reversible languages still lack many features in comparison with 
contemporary irreversible languages. This chapter should suggest some 
language improvements, that should be fairly easy to implement, yet 
can make practical programming somewhat easier.

## Conclusion

Discussion of results.

***

### Old notes/outline

- intro to / motivation for lightweight crypto
- weaknesses, def. of information leakage
  - theoretical
  - practical (implementation-specific), digital only
    - state leakage + examples
    - cache-based leakage + examples(?) (see https://project-everest.github.io/assets/vale2017.pdf for explanation)
    - timing-based leakage - dependent on Jana / Janus interpreter and lower levels
- couple algorithms in Janus
  - is Jana safe?
- some algorithms in RFun, reversible subset of Haskell, and/or linear Haskell (?)
- discussing the programming itself, tricks, methodologies
  - do the tricks have any effects on cryptography?
  - reversibility prevents state leakage
- reversible language design discussion