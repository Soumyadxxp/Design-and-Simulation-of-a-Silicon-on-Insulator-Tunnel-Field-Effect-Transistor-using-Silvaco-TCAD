SOI TFET Biosensor with N+ Source Pocket and SiO₂/TiO₂ Gate Stack
Project Overview
This project presents the design and simulation of a
Silicon-on-Insulator (SOI) Tunnel Field-Effect Transistor (TFET) with an
N+ source pocket, a SiO₂/TiO₂ gate dielectric stack, and a
biomolecule-sensitive cavity. The device is modelled using Silvaco
ATLAS TCAD to investigate its electrical characteristics and potential
application in label-free biosensing.

The N+ pocket is positioned near the source--channel junction to modify
the electric field and enhance band-to-band tunnelling (BTBT). The
dual-dielectric gate stack combines a thin SiO₂ layer with high-k TiO₂,
while the cavity allows the influence of biomolecule permittivity and
interface charge to be studied.
Device Structure
The simulated device includes:
- Source: P+ silicon, doping concentration of 1 × 10²⁰ cm⁻³
- Channel: N-type silicon, doping concentration of 1 × 10¹⁶ cm⁻³
- Drain: N+ silicon, doping concentration of 1 × 10¹⁸ cm⁻³
- N+ source pocket: 1 × 10¹⁹ cm⁻³, with dimensions of 8 nm × 3
  nm
- Silicon film: 20 nm
- Gate dielectric: 2 nm SiO₂
- High-k dielectric: TiO₂, relative permittivity 80
- Biomolecule cavity: 8 nm lateral length and approximately 3 nm
  thickness
- Gate work function: 4.26 eV
The structure dimensions and coordinates are defined in micrometres in
the ATLAS input deck.
Simulation Configuration
  Parameter                                                   Value
  Biomolecule relative permittivity (kbio)                    5.0
Biomolecule/SiO₂ interface charge (qbio)      −1.57 × 10¹⁴ cm⁻²
Drain voltage (vd)                                        1.0 V
Maximum gate voltage (vgmax)                              2.0 V
Gate voltage step                                          0.05 V
Electron tunnelling effective mass (me_t)               0.15 m₀
Hole tunnelling effective mass (mh_t)                   0.25 m₀
Gate work function                                        4.26 eV
Physical Models
The ATLAS deck enables the following models:
- Non-local band-to-band tunnelling (bbt.nonlocal)
- Reverse band-to-band tunnelling (bbt.reverse)
- Shockley--Read--Hall (SRH) recombination
- Auger recombination
- Concentration- and field-dependent mobility
- Bandgap narrowing
- Fermi--Dirac carrier statistics
These models are used to study tunnelling and carrier behaviour in the
proposed TFET structure.
Key Electrical Parameters
The simulation extracts the following device metrics:
- Threshold voltage (Vth): Estimated from the transfer
  characteristic using the maximum-slope method.
- Subthreshold swing (SS): Extracted from the subthreshold region
  of the drain-current versus gate-voltage curve.
- ON-state current (Ion): Maximum drain current in the simulated
  gate-voltage sweep.
- OFF-state current (Ioff): Drain current at a gate voltage of 0
  V.
The transfer characteristics (ID--VG) and simulated device structure are
saved for inspection using TonyPlot.
Running the Simulation
1. Open Silvaco ATLAS or the Silvaco DeckBuild environment.
2. Save the supplied ATLAS input deck as a .in or .cmd file.
3. Set the simulation parameters (kbio, qbio, vd, vgmax, and
   tunnelling masses) as required.
4. Run the deck in DeckBuild.
5. Inspect the generated log and structure files in TonyPlot.
6. Review the extracted Vth, SS, Ion, and Ioff values.
Generated Output
The output filenames are controlled by the tag variable. With the
default tag k5_qneg, the deck is intended to generate:
- tfet_k5_qneg.log --- gate-sweep electrical data
- tfet_k5_qneg.str --- saved device structure
The extraction statements report Vth, SS, Ion, and Ioff in the DeckBuild
output.
Biosensing Study
The current input deck represents one simulation condition: biomolecule
relative permittivity of 5.0 and interface charge of −1.57 × 10¹⁴ cm⁻².
To evaluate sensing behaviour, repeat the simulation for multiple
biomolecule permittivities and interface-charge values, keeping other
parameters fixed. Compare the resulting transfer curves and extracted
electrical parameters to quantify the response.
Notes and Limitations
- The simulated structure and results depend on the accuracy of the
  geometry, material definitions, mesh, physical models, and solver
  settings.
- The current deck represents a single biomolecule condition; it does
  not by itself establish biosensor sensitivity or selectivity.
- The device width is a scaling parameter for the 2D current. The
  wdev value should be chosen and documented consistently when
  comparing current values.
- Verify that the installed ATLAS version supports the user-defined
  biomolecule material, interface syntax, and all model statements
  used in the deck.
- Review the extracted values and convergence behaviour before drawing
  performance conclusions.
Objective
The objective is to investigate how the N+ source pocket, SiO₂/TiO₂ gate
stack, and biomolecule-dependent dielectric properties influence the
electrical performance of an SOI TFET, and to assess its potential for
low-power, label-free biosensing.
Tools
- Silvaco ATLAS TCAD
- Silvaco DeckBuild
- TonyPlot
