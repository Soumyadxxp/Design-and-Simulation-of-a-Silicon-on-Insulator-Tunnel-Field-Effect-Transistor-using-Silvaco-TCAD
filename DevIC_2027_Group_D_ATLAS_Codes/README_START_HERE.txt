DEVIC 2027 PAPER - GROUP D SILVACO ATLAS SIMULATION DECKS
TFET based Nano-Biosensors for Ovarian Cancer Cell and Biomarker Detection

START HERE
----------
Extract the ZIP. In DeckBuild, open each .in file and run independently.
Use the numbered folders in order. Keep the device width at 1 um, drain
bias at 1 V, and gate sweep from 0 to 2 V. File names are unique per case.
The deck scripts generate transfer .log and structure .str files for TonyPlot.

01_Cavity_Thickness_Study: eight decks (3, 4, 5, 6 nm; each REF and BIO)
 REF: kbio=1, qbio=0 (air-equivalent neutral reference).
 BIO: kbio=5, qbio=-1.57e14 elementary charges/cm^2 (generic stress test).
 3/4/5 nm: original saved Group D cavity-study decks, unchanged.
 6 nm: final 500-Gummel-iteration initialization / 0.01 V gate sweep,
       reconstructed from the final reference code pasted in the chat,
       with the required qbio=0 correction. The companion BIO deck is
       the same template with kbio=5 and qbio=-1.57e14 and a distinct tag.
       The exact separately executed BIO deck was not recovered. These
       templates match the configuration and output-log names used in the
       paper, but are not independently rerun or bit-for-bit verified in ATLAS.
The 3/4/5 nm sweep uses 0.05 V steps. The paper compares thicknesses on a
common 0.05 V grid. All decks use the fixed Group D quantum mesh prescription.
The cavity and adjacent TiO2 thicknesses increase together; vertical anchors
follow the translated silicon boundaries while quantum spacings stay fixed.

02_HE4_3nm_Study: optional, complete six saved decks for the HE4 stage
 of the paper (Air, Neutral, 74, 165, 327, 386 pM). This is a separate
 experiment at fixed 3 nm. Do NOT use the generic -1.57e14 cm^-2 charge
 as an HE4 concentration. See the included original README and parameters.

PROVENANCE AND CHECKS
---------------------
Original 3-5 nm and HE4 decks have been copied directly from the earlier
saved archives. The 6 nm templates reflect the later code shared in chat;
the final corrected reference LOG in the paper was
tfet_tfet_d_6nm_ref(1).log (not the earlier tfet_tfet_d_6nm_ref.log).
The paired charged LOG was tfet_tfet_d_6nm_bio.log.
New 6 nm files will use the corresponding base log names (without '(1)').
The earlier incorrect/incomplete 6 nm version is deliberately excluded.
Paper results were calculated from the user's completed transfer logs;
the exact source text of every run cannot be guaranteed from LOG files.
No ATLAS execution was performed in preparing this archive.

Check convergence and the expected completed VGS range (0 through 2 V).
Maintain the common Group D mesh, physical models, and wdev=1.0. Do not
use the older current-scaling comments in the saved decks to rescale each
case individually; that would invalidate the paper's comparisons.
The paper's SS is the minimum positive sampled interval on the common grid;
the DeckBuild "subvt"/SS extract may differ slightly.
