# Structure Files

## Directory Layout

```
structures/
├── complexes/          # Full PDB files as downloaded from RCSB
│   ├── 1LDJ.pdb
│   ├── 1LDK.pdb
│   ├── 1U6G.pdb
│   ├── 2HYE.pdb
│   ├── 2LGV.pdb        # Apo NMR structure
│   ├── 3DPL.pdb
│   ├── 3DQV.pdb
│   ├── 3RTR.pdb
│   ├── 4F52.pdb        # Glomulin complex
│   ├── 4P5O.pdb
│   └── glomulin_E.pdb  # Extracted glomulin chain
├── rbx1_only/          # Extracted RBX1 chains (for alignment, design input)
│   ├── 1LDJ_B.pdb
│   ├── 1LDK_C.pdb
│   ├── 1U6G_B.pdb
│   ├── 2HYE_D.pdb
│   ├── 2LGV_A.pdb
│   ├── 3DPL_R.pdb
│   ├── 3DQV_R.pdb
│   ├── 3RTR_B.pdb
│   ├── 4F52_B.pdb
│   └── 4P5O_B.pdb
├── hotspots_glomulin_full.txt   # All glomulin interface residues
└── hotspots_glomulin_key.txt    # Key anchor hotspots for RFdiffusion
```

## Hotspot Files

For RFdiffusion and similar tools:

**hotspots_glomulin_key.txt** — High-confidence anchor points:
```
B33,B35,B44,B46,B87,B91
```

**hotspots_glomulin_full.txt** — Extended interface:
```
B33,B35,B39,B43,B44,B45,B46,B47,B48,B54,B55,B56,B57,B58,B59,B60,B83,B84,B85,B87,B88,B89,B90,B91,B94,B95,B96,B97,B98
```

## Chain IDs by Structure

| PDB | RBX1 Chain | Cullin | Other |
|-----|------------|--------|-------|
| 1LDJ | B | A (CUL1) | — |
| 1LDK | C | B (CUL1) | A (SKP1), D (SKP2) |
| 1U6G | B | A (CUL1) | C (CAND1) |
| 2HYE | D | A (CUL4A) | B (DDB1), C (SV5-V) |
| 2LGV | A | — | — (apo) |
| 3DPL | R | A (CUL5) | — |
| 3DQV | R | A (CUL5) | N (NEDD8) |
| 3RTR | B,D,F,H | A,C,E,G (CUL1) | — |
| 4F52 | B,D | A,C (CUL1) | E,F (Glomulin) |
| 4P5O | B,D | A,C (CUL1) | E,F (DCN1), G,H (UBC12), I,J (NEDD8) |

## Download Source

All structures from [RCSB PDB](https://www.rcsb.org/).

Bulk download command:
```bash
for pdb in 1LDJ 1LDK 1U6G 2HYE 2LGV 3DPL 3DQV 3RTR 4F52 4P5O; do
  wget -q "https://files.rcsb.org/download/${pdb}.pdb" -O ${pdb}.pdb
done
```
