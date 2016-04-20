Documentation for the scripts to compute yields, fit shapes, and all inputs for combination, under test/CombInputs.

### Signal and irreducible background yields

This relies on the prepareYields.C macro, located in test/CombInputs.

Edit the main function at the bottom of the code, to specify the input trees, the luminosity and the m4l window.
Then run it with

    root -l -q -b prepareYields.C++

This creates:
* a ROOT file storing the expected yields for all possible samples, final states and categories, 
* another ROOT file containing parameterization of signal yields as a function of mH, 
* the fragments (YAML files) that will then be fed to the datacard builder (for now they are put in the YieldFiles/ directory).

As the first step is time-consuming, you can skip it the second time you run the macro, doing:

    root -l -q -b prepareYields.C++(0)

### Signal shapes

See https://github.com/CJLST/ZZAnalysis/wiki/FitSignalShapesReadMe