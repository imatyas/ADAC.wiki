Welcome to A DUCK wiki!

## Overview
ADAC is a framework for automated design of approximate circuits and provides two main functionalities:
* automated design of approximate circuits based on Cartesian Genetic Programming and SAT/BDD/simulation-based error evaluation,
* computing the error distance between two given circuits (SAT/simulation-based).

The framework implements a design loop including:
1) a generator of candidate solutions employing genetic search algorithms, 
2) an evaluator estimating non-functional
parameters of a candidate solution, 
3) a verifier evaluating the candidate error checking. 

The framework offers a unique integration of formal reasoning and evolutionary circuit optimisation. To be easily accessible, ADAC is implemented as a new module for the ABC tool, a state-of-the-art system for circuit synthesis and verification.

**The source codes of ADAC are available on demand.**


## See Also
*[Installation]()
*[Basic Usage]()
*[Advanced Usage]()
*[Example Results]()


