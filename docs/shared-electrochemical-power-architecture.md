# Organic ALU — Shared Electrochemical Power Architecture
**Design addendum | 29 November 2026 | Conceptual research proposal**

## 1. Motivation and mandatory architectural principle
A logic input must control the output rather than supply its entire energy. CMOS restores signals using supply rails; optical computing illustrates the difficulty of cascading gates without gain, restoration and fan-out. Organic ALU should explicitly address these requirements before scaling to arithmetic circuits. The proposed common VCC/GND architecture is a research hypothesis, not a demonstrated biological circuit.

## 2. Parallel research tracks
**Recommendation:** Do not wait for an autonomous biological power supply. Use an electrically powered external sodium-gradient supply to investigate switches and logic gates independently. In parallel, investigate a mitochondria-rich power-cell colony supplied externally with glucose and oxygen. Integrate only after both subsystems meet interface requirements.

```mermaid
flowchart TD
 A[External electrical power] --> B[Controlled electrochemical supply]
 C[Glucose and oxygen] --> D[Mitochondria-rich cell colony]
 D --> E[ATP production and ion pumps]
 B --> F[Common supply interface]
 E -. Future integration .-> F
 F --> G[Biological switches and gates]
 G --> H[Cascaded logic and ALU]
```

## 3. External reference supply
The external system should maintain two electrically and chemically characterized reservoirs, a sodium electrochemical gradient, and a closed ionic return path. An electrically driven ion-transport or membrane-separated electrochemical system is a candidate; a conventional voltage source alone cannot maintain a sodium concentration gradient. Bulk solutions must remain approximately electroneutral. Electrode reactions, pH changes, counterion transport, osmotic pressure, temperature and leakage must be considered. The supply should be characterized under load and should not directly inject the logic input energy. No particular pump technology, voltage or concentration is selected yet.

For sodium, the molar electrochemical potential difference is Δμ = RT ln(a₂/a₁) + F(φ₂ − φ₁). VCC and GND are functional labels for the two reference reservoirs, not a claim that concentration alone is voltage. The electrical and chemical contributions must be measured separately.

```mermaid
flowchart LR
 P[Electrical energy] --> S[External ion transport and regulation]
 S --> V[High electrochemical potential reservoir]
 V --> L[Logic loads]
 L --> R[Return reservoir]
 R --> S
```

## 4. Biological supply research
Mitochondria produce ATP using metabolic substrates and oxygen; plasma-membrane Na+/K+-ATPase consumes one ATP per cycle to export three Na+ and import two K+. The net charge transfer is one elementary positive charge per cycle. Mitochondria do not directly pump sodium into a common rail. The colony must be assessed for ATP capacity, ion transport capacity, return paths, counterion balance, waste removal, pH and thermal regulation. More mitochondria alone do not guarantee higher usable output. Glucose and oxygen are supplied by external life support; logic cells also require metabolic maintenance. ADP-dependent metabolic feedback may help respond to load but is not proof of voltage regulation.

## 5. Research assignment for microbiologists and neurophysiologists
Evaluate whether the following natural structures can provide the required functions in a shared-supply architecture. This is a published research question, not an established implementation.

| Natural structure | Candidate function | Open question |
|---|---|---|
| Dendrite | Signal input | Input loading and isolation |
| Axon | Signal output | Propagation, delay and branching |
| Axon initial segment | Threshold switching | Repeatable threshold and reset |
| Voltage-gated sodium channel | Controlled ionic energy transfer | Gain and supply coupling |
| Potassium channel | Reset or complementary switching | Compatibility with output levels |
| Electrical synapse / gap junction | Direct ionic coupling | Bidirectional loading and isolation |
| Chemical synapse | Directional signal transfer | Delay, variability and restoration |
| Myelin | Signal insulation | Compatibility with engineered interfaces |
| Na+/K+-ATPase | Gradient maintenance | Shared reservoir coupling and return |

Natural neurons regenerate action potentials using local gradients; this is evidence that biological signal regeneration exists, not evidence that a central rail can replace local gradients. Axons are not passive DC supply wires. Investigate separate supply and signal paths, including whether membrane-separated ionic conduits can provide common references without shorting signal nodes. Each functional element must have a defined input, output, supply connection and return connection. The input controls how supply energy generates the output.

```mermaid
flowchart TD
 V[Common VCC reservoir] --> A[Logic cell A]
 V --> B[Logic cell B]
 V --> C[Logic cell C]
 A --> R[Common GND return]
 B --> R
 C --> R
 I[Input dendrite] --> A
 A -- Output axon / input interface --> B
 B -- Regenerated signal --> C
 C --> O[Output]
```

## 6. Ideal inverter target
The complementary-switch diagram is a functional specification, not a claim that two suitable biological channels have been identified. Input A controls both paths; for A=0 the upper path conducts, for A=1 the lower path conducts. Output Q must be independently restored from the supply. Pulse-based neuronal encoding versus sustained logic levels remains an open design choice.

```mermaid
flowchart TD
 V[VCC] --> U[Upper controlled path]
 U --> Q[Output Q]
 Q --> L[Lower controlled path]
 L --> G[GND]
 A[Input A] -. Control .-> U
 A -. Complementary control .-> L
```

| A | Upper path | Lower path | Q |
|---|---|---|---|
| 0 | On | Off | 1 |
| 1 | Off | On | 0 |

## 7. Verification and consequences
Evaluate input/output transfer characteristics, noise margins, gain, leakage, input isolation, switching delay, energy per operation, supply impedance and load regulation. Compare cascades of 1, 2, 4, 8 and 16 gates as proposed milestones, then fan-out under multiple loads. The output must remain within defined logic margins without cumulative degradation; the expected polarity must match the number of inversions. Test both steady and transient supply loading. Numerical acceptance thresholds remain to be defined from measured devices. A successful demonstration would establish a reusable powered logic primitive and justify proceeding to NAND/NOR, registers and ALU integration. It would not by itself demonstrate a complete processor or competitive performance.

## 8. Design status
The architecture separates signal energy from operating energy and removes biological power generation as a prerequisite for initial logic research. The shared ionic distribution network, complementary switching, stable logic encoding and scalable integration remain unresolved. Diagrams are redrawn conceptual versions of the discussion sketches. No experimental results or validated fabrication protocol are claimed.

## Türkçe karar özeti
Ortak elektrokimyasal VCC/GND mimarisi tasarım zorunluluğu olarak önerilmektedir. İlk aşamada elektrik enerjisiyle çalışan harici sodyum gradyanı kaynağı kullanılması tavsiye edilir. Mitokondri bakımından zengin, glikoz ve oksijenle beslenen güç hücresi kolonisi paralel araştırma koludur. Mikrobiyologlara verilen görev, doğal nöron yapılarının ortak besleme, sinyal izolasyonu, eşik, kazanç ve sinyal restorasyonu açısından araştırılmasıdır. Aksonların doğrudan besleme teli olduğu varsayılmayacaktır. İyon geri dönüşü, yük dengesi ve besleme kararlılığı çözülmeden ALU ölçeklendirmesine geçilmemelidir. Bu belge deneysel başarı iddiası değil, araştırma ve tasarım eki niteliğindedir.
