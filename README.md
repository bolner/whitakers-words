# My customizations

This fork can be used more efficiently by AI agents.
The groups of meaning are now separated by newlines in the console output.

```
$ ./words amator
am.ator              V      1 1 FUT  PASSIVE IMP 2 S    
am.ator              V      1 1 FUT  PASSIVE IMP 3 S    
amo, amare, amavi, amatus  V (1st)   [XXXAO]  
love, like; fall in love with; be fond of; have a tendency to;

amator               N      3 1 NOM S M                 
amator               N      3 1 VOC S M                 
amator, amatoris  N (3rd) M   [XXXBO]  
lover; friend, devotee; enthusiastic admirer/pursuer; one fond of women;
amateur, dilettante;
```

The test expectations (`test/05_multusque/expected.txt`,
`test/10_aeneid/expected.txt`, `test/30_qualdupes/expected.txt`) were
regenerated to match the new formatting; all tests in `test/run-tests.sh`
pass.

## Configuration changes (developer parameter defaults)

In `src/support_utils/support_utils-developer_parameters.adb` the
compiled-in defaults were changed to show more complete output:

| Parameter               | Before | After | Effect                                             |
|-------------------------|--------|-------|----------------------------------------------------|
| `Omit_Archaic`          | True   | False | Archaic word entries are no longer filtered out    |
| `Omit_Uncommon`         | True   | False | Uncommon word entries are no longer filtered out   |
| `Pause_In_Screen_Output`| True   | False | No paging pauses during screen output              |
| `Minimize_Output`       | True   | False | Full output instead of minimized output            |

Note: `test/run-tests.sh` uses the `WORD.MDV` configuration file
(copied from `test/WORD.MDV_template`); the defaults above apply when no
config file is present.

---

# Original documentation

[Project Website](http://mk270.github.io/whitakers-words/)

WORDS
=====

This is a cleaned-up version of the port of William Whitaker's WORDS
programme, a Latin-English dictionary with inflectional morphology
support; the original author passed away in 2010, so any and all help
maintaining the software as development and execution environments evolve
would be greatly appreciated.

Effectively, this is an exercise in digital preservation.

Contributing
============

Help is needed maintaining the code for future users; in particular, it
does not currently support vowel length, so it may be necessary to gather
a group of Latin experts to adjust its lexicon of several thousand words.

If you contribute, please be sure to indicate your assent to redistributing
your contributions under the same terms as the existing software; this
will minimise copyright hassles in the future.

Usage
=====

    $ make
    $ bin/words

Documentation
=============

See the HOWTO.txt file included, 
and documentation on the [Project Website](http://mk270.github.io/whitakers-words/operational.html)


Build-time Dependencies
=======================

* GPRBuild
* gnat

On a Debian-like system, you can install these roughly as follows:

    $ sudo apt-get install gprbuild gnat

GNAT versions before 4.9 are believed to link against a buggy runtime on
64-bit platforms, so should be avoided.

Licensing
=========

WORDS, a Latin dictionary, by Colonel William Whitaker (USAF, Retired)

Copyright William A. Whitaker (1936-2010)

This is a free program, which means it is proper to copy it and pass
it on to your friends. Consider it a developmental item for which
there is no charge. However, just for form, it is Copyrighted
(c). Permission is hereby freely given for any and all use of program
and data. You can sell it as your own, but at least tell me.

This version is distributed without obligation, but the developer
would appreciate comments and suggestions.

All parts of the WORDS system, source code and data files, are made freely
available to anyone who wishes to use them, for whatever purpose.
