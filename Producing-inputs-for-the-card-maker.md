Documentation for the scripts to compute yields, fit shapes, and all inputs for combination, under test/CombInputs.

### Signal and irreducible background yields

This relies on the prepareYields.C macro, located in test/CombInputs.

Edit the main function at the bottom of the code, to specify the input trees, the luminosity and the m4l window.
Then run it with

    root -l -q -b prepareYields.C++

This creates:
* a ROOT file storing the expected yields for all possible samples, final states and categories, 
* another ROOT file containing parameterization of signal yields as a function of mH, 
* the important part: the fragments (YAML files) that will then be fed to the datacard builder (for now they are put in the YieldFiles/ directory).

Producing the first file is time-consuming, but once it is done, this step can be skipped by adding option (0):

    root -l -q -b prepareYields.C++(0)

### Signal shapes

TO REPRODUCE THE SIMULTANEOUS MASS FITS IN DIFFERENT SAMPLES/CATEGORIES

A.The command line Signal Resonance Shape with no bkg (tail part)

        1.  root -l
        2.  .x lib.C
        3.  .L fitSignalShapeSimul.C++
        4.  all(0,0,0,1)
The order of the Arguments of all(Categorization Type ,channels,Category, Sample)
        Analysis Type = (0=Moriond2k16, 1=ICHEP2k16, 2=Moriond2k17)
        channels(0=4mu,1=4e,2=2e2mu)
        Category(0=Untagged, 1=VBF-like) ->for Moriond2k16
        Category(0=Untagged,1=VBF 1-jet tagged,2=VBF 2-jet tagged, 3=VH-leptonic tagged, 4=VH-hadronic tagged
                 5=ttH tagged) -> ICHEP2k16
        Category(0=Untagged,1=VBF 1-jet tagged,2=VBF 2-jet tagged, 3=VH-leptonic tagged, 4=VH-hadronic tagged
                 5=ttH tagged, 6= VHMET tagged) -> Moriond2k17
        Sample(1=ggH , 2=VBFH125 , 3= ZH, 4=WH, 5=ttH)

B.The command line for  fitSignalContinumShapeSimul.C Shape with Chebyshev Poly (tail part)

        1.  root -l
        2.  .x lib.C
        3.  .L fitSignalShape.C++
        4.  all(0,0,0,3)
         
         Sample(3= ZH, 4=WH, 5=ttH125 )

Note: You have to run fitSignalShapeSimul.C before fitSignalContinuumShapeSimul.C for the resonance parameters.
~                                                                