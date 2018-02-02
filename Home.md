Welcome to A DUCK wiki!

## Overview
ADAC is a framework for automated design of approximate circuits. The framework implements a design loop including:
1) a generator of candidate solutions employing genetic search algorithms, 
2) an evaluator estimating non-functional
parameters of a candidate solution, 
3) a verifier evaluating the candidate error checking. 

The framework offers a unique integration of formal reasoning and evolutionary circuit optimisation. To be easily accessible, ADAC is implemented as a new module for the ABC tool, a state-of-the-art system for circuit synthesis and verification.


## Installation
The source codes of ADAC are available on demand. To get started, download the [ABC synthesis and verification tool](https://people.eecs.berkeley.edu/~alanmi/abc/abc.htm). You need to modify the following source files 

* in `abc/Makefile` add the path to the the ADAC source codes to the MODULES variable, e.g.
    * `../src/` 
    * `../src/newbdd`)
* in `abc/src/base/main/mainInit.c`
    * add the declarations of initialization functions of the ADAC module to the list of declarations:
         * `extern void MiterN_Init( Abc_Frame_t * pAbc );`
         * `extern void CGP_Init( Abc_Frame_t * pAbc );`
    * add the invocation of the methods to `Abc_FrameInit`:
         * `MiterN_Init( pAbc );`
         * `CGP_Init( pAbc );`

Moreover, you need to install the following libraries and tools (if not already installed):
* the readline library development package
    * `sudo apt-get install libreadline6-dev`
* YOSYS synthesis tool
    * `sudo apt-get install yosys`
* the BuDDy BDD library
    * go to `ADAC/src/bdd/buddy-2.4/` and run:
    * `./configure`
    * `make`
    * `make install`



