# HepPlotter

To produce basic histograms, efficiency curves, or data/mc plots, the `python/hepPlotter/` directory
of CyMiniAna offers a simple interface to translate data (ROOT histograms/efficiencies or python lists/arrays) into plots.  
In the `examples/hepPlotter` directory, there are multiple scripts at the user's disposal 
for making these plots.  
*Python is preferred over using ROOT to make plots because 
of matplotlib's improved aesthetics, flexibility, and user-friendliness*.

## Generating figures

To run the `hepPlotter` code in `python/hepPlotter/` (substitute `runHistogram.py` for your own script):

`$ python examples/hepPlotter/runHistogram.py --files examples/share/listOfFiles.txt --hists examples/share/listOfHists.txt -o ./`

### Simple Histograms/Efficiencies

The `hepPlotter` class makes simple 1D and 2D plots with CMS formatting.  
The class `python/hepPlotter/hepPlotterLabels.py` contains classes for easily
formatting labels and colors for different plots.

Examples for how to make histograms or efficiency curves are shown in 
`runHistogram.py` and `runEfficiency.py`.  
These two scripts differ in the way
the information is presented: 
- for efficiencies, the underlying distribution 
can also be drawn (e.g., jet pT spectrum to accompany jet trigger efficiency).
- for histograms, only the distributions are drawn

Internally to `hepPlotter`, TEfficiencies and TH*Ds are treated differently
only to access the data.  
For further details, please see the functions 
`hist2list()`, `hist2list2D()`, `TEfficiency2list()`, and `TEfficiency2list2D()` in `python/hepPlotter/hepPlotterTools.py`.

A typical setup to make a histogram plot requires the following steps:

```python
# Declare the plot (type = "histogram" or "efficiency"; nDimensions = 1 or 2)
hist = HepPlotter(type,nDimensions)

# Modify some plot attributes (change default settings, see '__init__()' in hepPlotter class)
hist.XYZ = some_value

# Initialize -- setup different aspects of the plot
hist.initialize()

# Add data to the plot (this can be inside a for-loop if you want to add many histograms to same plot)
hist.Add(*args,**kwargs) # Can add TH1s, TH2s, TEfficiencies (1D or 2D), python lists/arrays (not recommended)

# Make the plot
hist.execute()

# Save the figure
hist.savefig()
```

## Data/MC

To specifically make plots comparing data and prediction, use 
`python/hepPlotter/hepPlotterDataMC.py`, which inherits from 
`hepPlotter` and declares many options to specifically draw data/mc plots.  
The example script for setting making data/mc plots is `examples/hepPlotter/runDataMC.py`.
The two frames (normal distributions of data+prediction and the sub-frame that shows the ratio) are
drawn in the same plot.  
Many colors and labels for the different processes and variables are
defined in `python/hepPlotter/hepPlotterLabels.py` so that there is
a central location that defines this information for all plots.  
Please change labels or colors and submit pull requests to update the information.

*NOTE: HepPlotter can use numpy arrays (or python lists) or ROOT histograms. 
Histograms are __preferred__ because you can make them more quickly with CyMiniAna than 
looping over events with python & histogramming with numpy/matplotlib.*