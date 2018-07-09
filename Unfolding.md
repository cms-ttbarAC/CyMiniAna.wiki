The measurement will be obtained by unfolding to parton- & particle-level.  
For examples, please consult the FNAL LPC Hands-on Advanced Tutorial Session for Unfolding: [unfolding-hats](https://github.com/FNALLPC/unfolding-hats).

# Fully Bayesian Unfolding

References: [pheno](https://arxiv.org/abs/1201.4612), 
[thesis (F. Rubbo)](https://cds.cern.ch/record/1970475?ln=en)

## Method

_Description of FBU_

## Software

TODO: Develop an interface between CyMiniAna and PyFBU via uproot.  
Use uproot to extract information from flat ntuples and prepare it for PyFBU.

- [PyFBU](https://github.com/gerbaudo/fbu)
- [uproot](https://github.com/scikit-hep/uproot)

_Instructions for unfolding in the analysis_

# TUnfold

TUnfold is the recommended method for unfolding by CMS statistics committee.  
An unfolded result will be acquired using the TUnfold method to cross-check the FBU result.