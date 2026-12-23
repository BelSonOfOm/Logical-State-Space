# The Logical State Space

Charbel Dargham, M1 Quantum Information, Sorbonne Université.

A neuroscientist reads a brain in two layers: the anatomical wiring, which is fixed, and the activity that runs over it. The connectome is the two read together. The Logical State Space (LSS) reads a quantum computation the same way. The wiring is the chip, with its cells and the couplings the hardware allows. The activity is the algorithm: at each moment, which cells the dynamics binds together and what it does to them. A second inspiration is general relativity, where matter curves geometry and geometry moves matter, both from one action. Here the matter is the algorithm's field of observables, and the geometry is the design, meaning where each variable sits on the chip and when each operation runs.

The LSS is a triple (C, F, Φ), built from the Lindbladian of the machine. C is an automaton that records what the dynamics does on the chip. F is a field of observables and states over regions of space-time. Φ is a dynamics that couples the field to the design. The construction asks two questions of this geometry: can it see structure that the gate list hides, and can it be made to prefer cheaper designs? The test bed is Alice & Bob's cat-qubit architecture, priced with its phase-flip noise model (Pappalardo et al. 2026).

## The current document

`LSS_construction_and_first_evidence.pdf` (4 December 2026, 16 pages) gives the construction and its first evidence. It defines the cells, the chip and the generator; the automaton C, whose steps and hyperedges are forced by the generator; the field F, valued in the differential algebra of the Pauli field with the noise dilated; and the dynamics Φ, the variation of one action over designs and fields. Section 5 proves that F is a presheaf and cannot be a sheaf.

Section 7 tests whether the LSS reveals hidden structure. Four structures are planted in small circuits, each beside a control with the same dependency graph, so that a compiler looking at the circuit's shape cannot tell the two apart. One reading of the LSS separates each pair: free fermions in disguise (by the frustration graph of the labels, after Chapman and Flammia), a hidden conserved quantity (by the constant global sections of F), a GHZ-type block (by its irreducible three-party correlation, 0.977 bits against 0.000), and qubits that provably never change (by the constant one-cell sections of F). Section 8 lists the six questions that remain open, first among them how Φ should reward compressing time.

## Earlier documents

`october_2026/` holds the first version of the construction (October 2026), worked out on breadth-first search, quantum teleportation and the BB84 protocol: a first description, the construction of its first two layers, and the gluing of its temporal axis. The current document replaces it; the sources compile with pdflatex from that folder.

## Applications

The first application to data, the layer zero of a dataset of learning problems, is in [BelSonOfOm/Experiments_for_trainability_and_simul](https://github.com/BelSonOfOm/Experiments_for_trainability_and_simul).
