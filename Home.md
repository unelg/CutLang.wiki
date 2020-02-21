# Welcome to the CutLang wiki!

CutLang is an analysis description language (ADL) and runtime interpreter for high energy collider physics data analyses. The analysis description language aims to express all elements of a data analysis in an easy and unambiguous way. The runtime interpreter reads and interprets the analysis operations directly and runs the analysis on event data.

CutLang aims to serve as a regular tool for the high energy community in general: from experimental analysts and phenomenologists to educators in areas from analysis design to preservation.

## ADL file
CutLang ADL is a declarative domain-specific language customized to express physics analysis-specific concepts. The current CutLang ADL is based on the Les Houches Analysis Description Accord proposal (sections 15 and 16).
The ADL in particular focuses on event processing operations. Its core includes:
* simple and composite object definitions (jets, muons, Ws, RPV stops, …)
* object and event variable definitions (isolation variables, transverse mass, aplanarity, angular variables, BDTs, ...)
* event selection definitions (signal, control, validation, ... regions)
* standard histogtaming operations, in order to direct its runtime interpreter.

Further operations with selected events (background estimation methods, scale factor derivations, etc.) can vary greatly, and thus may not easily be considered within the ADL scope.

The ADL consists of:
* a plain text file describing the analysis using a HEP specific language with syntax rules that include standard mathematical and logical operations and 4-vector algebra.
* a library of self-contained functions encapsulating variables that are nontrivial to express with the ADL syntax

Current ADL syntax is capable of describing the majority of generic event processing operations, however work is in progress to further improve and generalize the scope.


## CutLang Tutorial
-- to be written--

## Example analyses

## Reference paper
If you use CutLang in your work, you can cite it using:
 title={CutLang: A Particle Physics Analysis Description Language and Runtime Interpreter},
   volume={233},
   ISSN={0010-4655},
   url={http://dx.doi.org/10.1016/j.cpc.2018.06.023},
   DOI={10.1016/j.cpc.2018.06.023},
   journal={Computer Physics Communications},
   publisher={Elsevier BV},
   author={Ünel, Gökhan and Sekmen, Sezen},
   year={2018},
   month={Dec},
   pages={215–236}