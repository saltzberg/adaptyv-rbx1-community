# Adaptyv RBX1 Binder Competition — Community Resource

Community-curated resources for the [Adaptyv Bio RBX1 binder competition](https://www.adaptyvbio.com/competitions).

**Goal:** Share structural data, binding site analysis, and learnings to help everyone design better binders.

## Target: RBX1 (ROC1)

| Property | Value |
|----------|-------|
| UniProt | [P62877](https://www.uniprot.org/uniprotkb/P62877) |
| Length | 108 AA |
| Function | E3 ubiquitin ligase (SCF/CRL complexes) |
| Structure | RING-H2 domain (40-108) + N-terminal IDR (1-39) |

### Sequence
```
MAAAMDVDTPSGTNSGAGKKRFEVKKWNAVALWAWDIVVDNCAICRNHIMDLCIECQANQASATSEECTVAWGVCNHAFHFHCISRWLKTRQVCPLDNREWEFQKYGH
```

## Repository Structure

```
├── structures/
│   ├── complexes/          # Full PDB files with binding partners
│   ├── rbx1_only/          # Extracted RBX1 chains
│   ├── hotspots_*.txt      # Binding hotspot residues
│   └── README.md           # Structure inventory
├── analysis/
│   ├── epitope-summary.md  # Binding site analysis
│   ├── structure-inventory.md
│   └── target-analysis.md
└── references/
    └── key-papers.md
```

## Key Structures

| PDB | Resolution | Partners | Notes |
|-----|------------|----------|-------|
| **2LGV** | NMR | **None (apo)** | ⭐ Only apo RBX1 structure |
| **3DPL** | 2.60 Å | CUL5 | Best resolution X-ray |
| **4F52** | 3.00 Å | CUL1, **Glomulin** | Natural inhibitor complex |
| **4P5O** | 3.11 Å | CUL1, E2 | E2 interface visible |
| 1LDJ | 3.00 Å | CUL1 | SCF complex |
| 1LDK | 3.10 Å | CUL1, SKP1, SKP2 | Full SCF |
| 1U6G | 3.10 Å | CUL1, CAND1 | CAND1-inhibited state |
| 2HYE | 3.10 Å | CUL4A, DDB1 | CRL4 complex |
| 3DQV | 3.00 Å | CUL5, NEDD8 | Neddylated state |
| 3RTR | 3.21 Å | CUL1 | E3-substrate complex |

## Binding Epitopes

### Glomulin Epitope (Validated, High Confidence)
Glomulin is a **natural RBX1 inhibitor** — it binds the RING domain and blocks E2 recruitment.

**Key residues:** W33, W35, I44, R46, W87, R91

This is likely where most designs will target. See `analysis/epitope-summary.md` for full analysis.

### N-terminal Helix (RBX1-Specific)
Residues 33-39 (WAWDIVV) differ from RBX2, offering specificity potential.

### C-terminus (Untested)
Residues 99-108 are unique to RBX1. High risk but differentiated.

### Flexible Regions ("Squiggles")
The N-terminal IDR (1-39) is disordered. Consider MD characterization before targeting.

## Bivalent Strategy

Given [recent learnings](https://blog.escalante.bio/winning-the-de-novo-portion-of-the-adaptyv-nipah-binder-competition/) from the Nipah competition, consider:

1. **Engage multiple epitopes** — RING domain + flexible region
2. **Larger scaffolds** that can span surfaces
3. **Let the model choose** — don't over-constrain epitope selection

## Contributing

PRs welcome! Especially:
- Additional structural analysis
- MD characterization of flexible regions
- Binding hotspot validation
- Literature references

## Disclaimer

This is a community resource for educational purposes. Use at your own discretion for competition entries.

---

*Curated by the community. Last updated: 2026-02-01*
