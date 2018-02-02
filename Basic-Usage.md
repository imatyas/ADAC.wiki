
## Basic Usage
The get started with ADAC is to run it via the prepared script `adac.py` in `ADAC/abc`. The basic usage expects command line arguments specifying the error evaluation procedure, the error metric, the maximal allowed approximation error, the time limit, and the golden model. The control script converts the input circuits into required representations, generates auxiliary circuits and outputs a special configuration file that contains various parameters controlling the CGP evolution loop. Eventually the ADAC module within ABC is started and tries to find the best approximate solution in the given time limit. The final solutions and a log file containing statistics describing the evolutionary process are written into the `log` directory.

**Command Line Arguments**
* `-g=<the golden model file>` a path to the file containing the golden solution, .v or .chr.
* `-p=<the error evaluation procedure>` the procedure used to evaluate the error of candidate solutions, {SAT, BDD, SIM, RAND_SIM, EVAL SAT, EVAL SIM }.
* `-e=<max error>` a floating point number, max. percentage of error allowed in the approximate solution.
* `-m=<error metric>` an abbreviation of theerror metric used – WCE, MAE, HD, ER.
* `-t=<time>` an integer number, the maximum run time of the design process in seconds.
* `[-l=<library file>]`: a path to the file containing the gate sizes, the so-called the technology library.
* `[-s=<seed file>]`: a path to the file containing the solution that seeds the first generation of CGP.
* `[-v=<vectors percentage>]`: a floating point number that can be used to specify the required coverage of input vectors in % in case of the random simulation.
