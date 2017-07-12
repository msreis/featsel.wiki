In order to run featsel, there are mandatory and recommended software requirements. These latter ones are not required to run the framework, but they allow the user to make use of extra features.

***

## Mandatory dependencies

- a terminal environment (XTerm, MS-DOS prompt, etc.);

- the [GNU make](https://www.gnu.org/software/make/) program or equivalent;

- a C++ compiler ([GNU g++](https://gcc.gnu.org/) or equivalent), with the standard libraries.

***

## Recommended dependencies

- [GNU Bison](https://www.gnu.org/software/bison/) 2.4.1 or higher, required to update the XML parser.

- [Flex](https://github.com/westes/flex) 2.5 or higher, also required to update the XML parser.

- [Perl](https://www.perl.org/) 5 interpreter version 17 or higher, which is required to: 
  - recompile 'featsel.cpp' and 'featselTest.cpp' files;
  - add and remove algorithms and cost functions;
   - run the benchmarking program.

- [Gnuplot](http://www.gnuplot.info/) to generate performance graphs using the benchmarking program.

- [GNU groff](https://www.gnu.org/software/groff/) to update a help man page.

- [Weka workbench](http://www.cs.waikato.ac.nz/ml/weka/) version 3.6.1 or higher (to run the [[performance test|Running-tests#performance-tests]]).

***
[[Back to home|Home]]
