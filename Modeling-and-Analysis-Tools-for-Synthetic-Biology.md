The following table contains a list of software tools that may be used for modeling, simulation, and analysis of biochemical systems commonly encountered in synthetic biology. A good review of computational tools for synthetic biology can be found in [[1]](https://www.sciencedirect.com/science/article/pii/S0958166909001001). However, this paper, published in 2009, does not cover the recent developments in software tools for synthetic biology. Also, there aren't any good up-to-date repositories online which maintain the list of software tools for synthetic biology. 

Key points -  
1. The software tools developed for design of synthetic circuits and other similar helper tools which automate some tedious task are **not** a part of the software list here. This review of software tools for synthetic biology is concerned primarily with modeling. Hence, the scope here is limited to tools that perform mathematical modeling, simulations, and implement various analysis techniques using models. 

2. Systems Biology Markup Language [SBML](http://sbml.org/) is the most widely used language for modeling of biological systems. It promotes inter-operability of models and allows reuse and development of models among different research groups all around the world. Hence, we have focused on the software tools which support SBML and the extent of their SBML support has also been documented. For a list of all software that support SBML, refer to [this link](http://sbml.org/SBML_Software_Guide/SBML_Software_Summary).

3. The "Year" column has the year the particular software was first launched and the "Active" column specifies whether or not the software development is still active. 

4. The list is classified into two parts - 
   1. Modeling software
   2. System identification and other analysis software

The software that are especially developed for synthetic biology applications, and the software that offer full SBML support have been repeated separately at the end. 

## Modeling software

**Note : You can scroll the table horizontally (using two fingers on your track-pad or touch to scroll horizontally, if that's available)** 

<table>
<thead><tr><th rowspan = 2, position: absolute>Software Name</th><th rowspan = 2>Short description</th><th rowspan = 2>Year</th><th rowspan = 2>Active</th><th colspan = 2>SBML</th><th colspan = 2>Simulations</th><th>Open Source</th><th>Dependencies</th><th colspan = 3>API</th><th>GUI</th><th>Web App</th></tr></thead><tbody>
 <tr><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>Import</td><td>Export</td><td>ODE</td><td>SSA</td><td>&nbsp;</td><td>&nbsp;</td><td>Python</td><td>C++</td><td>Java</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td><a href = "https://github.com/ananswam/bioscrape">bioscrape</a></td> <td> Flexible model specification using text XML, Fast simulation, and bayesian parameter inference for biological circuits. Cell division modeling, delays in models and some other features. </td><td>2017</td><td>Y</td><td>Y</td><td>N</td><td>Y</td><td>Y</td><td>Y</td><td>Python</td><td>N</td><td>N</td><td>N</td><td>N</td><td>N</td></tr>
 <tr><td><a href = "https://github.com/BuildACell/txtlsim">txtlsim</a></td><td>In-silico prototyping of tx-tl ciruits, modeling and simulation. Parameter identification using MCMC</td><td>2013</td><td>Y</td><td>N</td><td>Y</td><td>Y</td><td>N</td><td>Y</td><td>MATLAB</td><td>N</td><td>N</td><td>N</td><td>N</td><td>N</td></tr>
 <tr><td><a href="https://github.com/klavinslab/gro">Gro</a></td><td>The gro bacterial micro-colony growth specification and simulation software.</td><td>2013</td><td>Y</td><td>N</td><td>N</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td><a href = "http://copasi.org/">COPASI</a></td><td>Software for modeling, simulation and analysis of biochemical reaction systems. (Almost) fully supports all SBML constructs and a variety of available analysis options. </td><td>2006</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>N</td><td>N</td><td>Y</td><td>N</td><td>Y</td><td>N</td></tr>
 <tr><td><a href="https://openwetware.org/wiki/TABASCO">TABASCO</a></td><td>Simulating gene expression at base pair resolution. Makes such a simulation computationally feasible by using Gibson accelerated Gillespie SSA.</td><td>2007</td><td>N</td><td>N</td><td>N</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>Java</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td><a href = "http://vcell.org/">VirtualCell</a></td><td>Modeling of cell biological systems. Various simulation algorithm options. Spatial modeling. Modeling of 2D 3D diffusion and various other features</td><td>2003</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>N</td><td>N</td><td>N</td><td>N</td><td>N</td><td>Y</td><td>Y</td></tr>
 <tr><td><a href="http://antimony.sourceforge.net/antimony-why.html">Antimony</a></td><td>Human readable and writable language for modeling that is also compatible with SBML. Modular modeling language to allow compartmentalized model creation. Designed focusing on genetic networks.</td><td>2009</td><td>Y</td><td>Y</td><td>Y</td><td>N</td><td>N</td><td>Y</td><td>C</td><td>N</td><td>Y</td><td>N</td><td>N</td><td>N</td></tr>
 <tr><td><a href = "https://team.inria.fr/ibis/genetic-network-analyzer-gna/">Genetic Network Analyzer</a></td><td>Modeling, simulation, analysis and qualitative modeling of gene regulatory networks. Doesn't need parameter numerical values. User gives inequality constraints for parameters. Edit and visualize models in an SBGN compliant manner. Analysis features include model checking, steady state analysis etc.</td><td>2003</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>&nbsp;</td><td>N</td><td>N</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>Y</td><td>N</td></tr>
 <tr><td><a href = "http://doc.ginsim.org/gui-graph.html">GINSim</a></td><td>Qualitative modeling of gene regulatory networks. </td><td>2010</td><td>Y</td><td>N</td><td>N</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>N</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td><a href = "http://www.async.ece.utah.edu/tools/BioSim/docs/iBioSim_SynBio_Tutorial.html">iBioSim</a></td><td>Modeling of metabolic networks, cell signaling pathways. First software to clear all SBML test suite cases and first software to incorporate Synthetic Biology Open Language (SBOL). Various other features available. </td><td>2015</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>JRE</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>Y</td><td>&nbsp;</td></tr>
 <tr><td><A href = "https://github.com/opencobra/MASS-Toolbox/wiki">MassToolbox</a></td><td>Supports SBML Test Suite. Analysis features include steady state analysis, dynamic flux balance analysis, and phase portraits.</td><td>2014</td><td>N</td><td>Y</td><td>Y</td><td>Y</td><td>&nbsp;</td><td>N</td><td>Mathematica</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td><a href = "http://pybrn.sourceforge.net/webtutorial.html">pybrn</a></td><td>Create SBML models simply (wrapper around libSBML), view SBML models in a better text format and perform some analysis such as steady state analysis, conservation analysis. </td><td>2012</td><td>&nbsp;</td><td>Y</td><td>Y</td><td>Y</td><td>N</td><td>Y</td><td>Python</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>N</td><td>&nbsp;</td></tr>
 <tr><td><a href = "https://www.mathworks.com/products/simbiology.html">SimBiology</a></td><td>Mathworks product, MATLAB toolbox for creating, simulating and analyzing models for computational biology. Various simulation and analysis features available. </td><td>2015</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>N</td><td>MATLAB</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>Y</td><td>&nbsp;</td></tr>
 <tr><td><a href = "http://www.tinkercell.com/">TinkerCell</a></td><td>Modeling of synthetic biology circuits. Users draw models, then may simulate and run analysis tools.</td><td>2010</td><td>N</td><td>Y</td><td>Y</td><td>&nbsp;</td><td>&nbsp;</td><td>Y</td><td>N</td><td>Y</td><td>Y</td><td>&nbsp;</td><td>Y</td><td>N</td></tr>
 <tr><td><a href = "http://wiki.biouml.org/index.php/Landing">BioUML</a></td><td>Modeling, simulation, analysis, system identification, full SBML support, graphical modeling, GUI support, visualizations</td><td>2003</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>Java</td><td>&nbsp;</td><td>&nbsp;</td><td>Y</td><td>Y</td><td>N</td></tr>
 <tr><td><a href = "http://celldesigner.org/">CellDesigner</a></td><td>Modeling by drawing gene regulatory networks and biochemical systems. Simulate and visualize. Graphical interface. Integrations with COPASI etc. possible</td><td>2003</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>&nbsp;</td><td>JRE</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>Y</td><td>&nbsp;</td></tr>
 <tr><td><a href = "http://pysb.org/">PySB</a></td><td>Model creation, simulation, analysis. Python based. Can create models using modules of resuable systems.</td><td>2016</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>Python</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>N</td><td>N</td></tr>
 <tr><td><a href = "http://pysces.sourceforge.net/">PySCes</a></td><td>Human readable modeling language. SBML compatible. Various analyses available. MetabolicControlAnalysis,BifurcationAnalysis,FluxBalanceAnalysis</td><td>2005</td><td>N</td><td>Y</td><td>Y</td><td>Y</td><td>&nbsp;</td><td>Y</td><td>Python</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>N</td><td>N</td></tr>
 <tr><td><a href = "http://roadrunner.sourceforge.net/RoadRunner/Welcome.html">RoadRunner</a></td><td>Interactive simulation library. Completed succesfully all tests in SBML Test Suite (except fast reactions, delays)</td><td>2010</td><td>Y</td><td>Y</td><td>&nbsp;</td><td>Y</td><td>Y</td><td>Y</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td><a href = "http://synbioss.sourceforge.net/">SynBioSS</a></td><td>Modeling and simulating gene ragulatory networks. Stochastic or deterministic. Has a GUI. Provides a Designer tool to transform BioBricks or other biochemical reactions to modules that can be simulated. Also, provide a wiki which stores parameter values.</td><td>2008</td><td>N</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>N</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>Y</td><td>N</td></tr>
 <tr><td><a href = "https://github.com/libsbmlsim/libsbmlsim">LibSBMLSim</a></td><td>Simulation of SBML ODEs with a command line interface and several APIs.</td><td>2013</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td><td>N</td><td>Y</td><td>Y</td><td>Y</td><td>N</td><td>N</td></tr>
</tbody></table>

## Analysis Software
The following tools are specifically developed for analysis tools on biochemical models. Most of the software in the table above also have their own analysis tools available along with model creation features. They will not be repeated here. So, here's a list of other software that might be helpful in analysis of synthetic biology model analysis - 

### System identification tools - 

1. [txtlsim-mcmc](https://github.com/BuildACell/txtlsim) - MATLAB based bayesian interference using Monte Carlo Markov Chain for parameter identification of TX-TL ciruits. 
2. [ABC-SysBio](http://www.theosysbio.bio.ic.ac.uk/resources/abc-sysbio/) - Python based tool for parameter inference and model selection. Works with both deterministic and stochastic models written in SBML. Combines three algorithms: ABC rejection sampler, ABC SMC for parameter inference and ABC SMC for model selection.
3. [AMICI](http://icb-dcm.github.io/AMICI/) - Sensitivity analysis for SBML models. 
4. [BioBayes](http://www.dcs.gla.ac.uk/BioBayes/) - Bayesian Interference for Systems Biology. Parameter inference using Metropolis-Hastings algorithm, Markov Chain Monte Carlo, and other model analysis features.
5. [BioPARKIN](http://bioparkin.zib.de/) - Standalone software for system identification of SBML models using a variant of Gauss-Newton algorithm and parameter sensitivity analysis. Provides a GUI and supports discrete SBML events.
6. [ByoDyn](https://sourceforge.net/p/byodyn/wiki/Home/) - Various methods for system identification available. Python based software released in 2016. Supports most features of SBML including delays, events, rules etc. 
7. [DEDiscover](https://www.dediscover.org/) - Parameter interference of standard and delated ODE models. 
8. [GNU MCSim](https://www.gnu.org/software/mcsim/) - Bayesian interference using MCMC, or design your own statistical model. Features to optimize experimental design. Latest version released in May, 2018. 

### Other analysis software - 

1. [SensA](https://omictools.com/sensa-tool) - Web based tool for sensitivity analysis, metabolic control analysis, and different visualization features available for models. 
2. [DBSolve](https://bmcsystbiol.biomedcentral.com/track/pdf/10.1186/1752-0509-4-109?site=bmcsystbiol.biomedcentral.com) - Automated local sensitivity analysis, idenitifiability analysis, and various visualization tools for kinetic models. 
3. [GenoCAD](https://genocad.com/) - Design synthetic DNA molecules and simulate constructs. A web app.
4. [SBW](http://sbw.sourceforge.net/) - Systems Biology Workbench. Connecting different software tools so that functionality can be reused while developing other tools. 

## Software especially designed for Synthetic Biology
Some software that might be particularly helpful in modeling, simulation and analysis of synthetic biology circuits are mentioned below. Refer to the table/list above for description and features or visit their respective links. 
1. [txtlsim](https://github.com/BuildACell/txtlsim)
2. [bioscrape](https://github.com/ananswam/bioscrape)
3. [COPASI](http://copasi.org/)
4. [Genetic Network Analyzer](https://team.inria.fr/ibis/genetic-network-analyzer-gna/)
5. [iBioSim](http://www.async.ece.utah.edu/tools/BioSim/docs/iBioSim_SynBio_Tutorial.html)
6. [TinkerCell](http://www.tinkercell.com/)
7. [GNU-MCsim](https://www.gnu.org/software/mcsim/)
8. [SynBioSS](http://synbioss.sourceforge.net/)
9. [BioUML](http://wiki.biouml.org/index.php/Landing)

## Software with full SBML support
Refer to the [SBML Test Suite Database](http://sbml.org/Facilities/Database/) for details on the extent to which SBML support is provided by different software. Simulators which pass most tests can be found at [this link](http://sbml.org/Facilities/Database/Simulator). The latest versions of COPASI, BioUML, iBioSim, LibSBMLSim, and RoadRunner pass most tests (as on August 2018). BioUML passes all tests. 