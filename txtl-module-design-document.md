This page serves as the design document for the `txtl` module that is part of the `txtlsim` package.  The `txtl` module provides a set of helper functions that can be used to create an SBML model that is compatible with other components of the `txtlsim-python` toolbox.

Key features:
* Provides functions that match TX-TL experimental workflows to quickly create a simulation of a TX-TL experiment
  * DNA assembly (`txtl.assemble_dna`)
  * Extract and buffer customization (`txtl.add_extract`, `txt.add_buffer`)
  * Addition of inducers and other molecules (`txtl.add_species`)
  * Circuit construction by combining components (`txtl.combine_tubes`)
  * Simulation and plotting (`txtl.simulate`, `txtl.plot`)
* Automatically adds reactions required to model TX-TL mechanisms such as resource utilization (NTPs, amino acids, energy) and linear DNA degradation
* When combined with the `BioSIMI` module, can be used to create subsystem models and artificial cells
* Supports simulation of *in vivo* experiments through the use of the `cell` object

# Example
The following example illustrates the usage of the toolbox:

    % Set up the standard TXTL tubes
    tube1 = txtl.extract('E30VNPRL');
    tube2 = txtl.buffer('E30VNPRL');

    % Now set up a tube that will contain our DNA
    tube3 = txtl.newtube('gene_expression');

    % Define the DNA strands, and all the relevant reactions
    gene1 = txtl.assemble_dna('ptet(50)', 'utr1(20)', 'tetR(1200)')
    txtl.add_dna(tube3, gene1, 1, 'plasmid');

    gene2 = txtl.assemble_dna('ptet(50)', 'utr1(20)', 'deGFP(1000)')
    txtl.add_dna(tube3, gene2, 1, 'plasmid');

    % Mix the contents of the individual tubes
    well1 = txtl.combine_tubes([tube1, tube2, tube3]);

    % Run a simulaton
    simData = txtl.runsim(well1, 8 * txtl.hours);

    % plot the result
    txtl.plot(simData, well1);

# Class structure
The `txtl` module uses `libsbml` classes to represent the core objects in a model.  This enables the use of any `libsbml` compatible library for further operations.  There are two new classes that are defined within the `txtl` module:
* `tube` - the `tube` class is used to hold the contents of a tube.  It is an SBML container, but with some additional functions that allow you to manipulate tubes
* `DNA` - the `DNA` class (and its subclasses) is used to represent a strand of DNA.  It is an SMBL species, but with some additional functions that allow assembly of pieces of DNA and representation as a linear strand of DNA or a plasmid.

## Tube class
### Data attributes
### Methods

## DNA classes
### DNA_promoter - promoter sequence.
### DNA_UTR - untranslated region (includes ribosome binding site)
### DNA_CDS - coding sequence
### DNA_terminator - terminator sequence
### DNA_segment - DNA segment consisting of promoter-UTR-CDS-terminator
### DNA_construct - list of one or more DNA segments (plasmid or linear)

# Library structure
The following files and subdirectories are used to organize the code:

    txtl/ - TX-TL modeling module
        assembly.py - functions to assemble DNA
        dna.py - DNA classes
        tube.py - tube class
        models/
            prom_<name>.py - promoter model
            utr_<name>.py - untranslated region model
            cds_<name>.py - coding sequence model
    biosimi/ - BioSIMI module
    sbmlutil/ - helper functions for interacting with libsbml

