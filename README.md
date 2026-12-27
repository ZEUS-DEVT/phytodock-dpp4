# PhytoDock-DPP4

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ZEUS-DEVT/phytodock-dpp4/blob/main/PhytoDock_DPP4.ipynb)

A small, beginner-friendly computer-aided drug design (CADD) pipeline that screens plant compounds against **DPP-4**, a validated drug target in type 2 diabetes, and ranks them using docking, drug-likeness rules and a paper retraction check.

## What makes it different

- **Built-in control.** An approved DPP-4 drug (sitagliptin) is docked the same way as every plant compound, so each score has a reference point instead of floating alone.
- **Docking plus drug-likeness in one table.** A compound only makes the shortlist if it binds well *and* passes oral-absorption rules.
- **Plain-language results.** The notebook explains each result in words, so the output is readable by non-specialists.
- **Literature check.** Optional Crossref lookup flags retracted papers behind your compound choices.
- **Runs free in the browser** on Google Colab. No installation, no GPU.

## Workflow

```
Target (RCSB PDB) + compounds (PubChem)
        -> ligand and receptor preparation (RDKit, Meeko, Open Babel)
        -> docking (AutoDock Vina, parallel jobs)
        -> drug-likeness screen (Lipinski, QED, solubility estimate, structural alerts)
        -> shortlist against the control drug
        -> paper retraction check (Crossref)
```

## How to run

1. Click the **Open in Colab** badge above.
2. Run the first cell, then choose **Runtime > Restart session**.
3. Run the remaining cells in order (about 10 to 20 minutes).
4. To test your own compounds, edit `PLANT_COMPOUNDS` or `OWN_SMILES` in the settings cell.

## Methods

| Step | Tool |
|---|---|
| Structures and names | RCSB PDB, PubChem |
| 3D ligand building | RDKit (ETKDG embedding, MMFF optimization), Meeko |
| Receptor preparation | Open Babel (hydrogens at pH 7.4, charges) |
| Docking | AutoDock Vina, box centred on the co-crystallised ligand, fixed random seed |
| Drug-likeness | RDKit descriptors, Lipinski rule of five, QED, ESOL solubility estimate, PAINS and Brenk alerts |
| Literature check | Crossref API |
## Results

Target: DPP-4 (PDB 1X70). Control: sitagliptin, an approved DPP-4 inhibitor. More negative docking scores mean stronger predicted binding. "Difference" is the compound's score minus the control's score.

| Compound | Docking (kcal/mol) | Difference from control | QED | Lipinski violations | Verdict |
|---|---|---|---|---|---|
| sitagliptin (control) | -9.10 | | 0.62 | 0 | control |
| berberine | -8.22 | +0.88 | 0.67 | 0 | Shortlist: close to control, drug-like |
| naringenin | -8.16 | +0.94 | 0.74 | 0 | Shortlist: close to control, drug-like |
| kaempferol | -8.15 | +0.95 | 0.55 | 0 | Shortlist: close to control, drug-like |
| quercetin | -8.14 | +0.96 | 0.43 | 0 | Shortlist: close to control, drug-like |
| chlorogenic acid | -8.08 | +1.02 | 0.23 | 1 | Weaker than control |
| apigenin | -7.97 | +1.13 | 0.63 | 0 | Weaker than control |
| luteolin | -7.89 | +1.21 | 0.51 | 0 | Weaker than control |
| curcumin | -7.69 | +1.41 | 0.55 | 0 | Weaker than control |

Full data: [`phytodock_results.csv`](phytodock_results.csv)

**Main finding:** None of the eight plant compounds matched the control drug sitagliptin (-9.10 kcal/mol). Four compounds (berberine, naringenin, kaempferol and quercetin) came within 1 kcal/mol of it while passing Lipinski's rules, making them the most reasonable candidates for follow-up. These are computational predictions and need experimental testing.

**Observations**

- The top four are separated by only 0.08 kcal/mol, which is far smaller than the typical error of docking scores. They should be treated as a group, not ranked against each other.
- Naringenin had the best overall profile among the shortlisted compounds: the highest drug-likeness (QED 0.74) and no structural warning flags.
- Berberine docked best but carries a permanently charged nitrogen, which is flagged and may limit absorption.
- Quercetin and kaempferol have many hydroxyl groups and high polarity (TPSA 131 and 111), so oral absorption may be a concern.
- Chlorogenic acid scored close to the shortlist but is very polar (logP -0.65, TPSA 164.8) and has the lowest drug-likeness (QED 0.23).

## Roadmap

- Re-docking validation with RMSD
- Add more targets (for example alpha-amylase, alpha-glucosidase)
- 3D pose images and interaction maps
- Molecular dynamics for the top hits

## Tools and references

- Trott O, Olson AJ. AutoDock Vina. *J Comput Chem* 2010;31:455-461.
- Eberhardt J, et al. AutoDock Vina 1.2.0. *J Chem Inf Model* 2021;61:3891-3898.
- Lipinski CA, et al. *Adv Drug Deliv Rev* 2001;46:3-26.
- Bickerton GR, et al. Quantifying the chemical beauty of drugs (QED). *Nat Chem* 2012;4:90-98.
- RDKit, Meeko, Open Babel, PubChem, RCSB PDB, Crossref.

## Author

Abdulmuhaimin Ahmad-Otaru, Doctor of Pharmacy student, University of Abuja.
[LinkedIn](https://www.linkedin.com/in/abdulmuhaimin-ahmad-otaru-3a157b404)

## License

MIT. See `LICENSE`.
