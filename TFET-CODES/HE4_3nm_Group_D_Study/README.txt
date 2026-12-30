HE4 SOI-TFET SCENARIO STUDY | 3 NM CAVITY

Six separately runnable SILVACO ATLAS decks.
Open and run each in DeckBuild, starting with the air-equivalent and
dielectric-matched controls, then 74, 165, 327 and 386 pM scenarios.
Each creates its own .log, initial .str and final .str files.
These decks were statically checked against the selected 3 nm device,
but have not been executed in SILVACO.

DEVICE AND NUMERICAL SETTINGS
3 nm cavity and 3 nm adjacent TiO2; 8 nm cavity length; all original
region geometry, regular mesh, Group D quantum mesh, bias, physical
models, effective masses, doping and work function are unchanged
from the completed 3 nm cavity-thickness study.
For this HE4 study, every deck uses the same 500-iteration equilibrium
initialization strategy, Newton bias solution, fine initial drain
ramp, drain voltage 1 V, gate sweep 0-2 V in 0.01 V steps.
Use the output logs to verify actual completed sweep and convergence.
Keep wdev=1.0 in every run; do not individually rescale current.

SOURCE AND MAPPING
A. Bhattacharyya, D. De and M. Chanda, “Ovarian-Cancer Biomarker
(HE4) Recognition in Serum Using Hetero TFET Biosensor,” IEEE
Transactions on Nanotechnology, vol. 22, pp. 238-244, 2023.
DOI: 10.1109/TNANO.2023.3272926.
The supplied article's Table III gives the subgroup average pM values;
Table V and the Section V-D text give effectual equivalent interface
charge magnitude in units of 10^14 per square metre.
Divide by 10^4 to express elementary charges per square centimetre;
use negative sign for the paper's negatively charged HE4 scenario.
Example: 2.005e14 / 1e4 = 2.005e10, hence 74 pM -> -2.005e10.

Important: this transfers the prior paper's equivalent charge cases
to our distinct device as an assumption, not an experimentally
established relationship between HE4 solution concentration and
adsorbed surface charge in this 8 x 3 nm cavity. The paper has a
different device architecture and histology ranges overlap. Do not
interpret these four scenarios as diagnostic thresholds or a
validated limit of detection. kbio=5 is an effective model assumption,
not a measured HE4 dielectric constant. The earlier generic charge
-1.57e14 cm^-2 is NOT a concentration case and is not used here.

ANALYSIS
For each concentration scenario, use the magnitude of drain current
at identical Vgs and Vds. Let I_air denote k=1,q=0 and I_0 denote
k=5,q=0. Compute charge-only response as
    signed S_charge = (I_C - I_0)/I_0
    absolute S_charge = abs(I_C - I_0)/I_0
also compute total dielectric+charge response relative to I_air:
    S_air = abs(I_C - I_air)/I_air
For percent, multiply by 100. Keep signed response to see direction.
Do not divide by zero or overinterpret ratios at numerical leakage
floor. Use a common gate voltage (e.g. 1 V) plus full Vgs curves.
Compare concentration changes using the neutral k=5 control, not
only air, since the change in permittivity can dominate the response.
Validate any small differential signal against numerical repeatability
and mesh convergence before asserting detection. Report only simulated
responses, not clinical sensitivity, diagnosis, specificity or LOD.

FILES
HE4_3nm_D_00_air.in: k=1, q=0
HE4_3nm_D_01_neutral.in: k=5, q=0
HE4_3nm_D_02_74pM.in: k=5, q=-2.005e10
HE4_3nm_D_03_165pM.in: k=5, q=-4.472e10
HE4_3nm_D_04_327pM.in: k=5, q=-8.862e10
HE4_3nm_D_05_386pM.in: k=5, q=-1.0461e11
