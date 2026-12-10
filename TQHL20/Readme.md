# TQHL2.0: Multimodal Fragmentation of Hidden-Heavy Scalar Tetraquarks with HF-NRevo
## State-driven multimodal ZM-VFNS fragmentation functions for hidden-heavy scalar tetraquarks

The **TQHL2.0** project provides a family of multimodal collinear fragmentation functions (FFs) for hidden-heavy scalar tetraquarks within the Zero-Mass Variable-Flavor Number Scheme (ZM-VFNS).

Originally introduced in Ref. [1] and subsequently extended in Ref. [2], the TQHL2.0 family builds upon the previous **TQHL1.1** [3] and **TQHL1.0** [4,5] releases by introducing a **state-driven** description of heavy-flavor fragmentation, where alternative microscopic formation mechanisms are associated with the internal structure of the produced exotic hadron.

## Available fragmentation functions

The currently available TQHL2.0 grids encompass five hidden-heavy scalar tetraquark states:

| State | Flavor sector | LHAPDF grid | Reference |
|---|---|---|---|
| $X(3860)$ | Hidden-charm, nonstrange | `TQHL20_cs_X3860_nlo` | [1] |
| $X(3960)$ | Charm-strange | `TQHL20_cs_X3960_nlo` | [1] |
| $X(4500)$ | Charm-strange | `TQHL20_cs_X4500_nlo` | [2] |
| $X(4700)$ | Charm-strange | `TQHL20_cs_X4700_nlo` | [2] |
| $X_b(s)$ | Bottom-strange (hypothetical) | `TQHL20_cs_Xbs10700_nlo` | [1] |

The original TQHL2.0 construction [1] covers representative hidden-charm and hidden-bottom configurations, while its subsequent extension [2] enlarges the scalar charm-strange sector toward a more comprehensive fragmentation description of the hidden-heavy tetraquark spectrum.

## Multimodal fragmentation framework

The starting-scale inputs implement two complementary microscopic formation mechanisms:

- **Compact-direct fragmentation:** a heavy quark fragments into a compact tetraquark through a Suzuki-inspired approach [6,7].
- **Scalar-diquark fragmentation:** tetraquark formation proceeds through a sequential fragmentation mechanism mediated by an intermediate scalar diquark [8].

Both mechanisms are consistently embedded into the **Heavy-Flavor NonRelativistic Evolution (HF-NRevo)** timelike scheme [9,10].

The final LHAPDF6 grids are generated through all-order numerical DGLAP evolution, with gluon and additional quark fragmentation channels generated radiatively from the constituent-heavy-quark initial conditions.

## Fragmentation uncertainties

The TQHL2.0 FFs feature an uncertainty-aware construction incorporating two complementary sources of fragmentation uncertainty:

- **F-MHOUs:** fragmentation missing higher-order uncertainties, estimated through correlated variations of the characteristic renormalization and initial factorization scales.
- **F-NPWFs:** fragmentation nonperturbative wave-function uncertainties, estimated through controlled variations of the intrinsic transverse-momentum parameter entering the Suzuki-inspired initial conditions.

Each formation mechanism is represented by nine replicas obtained from a nested scan of perturbative and nonperturbative parameters, yielding a total of eighteen replicas per tetraquark species.

### Replica structure

| ID | Mode    | $K_{\mu}$ | $\langle {\vec q}_T^{2} \rangle$ [GeV²] |
|----|---------|-----------|----------------------------------------|
| 0  | direct  | 1   | 4.0 |
| 1  | direct  | 1   | 3.5 |
| 2  | direct  | 1   | 4.5 |
| 3  | direct  | 0.5 | 4.0 |
| 4  | direct  | 0.5 | 3.5 |
| 5  | direct  | 0.5 | 4.5 |
| 6  | direct  | 2   | 4.0 |
| 7  | direct  | 2   | 3.5 |
| 8  | direct  | 2   | 4.5 |
| 9  | diquark | 1   | 4.0 |
| 10 | diquark | 1   | 3.5 |
| 11 | diquark | 1   | 4.5 |
| 12 | diquark | 0.5 | 4.0 |
| 13 | diquark | 0.5 | 3.5 |
| 14 | diquark | 0.5 | 4.5 |
| 15 | diquark | 2   | 4.0 |
| 16 | diquark | 2   | 3.5 |
| 17 | diquark | 2   | 4.5 |

- $K_{\mu}$ encodes the perturbative energy-scale variations (F-MHOUs).
- $\langle {\vec q}_T^{2} \rangle$ controls the nonperturbative wave-function profile (F-NPWFs).

Replicas 0 and 9 correspond to the reference parameter configurations of the compact-direct and scalar-diquark modes, respectively.

The replica ensemble represents a structured exploration of theoretically motivated parameter variations rather than a statistical Monte Carlo sample.

This architecture allows users to isolate perturbative and nonperturbative effects or combine them consistently in phenomenological uncertainty estimates.

The additional normalization dependence associated with the scalar-diquark form-factor scale $\Lambda_{\mathcal D}$ can be investigated independently through the analytical rescaling prescriptions discussed in Refs. [1,2].

## Physics highlights

- **State-driven fragmentation:** a unified description of hidden-heavy scalar tetraquarks with different constituent-flavor configurations.

- **Multimodal formation:** alternative compact-direct and scalar-diquark fragmentation mechanisms embedded into a common perturbative QCD framework.

- **Uncertainty-aware fragmentation:** systematic propagation of perturbative and nonperturbative fragmentation uncertainties through dedicated replica ensembles.

- **Flavor-dependent production hierarchy:** the relative phenomenological importance of the two formation mechanisms depends on the internal quark composition of the produced tetraquark [1].

- **Flavor-dependent hierarchy stability:** the extended charm-strange analysis reveals a robust compact-direct dominance, in contrast to the greater sensitivity of the bottom-strange production hierarchy to the hadronic normalization of the scalar-diquark mechanism [1,2].

- **Progressive spectroscopic coverage:** the inclusion of the $X(4500)$ and $X(4700)$ resonances further enlarges the scalar charm-strange sector of the TQHL2.0 family [2].

## Phenomenological applications

The TQHL2.0 FFs are intended for precision phenomenological investigations of hidden-heavy tetraquark production at current and future colliders.

Their formulation within the collinear leading-power fragmentation formalism enables applications beyond high-energy hybrid factorization, including:

- Single-inclusive tetraquark production in hadronic collisions.
- Associated production with jets, heavy-flavor tags, and electroweak bosons.
- Exotic-hadron fragmentation inside jets.
- Higher-order collinear calculations and prospective parton-shower implementations.
- Electron-positron annihilation.
- Semi-inclusive lepton-hadron scattering at the Electron-Ion Collider.

The TQHL2.0 project aims to provide a systematically improvable interface between exotic-hadron spectroscopy, microscopic formation mechanisms, and precision collider phenomenology.

## References

**Please acknowledge the appropriate references when using these FF sets.**

For applications involving the original TQHL2.0 grids, please cite Ref. [1].

For applications involving the extended charm-strange grids for $X(4500)$ and $X(4700)$, please cite both Refs. [1,2].

### References for DGLAP-evolved FFs

[1]&nbsp;&nbsp;F.G. Celiberto, "Multimodal Fragmentation of Hidden-Heavy Scalar Tetraquarks with HF-NRevo", Annalen der Physik 538 (2026) 10, e70319 [DOI: [10.1002/andp.70319](https://doi.org/10.1002/andp.70319)].

[2]&nbsp;&nbsp;"Charm-Strange Tetraquarks at Colliders: Multimodal Fragmentation into $X(4500)$ and $X(4700)$".

[3]&nbsp;&nbsp;F.G. Celiberto and G. Gatto, "Bottomoniumlike states in proton collisions: Fragmentation and resummation", Phys. Rev. D 111 (2025) 3, 034037 [arXiv:2412.10549 [hep-ph]].

[4]&nbsp;&nbsp;F.G. Celiberto and A. Papa, "A high-energy QCD portal to exotic matter: Heavy-light tetraquarks at the HL-LHC", Phys. Lett. B 848 (2024) 138406 [arXiv:2308.00809 [hep-ph]].

[5]&nbsp;&nbsp;F.G. Celiberto, "Exotic Tetraquarks at the HL-LHC with JETHAD: A High-Energy Viewpoint", Symmetry 16 (2024) 5, 550 [arXiv:2403.15639 [hep-ph]].

### References for initial-scale inputs

[6]&nbsp;&nbsp;M. Suzuki, Phys. Rev. D 33 (1986) 676.

[7]&nbsp;&nbsp;S.M. Moosavi Nejad and N. Amiri, "Ground state heavy tetraquark production in heavy quark fragmentation", Phys. Rev. D 105 (2022) 3, 034001 [arXiv:2110.15251 [hep-ph]].

[8]&nbsp;&nbsp;S.M. Moosavi Nejad, "Heavy tetraquark production in high energy colliders through the fragmentation mechanism in a diquark model", Phys. Rev. D 112 (2025) 5, 056020.

### References for HF-NRevo

[9]&nbsp;&nbsp;F.G. Celiberto and F. Lonigro, "Pseudoscalar heavy-quarkonium hadroproduction from nonrelativistic fragmentation at NLL/NLO+", Phys. Rev. D 112 (2025) 11, 114040 [arXiv:2510.10593 [hep-ph]].

[10]&nbsp;&nbsp;F.G. Celiberto, "Towards Quarkonium Fragmentation from NRQCD in a Variable-Flavor Number Scheme", Moriond QCD 2024 [arXiv:2405.08221 [hep-ph]].
