# **Where to Add Figures - Section-by-Section Placement Guide**

***

## **Figure Placement in Your 8-Page Review**

| **Figure** | **Title/Description** | **Section** | **Page Location** | **Purpose** |
|---|---|---|---|---|
| **Figure 1** | Quantum ML Pipeline for Big Data Security | Section 5.3 | Page 3 (right column or bottom) | Show data flow through QML components |
| **Figure 2** | Quantum-AI Convergence Framework (Venn Diagram) | Section 6.1 | Page 4 (top/center) | Visualize integration of quantum, AI, big data, cybersecurity |
| **Figure 3** | Quantum-AI Security Operations Center (QAI-SOC) Architecture | Section 6.2 | Page 4 (right column or bottom) | Layered architecture: ingestion → processing → response |
| **Figure 4** | Scalability Curves: Quantum vs. Classical vs. Hybrid | Section 7.3 | Page 5 (top) | Show performance trends with data volume |

***

## **Detailed Placement Instructions**

### **Figure 1: Quantum ML Pipeline** 
**Location:** Section 5.3 (Quantum Machine Learning for Threat Detection)  
**Page Position:** Bottom-right of page 3 or top of page 4  
**Content:**
```
Data Input (Big Data)
        ↓
[Classical Preprocessing]
        ↓
[Quantum Feature Mapping]
        ↓
[Quantum ML Model (QSVM/QNN)]
        ↓
[Quantum Measurement]
        ↓
[Classical Post-processing]
        ↓
Threat Alert/Classification
```
**Caption:** "Figure 1: Quantum Machine Learning Pipeline for Big Data Threat Detection. Classical data undergoes quantum feature encoding, processed through quantum ML algorithms, and measured to produce security classifications."

---

### **Figure 2: Quantum-AI Convergence Framework**
**Location:** Section 6.1 (Convergence Rationale and Synergies)  
**Page Position:** Center of page 4 (after explaining the convergence need)  
**Content:** Venn diagram with 4 overlapping circles:
- Circle 1: Quantum Computing (Speedup, QKD)
- Circle 2: AI/ML (Adaptivity, Learning)
- Circle 3: Big Data (Scale, Analytics)
- Circle 4: Cybersecurity (Protection, Threats)
- **Center (intersection of all 4):** Quantum-AI-Inspired Cybersecurity in Big Data

**Caption:** "Figure 2: Quantum-AI Convergence Framework. The integration of quantum computing (speedup, QKD), artificial intelligence (adaptivity, real-time learning), big data (petabyte-scale processing), and cybersecurity (threat detection, crypto-resilience) creates a novel security paradigm."

***

### **Figure 3: QAI-SOC Reference Architecture**
**Location:** Section 6.2 (Proposed Framework - Core Contribution)  
**Page Position:** Right column/full width bottom of page 4  
**Content:** Three-layer architecture diagram:

```
┌─────────────────────────────────────────────────────────┐
│  LAYER 1: DATA INGESTION & QUANTUM-SAFE ENCODING        │
│  ├─ Petabyte-scale data streams (finance, healthcare)   │
│  ├─ Post-quantum encryption (PQC: Kyber, Dilithium)     │
│  └─ Quantum-safe data normalization                     │
└────────────────────┬────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────────┐
│  LAYER 2: QUANTUM-AI PROCESSING & THREAT ANALYSIS       │
│  ├─ Quantum feature extraction (QPCA)                   │
│  ├─ Quantum-AI threat detection (QSVM/QNN)             │
│  ├─ AI-driven risk scoring                              │
│  └─ Threat prioritization & classification              │
└────────────────────┬────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────────┐
│  LAYER 3: AUTOMATED RESPONSE & MITIGATION               │
│  ├─ Quantum-AI decision engine                          │
│  ├─ Automated threat remediation                        │
│  ├─ Integration with SIEM/SOAR                          │
│  └─ Quantum-secure audit logging                        │
└─────────────────────────────────────────────────────────┘
```

**Caption:** "Figure 3: Quantum-AI Security Operations Center (QAI-SOC) Reference Architecture. Three integrated layers: (1) quantum-safe data encoding, (2) quantum-AI threat analytics, and (3) automated response with quantum-secure logging."

***

### **Figure 4: Scalability Curves (Quantum vs. Classical vs. Hybrid)**
**Location:** Section 7.3 (Scalability Analysis)  
**Page Position:** Top-half of page 5  
**Content:** Line graph showing:
- **X-axis:** Data Volume (GB → TB → PB → EB)
- **Y-axis:** Computation Time / Cost (log scale)
- **Line 1 (Red):** Classical Security (exponential growth)
- **Line 2 (Blue):** Quantum Security (theoretical, limited scalability due to NISQ)
- **Line 3 (Green):** Hybrid Quantum-AI (optimal practical performance)

**Annotations on graph:**
- Label classical curve: "O(n²) - Classical threat detection"
- Label quantum curve: "O(log n) - Theoretical (limited by NISQ hardware)"
- Label hybrid curve: "O(n) - Practical hybrid approach"

**Caption:** "Figure 4: Scalability Comparison: Classical vs. Quantum vs. Hybrid Security. Classical approaches show exponential growth; theoretical quantum approaches promise logarithmic scaling but face NISQ limitations. Hybrid architectures offer practical near-term optimization."

***

## **IEEE Format for Figure Placement in LaTeX**

```latex
\begin{figure}[!t]
\centering
\includegraphics[width=0.9\columnwidth]{quantum_ml_pipeline.pdf}
\caption{Quantum Machine Learning Pipeline for Big Data Threat Detection.}
\label{fig:qml_pipeline}
\end{figure}

% After this figure, continue with text or next section...
```

***

## **Summary: Figure Placement by Page**

| **Page** | **Figures** | **Section** | **Content Type** |
|---|---|---|---|
| Page 3 (bottom-right) | Figure 1 | Section 5.3 | Architecture/Pipeline |
| Page 4 (center) | Figure 2 | Section 6.1 | Conceptual Diagram |
| Page 4 (bottom-right) | Figure 3 | Section 6.2 | Layered Architecture |
| Page 5 (top) | Figure 4 | Section 7.3 | Performance Graph |

***

**Key Tip for IEEE Format:**
- Place figures **immediately after the paragraph that references them** (or at the end of the subsection).
- Use `[!t]` (top) or `[!b]` (bottom) placement specifiers in LaTeX.
- Figures should be **no more than 80% of column width** to leave margins.
- Each figure should have a **descriptive caption** and be referenced in text (e.g., "As shown in Figure 1...").

This placement keeps your paper visually balanced, reinforces key concepts at critical sections, and efficiently uses space in your 8-page limit.