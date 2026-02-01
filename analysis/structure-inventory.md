# RBX-1 Structure Inventory

All structures downloaded to `structures/`

## Summary Table

| PDB | Resolution | Method | RBX1 Chain | Complex Partners | Notes |
|-----|------------|--------|------------|------------------|-------|
| **2LGV** | NMR | NMR | A | **NONE (apo)** | ⭐ Only apo RBX1! |
| 3DPL | 2.60 Å | X-ray | R | CUL5 | Best resolution |
| 1LDJ | 3.00 Å | X-ray | B | CUL1 | SCF complex |
| 3DQV | 3.00 Å | X-ray | R,Y | CUL5, NEDD8 | Neddylated |
| 4F52 | 3.00 Å | X-ray | B,D | CUL1, Glomulin | Inhibitor complex |
| 1LDK | 3.10 Å | X-ray | C | CUL1, SKP1, SKP2 | Full SCF |
| 1U6G | 3.10 Å | X-ray | B | CUL1, CAND1 | CAND1 inhibited |
| 2HYE | 3.10 Å | X-ray | D | CUL4A, DDB1, SV5-V | CRL4 complex |
| 4P5O | 3.11 Å | X-ray | B,D | CUL1, DCN1, UBC12, NEDD8 | E2~NEDD8 transfer |
| 3RTR | 3.21 Å | X-ray | B,D,F,H | CUL1 | E3-substrate |

## Key Observations

### 1. Apo Structure (2LGV)
- **Only structure of RBX1 alone**
- NMR ensemble (20 models)
- Shows intrinsic flexibility
- **Critical for understanding unbound state**

### 2. Cullin Complexes
Most structures show RBX1 bound to cullins:
- CUL1: 1LDJ, 1LDK, 1U6G, 3RTR, 4F52, 4P5O
- CUL4A: 2HYE
- CUL5: 3DPL, 3DQV

### 3. Functional States
- **Apo:** 2LGV
- **Cullin-bound:** 1LDJ, 3DPL
- **Neddylated (active):** 3DQV, 4P5O
- **CAND1-inhibited:** 1U6G
- **With substrate adaptor:** 1LDK (SKP1/SKP2), 2HYE (DDB1)
- **With E2:** 4P5O (UBC12)
- **With inhibitor:** 4F52 (Glomulin)

### 4. Interface Coverage
| Interface | Structures |
|-----------|------------|
| RBX1-Cullin | All except 2LGV |
| RBX1-E2 | 4P5O |
| RBX1-NEDD8 | 3DQV, 4P5O |
| RBX1-Glomulin | 4F52 |

---

## Epitope Analysis

### Cullin Interface (C-terminus of RING)
- Extensive, buried interface
- Present in almost all structures
- Well-defined pocket

### E2 Interface (RING domain surface)
- Visible in 4P5O (UBC12)
- Typical RING-E2 interaction
- Conserved across RING domains → **specificity risk**

### Glomulin Interface (4F52)
- Glomulin is a natural RBX1 inhibitor!
- Binds RING domain, blocks E2 recruitment
- **Could inform binder design**

### N-terminal IDR (residues 1-39)
- Disordered in most structures
- Often not modeled
- **Unique to RBX1 — potential specific epitope**

---

## Recommended Analysis Pipeline

1. **Extract RBX1 chains** from each complex
2. **Align all RBX1 structures** (RING domain only, residues 40-108)
3. **Assess conformational diversity** — RMSD matrix
4. **Map binding interfaces** — identify surface residues involved
5. **Identify "free" surfaces** — not involved in known interfaces
6. **Compare to RBX2** — find RBX1-specific residues

---

## Priority Structures

1. **2LGV** — Apo NMR ensemble, shows flexibility
2. **3DPL** — Best resolution X-ray
3. **4P5O** — Shows E2 interface
4. **4F52** — Shows Glomulin inhibitor binding

---

*Generated: 2026-01-31*
