# MILO PROJECT
## Mathematical Research on 3×3 Magic Squares of Perfect Squares

**Independent Mathematical Research**

**Researcher:** Guillermo Antonio Rojas Aviles  
**Location:** Honda, Tolima, Colombia  
**Official Website:** https://cuadradosmagicos3x3.com  
**ORCID:** https://orcid.org/0009-0006-4857-2093

---

## 1. About the MILO Project

The MILO Project is an independent mathematical research initiative focused on the study of 3×3 magic squares whose entries are distinct perfect squares.

Its central objective is to investigate the mathematical structures, algebraic conditions and number-theoretic constraints associated with configurations containing 7, 8 and 9 distinct perfect squares.

The general 9/9 problem constitutes the principal long-term research objective.

The investigation combines algebraic number theory, Diophantine equations, modular arithmetic, Gaussian integers, elliptic curves, descent methods and formal mathematical verification.

## 2. Research Development and Progress

MILO is an extensive, continuously developing research program.

As of December 22, 2026, its accumulated research records include:

- **3,476 numbered theorems** in the Master Index.
- **532 certified Lean 4 modules.**
- Formal closure of Levels 1 and 2.
- Extensive formal and algebraic developments in Level 3.
- Continuing investigation of the remaining cases and the general 9/9 problem.

These figures describe different aspects of the research inventory and should not be interpreted as an equivalent number of independent publications or individually formalized theorems.

## 3. A Gradual and Structured Publication Strategy

Although the research has accumulated a substantial body of mathematical results, its public release is being carried out progressively.

This is a deliberate editorial and scientific decision.

The project does not publish its entire accumulated research inventory simultaneously. Instead, results are organized into individual theorem publications and carefully prepared research packages.

Each release undergoes a documentation and verification process that may include:

- Consolidation of the mathematical statement and proof.
- Organization of the corresponding Lean 4 source files.
- Compilation and formal verification using Lean 4 and Mathlib.
- Review of dependencies and standard axioms.
- Preparation of independent technical documentation.
- Preparation of the corresponding scientific article.
- Assignment and verification of publication identifiers and references.

This process requires time and is intentionally separated from the continuous development of the underlying research.

**Consequently, the number of publicly available repositories at any given moment does not represent the full extent of the research already completed.**

The public repositories constitute a progressively released portion of a much larger, continuously documented research program.

New results will be made available in successive releases as their respective documentation, verification and publication packages are completed.

## 4. Research Structure

The investigation is organized into three principal levels:

| Level | Mathematical structure | Status |
|---|---|---|
| N1 | Centers involving one distinct prime factor | Formally closed |
| N2 | Centers involving two distinct prime factors | Formally closed |
| N3 | Centers involving three distinct prime factors | Partially closed; ongoing research |

The global closure of N3 remains under investigation.

The general 9/9 problem for configurations involving four or more distinct prime factors also remains open.



## Research Architecture — MILO

```mermaid
flowchart TD
    A["MILO PROJECT<br/>3×3 Magic Squares of Squares"]

    A --> N1["N1 — One distinct prime factor"]
    A --> N2["N2 — Two distinct prime factors"]
    A --> N3["N3 — Three distinct prime factors"]

    N1 --> C1["Formally closed"]
    N2 --> C2["Formally closed"]
    N3 --> C3["Ongoing research"]

    C1 --> G["General 9/9 Research Problem"]
    C2 --> G
    C3 --> G

    G --> O["Open Research Frontier"]

    A --> V["Formal Verification"]
    V --> L["Lean 4 + Mathlib"]
    V --> P["Python + SymPy"]
```



## 5. Mathematical Methods

The research incorporates several mathematical disciplines:

- Algebraic number theory.
- Diophantine analysis.
- Gaussian integers.
- Modular congruences and obstructions.
- 2-adic and 3-adic valuations.
- Infinite descent.
- Elliptic curves and algebraic geometry.
- Algebraic reductions and factorization.
- Exact symbolic computation using Python and SymPy.
- Formal theorem proving using Lean 4 and Mathlib.

## 6. Formal Verification and Reproducibility

An essential component of MILO is the formal verification of mathematical results.

The certified developments use Lean 4.36.0 and Mathlib, supported by compilation records, verification logs and explicit axiom audits.

The project maintains a distinction between:

1. Formally proved and compiled mathematical results.
2. Lean developments awaiting complete verification.
3. Exact symbolic and numerical computations.
4. Necessary conditions and partial mathematical closures.
5. Open research problems.

Computational verification is used as supporting evidence and does not replace formal mathematical proof.

## 7. Individual Theorem Repositories

Each published theorem is assigned its own repository whenever it constitutes an independent publication unit.

This structure facilitates:

- Independent examination.
- Reproducibility.
- Source-code access.
- Formal proof verification.
- Academic citation.
- Long-term preservation.

The gradual publication strategy allows each result to be presented with its corresponding mathematical and technical documentation.

**GitHub Repository Collection:**

https://github.com/ojco142857-code?tab=repositories

## 8. Official Research Catalogue

The official project website provides access to the research catalogue, project developments and researcher information.

**MILO Project — Official Website:**

https://cuadradosmagicos3x3.com

## 9. Researcher

**Guillermo Antonio Rojas Aviles**

Independent Researcher  
Honda, Tolima, Colombia

ORCID: https://orcid.org/0009-0006-4857-2093

---

## 10. Current Research Frontier

The principal research objective remains the investigation of the general 9/9 configuration.

The work continues through algebraic reductions, structural classifications, prime-factor analysis, modular obstructions, descent methods and formal verification.

The research will continue to be released progressively, preserving the independence, traceability and reproducibility of each published result.

**MILO is an ongoing research project. Its public publication sequence represents a gradual release of a substantially larger accumulated body of mathematical work.**


## 11. Mathematical Structure of the Publication Sequence

The publication sequence of the MILO Project follows a mathematical structure based on primitive 3×3 magic squares.

The identification numbers of theorems are deliberately arranged into groups of nine, forming primitive magic-square matrices in which all rows, columns and main diagonals have the same sum.

Therefore, the apparent numerical discontinuity between successive publications is intentional. Each group of theorem identifiers belongs to a specific mathematical arrangement.

This publication methodology is an integral part of the MILO Project.

The following example illustrates this structure:

<table>
<tbody>
<tr><td>1366</td><td>1</td><td>976</td></tr>
<tr><td>391</td><td>781</td><td>1171</td></tr>
<tr><td>586</td><td>1561</td><td>196</td></tr>
</tbody>
</table>

Magic constant: 2343.

The publication order is thus governed by a primitive magic-square structure rather than conventional numerical sequencing.

*Research status: December 22, 2026.*
