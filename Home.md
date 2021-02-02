Welcome to the MIRT wiki. _This site is under construction, so not all elements are fully functional yet_.

These pages describe how to specify control files in a browsable fashion. However, the descriptions here can also be found in the [program manual](https://github.com/EducationalTestingService/MIRT/blob/master/Documents/irtprogram.pdf). The referenced examples can be found [here](https://github.com/EducationalTestingService/MIRT/tree/master/Examples). The most basic example input file is [listening.txt](https://github.com/EducationalTestingService/MIRT/blob/master/Examples/listening.txt).

There are 17 input groups that are necessary to run the program and 34 additional input groups that are optional. Each input group deals with different aspects of the program such as reading the data from a file, specifying the MIRT model, setting parameters of the estimation algorithm, and requesting additional output. The following input group names are used. They are arranged in the order they appear in the control file. The input group names in italics are optional.
* [runtitle](https://github.com/EducationalTestingService/MIRT/wiki/runtitle)
* [numberunits](https://github.com/EducationalTestingService/MIRT/wiki/numberunits)
* [files](https://github.com/EducationalTestingService/MIRT/wiki/files)
* [units](https://github.com/EducationalTestingService/MIRT/wiki/units)
* [dataspec](https://github.com/EducationalTestingService/MIRT/wiki/dataspec)
* _numberrecodes_
* _recodetable_
* _numberdistrecodes_
* _recodedisttable_
* [paramspec](https://github.com/EducationalTestingService/MIRT/wiki/paramspec)
* [dimension](https://github.com/EducationalTestingService/MIRT/wiki/dimension)
* _linearspec_
* [quadsize](https://github.com/EducationalTestingService/MIRT/wiki/quadsize)
* _nquadperdim_
* _griddata_
* _quaddim_
* _quadrature_
* [allfactorspecs](https://github.com/EducationalTestingService/MIRT/wiki/allfactorspecs)
* _factorspecs_
* [allskillspecs](https://github.com/EducationalTestingService/MIRT/wiki/allskillspecs)
* _skillspecs_
* [allitemspecs](https://github.com/EducationalTestingService/MIRT/wiki/allitemspecs)
* _itemspecs_
* _catspecs_
* _intspecs_
* _slopespecs_
* [predictorname](https://github.com/EducationalTestingService/MIRT/wiki/predictorname)
* [designparameters](https://github.com/EducationalTestingService/MIRT/wiki/designparameters)
* _designspecs_
* _constraints_
* [readgamma](https://github.com/EducationalTestingService/MIRT/wiki/readgamma)
* [inputinformation](https://github.com/EducationalTestingService/MIRT/wiki/inputinformation)
* [printprogress](https://github.com/EducationalTestingService/MIRT/wiki/printprogress)
* [output](https://github.com/EducationalTestingService/MIRT/wiki/output)
* _meanprintspecs_
* _predictors_
* _eapoutput_
* _transformation_
* _transcomp_
* _polynomial_
* _weightedsum_
* _weightedsumdist_
* _irfspecs_
* _irfpoints_
* _numberweights_
* _readweight_
* _scalecounts_
* _scales_
* _numberweightsdist_
* _readweightdist_
* _itemscores_

