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

> Fill this table in with your own run (copy from `phytodock_results.csv`) and add a screenshot.

| Compound | Docking score (kcal/mol) | Lipinski violations | Verdict |
|---|---|---|---|
| sitagliptin (control) | | | control |
| | | | |

**Main finding:** _write one or two sentences about which compounds looked promising and why._

## Limitations

- Docking scores are approximate and rank ideas. They do not prove biological activity.
- The control gives a reference, but the docking protocol has not yet been validated by re-docking the crystal ligand and measuring RMSD.
- Drug-likeness rules are guides, and many natural products break them.
- No molecular dynamics, ADMET modelling or laboratory data are included.
- Hits need experimental testing.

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
