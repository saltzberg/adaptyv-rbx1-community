# RBX1 Epitope Summary for Binder Design

## Full Protein Map

```
Position:  1         2         3         4         5         6         7         8         9        10
           0123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678
Sequence:  MAAAMDVDTPSGTNSGAGKKRFEVKKWNAVALWAWDIVVDNCAICRNHIMDLCIECQANQASATSEECTVAWGVCNHAFHFHCISRWLKTRQVCPLDNREWEFQKYGH

Region:    |<------- N-terminal IDR ------->|<---------- RING Domain (40-108) ---------------------------------------->|
                                            |<-Zn1->|       |<-Zn2->|                   |<-Zn3->|

Cullin:    [===CULLIN INTERFACE===]
           20-36

Glomulin:                          [GLM][   ][GLOM][      GLOMULIN      ]                [  GLO  ][   GLOMULIN   ]
                                   33-39 43-48 54-60                                      83-91    94-98

E2:                                      [  E2 INTERFACE  ]   [E2]                       [E2 INTERFACE]
                                         44-56               73-77                        87-91

Free:                                                          [  FREE SURFACE  ]           [FREE]    [C-TERM]
                                                               61-72, 78-82                 92-93      99-108
```

## Epitope Options Ranked

### 🥇 OPTION 1: Glomulin Epitope (Recommended)
**Target:** E2-blocking surface (residues 33-39, 43-60, 83-98)
| Metric | Assessment |
|--------|------------|
| Validated | ✅ Glomulin binds here with high affinity |
| Accessible | ✅ Large, solvent-exposed surface |
| Structured | ✅ Stable RING fold + N-term helix |
| Specificity | ⚠️ Overlaps E2 interface (conserved) |
| RBX1-unique | ⚠️ Mixed - W33-W35 is different from RBX2 |

**Hotspots:** W33, W35, I44, R46, W87, R91

---

### 🥈 OPTION 2: N-terminal Helix Anchor (High Specificity)
**Target:** Residues 33-39 (WAWDIVV)
| Metric | Assessment |
|--------|------------|
| Validated | ✅ Part of Glomulin interface |
| Accessible | ✅ Exposed helix |
| Structured | ✅ α-helix |
| Specificity | ✅ Different from RBX2 (MWSWD...) |
| RBX1-unique | ✅ Sequence divergent |

**Strategy:** Use W33-W35 as anchor, extend into RING

---

### 🥉 OPTION 3: C-terminal Tail (Untested)
**Target:** Residues 99-108 (REWEFQKYGH)
| Metric | Assessment |
|--------|------------|
| Validated | ❌ No known binders |
| Accessible | ⚠️ May be flexible |
| Structured | ⚠️ Partially ordered |
| Specificity | ✅ Very different from RBX2 (QDWVVQRIGK) |
| RBX1-unique | ✅ Unique sequence |

**Risk:** May be disordered, but could be a differentiation play

---

### OPTION 4: Back of RING (Novel)
**Target:** Residues 61-82 (opposite E2 face)
| Metric | Assessment |
|--------|------------|
| Validated | ❌ No known binders |
| Accessible | ⚠️ Smaller surface |
| Structured | ✅ Part of RING fold |
| Specificity | ⚠️ Near Zn sites |
| RBX1-unique | ⚠️ Mixed conservation |

**Risk:** Unproven epitope, but differentiated approach

---

## Competition Strategy Recommendation

### Primary Approach (70% of designs)
**Target Glomulin epitope** using:
- RFdiffusion with hotspots: B33, B35, B44, B46, B87, B91
- BindCraft targeting E2-blocking surface
- EvoBind for peptide variants

### Secondary Approach (20% of designs)
**Target N-terminal helix anchor** (W33-W39):
- Focus on RBX1-specific residues
- Smaller, more specific epitope
- May achieve better RBX1 selectivity

### Moonshot Approach (10% of designs)
**Target C-terminus or back surface:**
- Novel epitopes, unproven
- High risk, potentially high differentiation
- If others all target Glomulin epitope, this is different

---

## Files Generated

```
structures/
├── 4F52.pdb                    # Full Glomulin-RBX1-CUL1 complex
├── rbx1_only/4F52_B.pdb        # RBX1 chain only
├── glomulin_E.pdb              # Glomulin chain
├── hotspots_glomulin_full.txt  # All interface residues
└── hotspots_glomulin_key.txt   # Key anchor points
```

---

*Analysis complete: 2026-01-31*
