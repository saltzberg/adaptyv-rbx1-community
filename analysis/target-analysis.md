# RBX-1 Target Analysis

## Basic Info
- **UniProt:** P62877
- **Also known as:** ROC1, RNF75
- **Length:** 108 AA
- **Function:** E3 ubiquitin ligase component of SCF complex

## Sequence
```
MAAAMDVDTPSGTNSGAGKKRFEVKKWNAVALWAWDIVVDNCAICRNHIMDLCIECQANQASATSEECTVAWGVCNHAFHFHCISRWLKTRQVCPLDNREWEFQKYGH
```

## Domain Architecture
- **1-39:** N-terminal intrinsically disordered region (IDR)
- **40-108:** RING-H2 finger domain
  - Cross-brace Zn coordination (3 zinc ions)
  - Canonical RING-H2 pattern

## Available Structures
| PDB | Description | Resolution | Notes |
|-----|-------------|------------|-------|
| 1LDJ | | | |
| 1LDK | | | |
| 1U6G | | | |
| 2HYE | | | |
| 2LGV | | | NMR? |
| 3DPL | | | |
| 3DQV | | | |
| 3RTR | | | |
| 4F52 | | | |
| 4P5O | | | |

**TODO:** Annotate each structure with binding partners, conformations

---

## Known Binding Partners

### 1. Cullins (CUL1, CUL2, CUL3, CUL4A, CUL4B, CUL5, CUL7)
- RBX1 binds C-terminus of cullins
- Forms the catalytic core of CRL (Cullin-RING Ligase) complexes
- **Interface:** Well-characterized, multiple structures

### 2. E2 Ubiquitin-Conjugating Enzymes
- UBE2D family (UbcH5)
- UBE2R family
- **Interface:** RING domain recruits E2~Ub

### 3. NEDD8 Machinery
- UBE2M (UBC12) - NEDD8 E2
- NEDD8 modification of cullins activates CRL
- **Interface:** RING domain involved

### 4. Other
- DCUN1D proteins
- CAND1 (when cullin is deneddylated)

---

## Potential Epitopes to Target

### Option A: Cullin Interface
- **Pros:** Well-defined, could disrupt CRL assembly
- **Cons:** Deep pocket, may be hard to access

### Option B: E2 Interface  
- **Pros:** Would block ubiquitin transfer
- **Cons:** Conserved across RING domains → specificity risk

### Option C: IDR Region (1-39)
- **Pros:** Unique to RBX1, flexible
- **Cons:** Disordered = hard to design against, may not express well as binder target

### Option D: RING Domain Surface (non-interface)
- **Pros:** Structured, accessible
- **Cons:** May not have functional effect

### Option E: Zinc-proximal regions
- **Pros:** Rigid scaffold
- **Cons:** Highly conserved with other RING domains

---

## Specificity Concerns

**RING domains are highly conserved!**

Related human RING proteins:
- RBX2/ROC2/RNF7 — most similar, also in CRL complexes
- MDM2, BRCA1, XIAP, cIAPs — RING E3 ligases
- Many others

**Critical question:** How to design a binder specific to RBX1 vs other RING domains?

**Strategies:**
1. Target non-RING portions (N-terminal IDR?)
2. Target RBX1-specific surface residues
3. Accept some cross-reactivity (may not matter for competition)

---

## Human Variants (TODO)

Check gnomAD/ClinVar for:
- Common polymorphisms
- Pathogenic variants
- Surface residue variation

---

## Conservation Analysis (TODO)

- Align RBX1 orthologs across species
- Identify conserved vs variable surface residues
- Align against other human RING domains

---

## Structural Ensemble Strategy

1. Collect all 10 PDB structures
2. Align and assess conformational diversity
3. Run AlphaFold2 with varied MSA depth
4. Consider MD for IDR sampling
5. Identify consensus binding surfaces

---

## Key Literature (TODO)

- [ ] Original RBX1/ROC1 papers
- [ ] CRL complex structures
- [ ] RING-E2 mechanism papers
- [ ] Any attempted RBX1 inhibitors/binders?

---

*Last updated: 2026-01-31*
