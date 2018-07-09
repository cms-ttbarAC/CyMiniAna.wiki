The Event class (
[source](https://github.com/cms-ttbarAC/CyMiniAna/blob/master/src/Event.cxx) and 
[header](https://github.com/cms-ttbarAC/CyMiniAna/blob/master/interface/Event.h)
) 
is responsible for storing all of the information in the Root file (in a simple format!) & interfacing with other classes responsible for building different attributes of the event (kinematic reconstruction, neutrino reconstruction, machine learning, etc.).

## Setup

The Event class is [initialized](https://github.com/cms-ttbarAC/CyMiniAna/blob/master/bin/run.cxx#L222) 
for each unique TTree that will be processed.
Information from the Root files is loaded by the Event class, when it is initialized, using the 
[TTreeReader](https://root.cern.ch/doc/v608/classTTreeReader.html) method. 
This requires the user 
[hard-code](https://github.com/cms-ttbarAC/CyMiniAna/blob/master/src/Event.cxx#L51-L219) 
the branches that will be accessed (assigning them to member variables, ensuring the data types are correct, etc.).
In the constructor, external tools are also 
[initialized](https://github.com/cms-ttbarAC/CyMiniAna/blob/master/src/Event.cxx#L222-L233).

## Accessing Information

For each entry in the ROOT file, the Event class is [updated](https://github.com/cms-ttbarAC/CyMiniAna/blob/master/bin/run.cxx#L242) and the information is 
[organized](https://github.com/cms-ttbarAC/CyMiniAna/blob/master/src/Event.cxx#L306-L374) 
into different [structs](https://github.com/cms-ttbarAC/CyMiniAna/blob/master/interface/physicsObjects.h).  
Structs are used rather than explicit classes for physics objects because they are easy to modify and extend. 

Physics objects and tools that you want to use are declared in the configuration.
```
useJets true
useLeptons true
useLargeRJets false
useTruth true
useNeutrinos true
neutrinoReco true
useWprime true
wprimeReco true
useDNN false
DNNinference true
DNNtraining false
dnnFile config/viper/model.json
dnnKey dnn
jet_btag_wkpt M
```
For special information that you want to access from the ROOT file, the configuration arguments should be structured like `useXYZ`.  For tools that you want to use, they should also include their own configuration argument so that the Event class knows whether or not they need to be executed.  

As an example, consider the ttbar reconstruction. 
In the configuration file, one argument is dedicated to ttbar reconstruction: 
`kinematicReco `. 
The `kinematicReco` option tells the Event whether or not we want to [load information](https://github.com/cms-ttbarAC/CyMiniAna/blob/master/src/Event.cxx#L36) about the ttbar. 
If `true`, the ttbar reconstruction function is 
[called](https://github.com/cms-ttbarAC/CyMiniAna/blob/master/src/Event.cxx#L361-L364).  
In this function, the option `wprimeReco` is used to determine whether or not the 
[ttbar reconstruction tool](https://github.com/cms-ttbarAC/CyMiniAna/blob/master/src/Event.cxx#L233) 
should be [executed](https://github.com/cms-ttbarAC/CyMiniAna/blob/master/src/Event.cxx#L823).  
However, if the configuration were to read 
```
kinematicReco false
```
The ttbar information would be accessed from the ROOT file, not the tool, and used in the analysis.

## Creating Information

If you need to access different branches in the ROOT file, you will need to modify the header (to add the member variable you want to store the ROOT information) and the constructor in the source file (to access the information from the ROOT file).
Once you have done this, you can then use your new variable in the Event class as you wish (e.g., add a new Jet attribute or new trigger).

If you have a new class that will be responsible for using information from the Event to create something new or perform a specific task, you can create the tool in the Event constructor, and then use it where necessary.


# Questions or Comments
Contact the author.
