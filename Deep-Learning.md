# Getting started

Generate flat ntuples from C++ framework that can be passed 
into the python framework using [uproot](https://github.com/scikit-hep/uproot).

## Training Procedure

The author uses a non-CMSSW environment to perform the training using
Keras + Tensorflow / PyTorch.  
As such, the following guidelines reflect the author's setup.  
Ideally, this setup can be easily extended for any user's purpose.

### C++:
- `bin/runML`
- `src/flatTree4ML`
- `src/histogrammer4ML`

Use the same tools as those described in the Event Loop (`Event`, `eventSelection`)
to generate inputs for training.  
This should simplify the overall workflow and enable 
users to exploit C++ speed and batch systems.

### Python:

Flat ntuples can be used as inputs for the training.  
The uproot package can load information from the ROOT file
into a Pandas dataframe that is then easily used in the framework.

- `python/deepLearning.py`
- `python/deepLearningPlotter.py`

## Inference

LWTNN: Deep learning in C++ (use models generated from python tools in C++)
- `deepLearning.cxx`