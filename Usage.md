## Tutorial examples 

There are two main examples which demonstrate the usage -

### Creating new SBML models using simple commands
Using simple commands available as the member functions of the [SimpleModel](https://github.com/BuildACell/txtlsim-python/blob/master/BioSIMI-Python/modules/SimpleModel.py) and [NewReaction](https://github.com/BuildACell/txtlsim-python/blob/master/BioSIMI-Python/modules/NewReaction.py) classes, we can create models getting rid of the long and tedious approach when using libsbml directly. 
The [tutorial_modeling.ipynb](https://github.com/BuildACell/txtlsim-python/blob/master/BioSIMI-Python/tutorial_modeling.ipynb) creates a Double Phosphorylration (DP) SBML model from scratch. Run the following command from a terminal in the BioSIMI-Python directory to open a browser tab with the list of files inside the directory. 

```
jupyter notebook
```

Click on the tutorial_modeling.ipynb file to open the jupyter notebook and press Shift + Enter to run the cells.

### Multiple Biomolecular Subsystems Interactions - 

In this example, we consider three models written in SBML (these models may be generated using the methods described in the previous example). There are two double phosphorylation subsystems and an incoherent feedforward loop subsystem model. We intend to have all of the three subsystems inside a synthetic cell. There are different kinds of interactions that occur which can be modeled using this toolbox. The methods in the [Subsystem](https://github.com/BuildACell/txtlsim-python/blob/master/BioSIMI-Python/modules/Subsystem.py) and [System](https://github.com/BuildACell/txtlsim-python/blob/master/BioSIMI-Python/modules/System.py) class have been used in this example.

* Shared cellular resources: A list of molecules present inside a cell which all subsystems share as common resources. 
* Combine subsystems: If desired, all species with the same name that occur across different subsystems may be allowed to be shared among subsystems. 
* Interactions between subsystem: Modeling of species interacting with each other can be done. For example, Species A activates Species B and so on. 

The [tutorial_interconnection.ipynb](https://github.com/BuildACell/txtlsim-python/blob/master/BioSIMI-Python/tutorial_interconnection.ipynb) uses SBML models of double phosphorylation and an incoherent feedforward loop to demonstrate the three interactions described above. 

Run the following command from a terminal in the BioSIMI-Python directory to open a browser tab with the list of files inside the directory. 

```
jupyter notebook
```

Click on the tutorial_interconnection.ipynb file to open the jupyter notebook and press Shift + Enter to run the cells.
