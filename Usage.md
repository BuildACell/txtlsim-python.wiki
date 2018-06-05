

Usage: 

There are two main examples which demonstrate the usage -

Modeling and simulation of different biomolecular subsystems interacting and existing together inside a cell. 
Creating SBML models using simple commands rather than the long and tedious code when libsbml functions are directly used.

For detailed description and list of all available functions in the toolbox, please visit this link for the deisgn of the BioSIMI-Python toolbox. (yet to update the design document with new classes and changes)


Example 1: Multiple biomolecular subsystems interactions - 

In this example, we will consider three models written in SBML given to us. There are two double phosphorylation subsystems and an incoherent feedforward loop subsystem. We intend to have all of the three subsystems inside a synthetic cell. There are different kinds of interactions that occur which can be modeled using this toolbox. 

Shared cellular resources: A list of molecules present inside a cell which all subsystems share as common resources. 
Combine subsystems: If desired, all species with the same name that occur across different subsystems may be allowed to be shared among subsystems. 
Interactions between subsystem: Modeling of species interacting with each other can be done. For example, Species A activates Species B and so on. 

Code for tutorial.py: 
Code for the member functions used from the System class is here and from Subsystem class is here.
The subsystem class consists of the important methods for connecting/shared species/combining models.

Run - 
>> python tutorial.py  
In the terminal from the BioSIMI-Python directory in the repository to run the following example. 

