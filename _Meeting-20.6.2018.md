## Agenda
### Progress
* finished TEA, RC5 and Speck, working with current version of Jana
  * almost translatable; keywords `print`, `printf` and `show` do not respect types when translated and `size` is not supported at all and may be complicated
* compiled translated TEA code using g++ and clang natively and then using modified clang with zerostack plugin
  * works as expected, zerostack correctly adds cleanup instructions
### Questions
* no questions.