Welcome to A DUCK wiki!

## Overview
ADAC is a framework for automated design of approximate circuits that provides two main functionalities:
* automated design of approximate circuits based on Cartesian Genetic Programming and SAT/BDD/simulation-based error evaluation,
* computing the error distance between two given circuits (SAT/simulation-based).

The framework implements a design loop including:
1) a generator of candidate solutions employing genetic search algorithms, 
2) an evaluator estimating non-functional
parameters of a candidate solution, 
3) a verifier evaluating the candidate error checking. 

The framework offers a unique integration of formal reasoning and evolutionary circuit optimisation. To be easily accessible, ADAC is implemented as a new module for the ABC tool, a state-of-the-art system for circuit synthesis and verification.

**A precompiled binary of ADAC can be provided on demand.**


## See Also
* [Installation](https://github.com/imatyas/ADAC/wiki/Installation)
* [Basic Usage](https://github.com/imatyas/ADAC/wiki/Basic-Usage)
* [Advanced Usage](https://github.com/imatyas/ADAC/wiki/Advanced-Usage)
* [Example Results](https://github.com/imatyas/ADAC/wiki/Example-Results)

 
 
 
 
 
 
     
  

## Current ADAC Schematic
![ADAC schematic](https://github.com/imatyas/ADAC/blob/master/img/duckling.jpg)

## Future work will include
![ADAC full version](https://github.com/imatyas/ADAC/blob/master/img/adac-full.jpg)