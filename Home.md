## Welcome to the PyHEADTAIL wiki

PyHEADTAIL is 
* a python library to numerically simulate particle beam dynamics;
* based on macro-particles to model collective effects of charged beam plasmas;
* developed and maintained at CERN and GSI.

Find a [quick start tutorial](https://github.com/PyCOMPLETE/PyHEADTAIL-playground/blob/master/Tutorial.ipynb) in our [playground repository](https://github.com/PyCOMPLETE/PyHEADTAIL-playground/) of script snippets and PyHEADTAIL module explanations. There is also an [impedance-driven head-tail instability example for the LHC](https://github.com/PyCOMPLETE/PyHEADTAIL-playground/tree/master/full_simulations/LHC_instability) as a fully working simulation case. In addition, a notebook explaining <br>how to [exploit the GPU for simulations](https://github.com/PyCOMPLETE/PyHEADTAIL-playground/blob/master/howto_notebooks/PyHEADTAIL_on_GPU_Tutorial.ipynb) can also be found there.

The code structure is documented by [sphinx pages](https://pycomplete.github.io/PyHEADTAIL/index.html).

## Contents

This wiki contains

 * An explanation of how to [set up PyHEADTAIL](Installation-Notes);
 * An explanation of how to [contribute to development](Our-Development-Workflow) (and how the workflow is devised);
 * Some [resources](Resources) describing the PyHEADTAIL library and its use cases.


## What is PyHEADTAIL used for?

PyHEADTAIL is used at CERN and other labs to study a wide range of collective effects in synchrotrons.

In particular, it is used to study impedance effects such as coherent tune shifts, the development of coherent modes and instabilities and TMCI thresholds. It can employ both low beta wakes as well as ultra-relativistic wake fields.

In combination with PyECLOUD it is used to explore electron cloud instabilities in a vast variety of configurations, i.e. investigating the impact of electron clouds within different chamber geometries and in different magnetic field environments.

The impact of sophisticated transverse feedback systems including bandwidth limitation and the underlying digital signal processing chain can be included and studied in conjunction with the aforementioned collective effects.

Novel instability mitigation techniques such as wideband feedback systems or longitudinal-to-transverse Landau damping are also being assessed with PyHEADTAIL.

Further studies make used of the feature rich space charge module to explore the impact of space charge or the strong support for flexible longitudinal tracking to investigate the impact of multi-harmonic RF systems on the coherent beam stability.

The [collective effects course](http://kli.web.cern.ch/kli/) at the [US Particle Accelerator School 2015](http://uspas.fnal.gov/programs/2015/ODU/courses/collective-effects.shtml) has been taught using PyHEADTAIL. The [exercises](http://kli.web.cern.ch/kli/) contain jupyter notebooks with instructive examples of how to use PyHEADTAIL<sup>†</sup>.

***

<sup>†<sub>NB: the exercises work with PyHEADTAIL v1.2.0 (the current version in March 2015). In the meantime, a few structural improvements in the library broke backwards compatibility and the notebooks would need some polishing to run with current versions -- this is left as an exercise to the interested reader ;-)</sub></sup>