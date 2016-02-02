
TO REPRODUCE THE SIMULTANOEUS MASS FITS IN DIFFERENT SAMPLES/CATEGORIES

A.The command line Signal Resonace Shape with no bkg(tail part)

        1.  root -l
        2.  .x lib.C
        3.  .L fitSignalShapeSimul.C++
        4.  all(0,0,0,1)
The order of the Arguments of all(Categorization Type ,channels,Category, Sample)
        Categorization Type = (0=Moriond, 1=RunII)
        channels(0=4mu,1=4e,2=2e2mu)
        Category(0=Untagged, 1=VBF-like) ->for Moriond
        Category(0=Untagged,1=1-jet tagged,2=VBF tagged, 3=VH-leptonic tagged, 4=VH-hadronic tagged
                 5=ttH tagged) -> for RunII
        Sample(1=ggH , 2=VBFH125 , 3= ZH, 4=WH, 5=ttH125 )

B.The command line for  fitSignalContinumShapeSimul.C Shape with Chebyshev Poly(tail part)

        1.  root -l
        2.  .x lib.C
        3.  .L fitSignalShape.C++
        4.  all(0,0,0,3)
         
         Sample(3= ZH, 4=WH, 5=ttH125 )

Note: You have to run fitSignalShapeSimul.C before fitSignalContinuumShapeSimul.C for the resonance parameters.
~                                                                