# Glomulin-RBX1 Interface Analysis (4F52)

## Key Paper
Tron et al. (2012) Mol Cell. "Structure of a Glomulin-RBX1-CUL1 complex: inhibition of a RING E3 ligase through masking of its E2-binding surface"
- PMC3477590

## Critical Findings

### 1. Mechanism of Inhibition
- **Glomulin masks the E2-binding surface of RBX1**
- Prevents CDC34 (E2) from accessing RBX1
- Inhibits SCF-mediated polyubiquitination
- Natural CRL regulator

### 2. Binding Affinity
- **Stoichiometric binding** to RBX1-containing complexes
- High affinity interaction
- Buries **~880 Å²** on RBX1's RING domain
- Buries ~825 Å² from Glomulin

### 3. **SELECTIVITY: RBX1 > RBX2!**
- Glomulin binds RBX1 but NOT RBX2
- Paper explains molecular basis for selectivity
- **This proves RBX1-specific binding IS achievable**

---

## Interface Mapping

### RBX1 Residues in Interface (30 residues)

**N-terminal region (7 residues):**
```
33-WAWDIVV-39
```
This is the junction between IDR and RING domain — structured helix.

**RING domain - Region 1 (14 residues):**
```
43-AICRNHI-48  (Zn1 coordination loop)
54-IECQANQ-60  (Between Zn1 and Zn2)
```

**RING domain - Region 2 (9 residues):**
```
83-C...R W...T R-91  (scattered)
94-CPLDN-98         (C-terminal loop)
```

### Sequence Annotation
```
         1         2         3         4         5
12345678901234567890123456789012345678901234567890
MAAAMDVDTPSGTNSGAGKKRFEVKKWNAVALWAWDIVVDNCAICRNHIM
                              |||||||  ||||||     
                              GLOMULIN INTERFACE
         5         6         7         8         9         10
12345678901234567890123456789012345678901234567890123456789012345678
DLCIECQANQASATSEECTVAWGVCNHAFHFHCISRWLKTRQVCPLDNREWEFQKYGH
   |||||||                        |  ||  |  |||||         
   GLOMULIN                       GLOMULIN INTERFACE
```

---

## Interface Character

### Surface Properties (RBX1 side)
| Property | Residues | Notes |
|----------|----------|-------|
| Hydrophobic | W33, A34, W35, I37, V38, V39, A43, I44, I54 | Forms hydrophobic core |
| Charged | D36, R46, E55, Q57, Q60, R86, R91, D97, N98 | Salt bridges/H-bonds |
| Polar | N47, H48, C45, C56, C83, C94 | Mixed character |

### Buried Zn-coordinating residues
- C45 (Zn1), C56 (Zn1) — **These are in the interface!**
- Glomulin contacts the zinc coordination sphere

### Critical Contacts (from structure)
1. **W33-W35 motif** — Hydrophobic pocket on Glomulin
2. **R46** — Salt bridge with Glomulin Asp
3. **Q57-Q60** — H-bond network
4. **W87** — Aromatic stacking
5. **R91** — E2-interface residue, blocked by Glomulin

---

## Overlap with E2 Interface

**The Glomulin interface OVERLAPS with E2 binding!**

| E2-important residue | In Glomulin interface? |
|---------------------|------------------------|
| C53 | No |
| C56 | **YES** |
| C75 | No |
| C77 | No |
| R91 | **YES** |

Glomulin inhibits by **competitive occlusion** of the E2 binding site.

---

## Implications for Binder Design

### What Glomulin Teaches Us

1. **RBX1-specific binding IS possible** — Glomulin achieves it naturally
2. **The E2 interface is a druggable site** — Large, accessible
3. **W33-W35 helix is key** — Structured, hydrophobic anchor
4. **~900 Å² interface is required** — Need substantial binding surface

### Design Strategy Options

**Option A: Mimic Glomulin binding mode**
- Target same epitope (E2-blocking surface)
- Advantage: Proven bindable, high affinity
- Disadvantage: 
  - Glomulin is huge (594 aa HEAT repeat protein)
  - De novo binders need to achieve same coverage with smaller scaffold
  - May cross-react with other RING domains

**Option B: Target unique features Glomulin exploits**
- Focus on W33-W35 helix (N-term/RING junction)
- This region differs between RBX1 and RBX2
- More compact potential epitope

**Option C: Target non-E2 surface**
- Avoid the conserved E2 interface entirely
- Less proven, but potentially more specific

### Key Residues for RBX1 Specificity (vs RBX2)

From our earlier analysis, RBX1-specific positions include:
- **33-39 (WAWDIVV)** — Different in RBX2 (MWSWD...)
- **47-48 (NH)** — Different in RBX2 (IC)
- **91 (R)** — Different in RBX2 (Q)

**Glomulin exploits exactly these differences!**

---

## Competition Strategy

For the competition, the Glomulin interface is a **validated target**:
- Known to support high-affinity binding
- Blocks a functional surface (E2 recruitment)
- Has structural template for what the interface looks like

**However:**
- De novo binders ≠ motif scaffolding (rules prohibit)
- Can't use Glomulin residues directly
- Must generate novel sequences that achieve similar coverage

**Approach:**
1. Use Glomulin-RBX1 structure to identify target epitope
2. Generate de novo scaffolds (RFdiffusion, hallucination)
3. Bias toward W33-W35 helix as anchor point
4. Filter for interface overlap with Glomulin epitope

---

*Analysis date: 2026-01-31*
