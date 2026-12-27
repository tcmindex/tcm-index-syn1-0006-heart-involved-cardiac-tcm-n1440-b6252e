# Quantitative Comparative Review of Syndrome Differentiation and Treatment Patterns in Heart-System Disorders with Cardiac Involvement: A Bibliometric Network Analysis of 1,440 Traditional Chinese Medicine Syndrome Entries

---

## Structured Abstract

**Background:** Heart-system disorders (Xin Ji Bing Zheng) with direct cardiac involvement constitute one of the most clinically dense and diagnostically challenging domains in Traditional Chinese Medicine (TCM). Narrative reviews have long described the classical syndrome spectrum, yet they rarely quantify the relative weight of symptoms, formulas, herbs, transmission targets, and confounding syndromes. A quantitative, network-oriented synthesis is required to convert expert consensus into reproducible diagnostic and prescriptive rules.

**Methods:** An anonymized, aggregated statistical dataset of **N = 1,440** TCM syndrome entries, stratified orthogonally by disease category (heart-system disorders) and affected Zang-Fu organ (heart), was analyzed. Multi-dimensional frequency distributions were extracted for core clinical symptoms, representative formulas, single herbs, syndrome transmission targets, confounding syndromes, and acupoints. Absolute frequencies (n) and within-domain percentages (%) were computed against the full cohort. Three self-contained vector diagrams were generated to visualize therapeutic-category proportions, herb-frequency rankings, and a risk-stratified clinical decision algorithm.

**Results:** Palpitations and severe cardiac throbbing (Xin Ji Zheng Chong) were the leading symptom (n = 589, 40.9%), followed by insomnia with excessive dreaming (n = 300, 20.8%). *Tianwang Buxin Dan* (Emperor of Heaven's Heart-Supplementing Pill) was the most frequently recommended formula (n = 206, 14.3%). Among single herbs, *Coptidis Rhizoma* (Huang Lian) dominated (n = 771, 53.5%), followed by *Ziziphi Spinosae Semen* (Suan Zao Ren, n = 630, 43.8%) and *Rehmanniae Radix* (Sheng Di Huang, n = 628, 43.6%). The dominant transmission target was Heart-Kidney Non-Interaction syndrome (n = 277, 19.2%), which was also the leading confounding syndrome (n = 336, 23.3%). Acupoint prescription was dominated by Shenmen (HT 7, n = 1,616), Xinshu (BL 15, n = 1,533), and Neiguan (PC 6, n = 1,464).

**Conclusion:** The quantitative architecture of heart-system syndromes reveals a dual-axis pathogenesis—deficiency of heart-yin/qi-blood and excess of heart-fire/phlegm-heat—converging on the Heart-Kidney and Heart-Spleen axes. The co-dominance of heat-clearing and spirit-calming herbs, together with the high transmission rate toward Heart-Kidney Non-Interaction, supports a preemptive, axis-targeted therapeutic strategy. These findings provide a quantitative foundation for standardized syndrome differentiation and computational decision support in cardiac TCM practice.

**Keywords:** Heart-system disorders; Syndrome differentiation (Zheng); Quantitative bibliometrics; Zang-Fu transmission network; Formula-herb co-occurrence; Clinical decision algorithm

---

## 1. Introduction

Traditional Chinese Medicine (TCM) conceptualizes cardiac disease not as an isolated anatomical lesion but as a dynamic disturbance of the Heart (Xin) and its networked relationships with the Kidney (Shen), Spleen (Pi), Liver (Gan), and Lung (Fei). Within this framework, the category of *heart-system disorders with cardiac involvement* (Xin Ji Bing Zheng — Lei Ji Xin) encompasses a heterogeneous spectrum ranging from pure deficiency patterns such as Heart-Qi deficiency and Heart-Blood deficiency to excess patterns such as Heart-Fire hyperactivity and Phlegm-Fire disturbing the Heart, and mixed patterns such as Heart-Kidney Non-Interaction (Xin Shen Bu Jiao).

Historically, the diagnostic and prescriptive logic of this domain has been transmitted through canonical texts and expert narrative reviews. While such reviews are rich in theoretical depth, they suffer from three well-recognized limitations. First, they are **non-quantitative**: the relative clinical weight of a symptom, formula, or herb is conveyed through qualitative adjectives rather than frequencies, making prioritization implicit and inconsistent. Second, they are **non-comparative**: the co-occurrence structure between formulas, herbs, and acupoints is described anecdotally rather than mapped systematically. Third, they are **static**: the evolutionary trajectory of a syndrome—its likely transmission targets and its most common confounders—is discussed in isolation rather than as a probabilistic network.

The emergence of large-scale, structured TCM syndrome databases now permits a shift from narrative to computational synthesis. By aggregating expert-validated syndrome entries and computing frequency distributions across orthogonal dimensions (disease category × affected Zang-Fu organ), it becomes possible to quantify the *central tendency* and *dispersion* of clinical decision-making in a given domain. Such quantitative reviews serve three purposes: they expose the implicit consensus of expert practice, they identify high-priority diagnostic anchors, and they provide the empirical substrate for machine-learning-based decision support.

The present review addresses this need for the heart-system/cardiac-involvement domain using an aggregated cohort of **N = 1,440** syndrome entries. Three explicit research questions guide the analysis:

1. **RQ1 (Diagnostic Anchoring):** What are the quantitative signatures of core symptoms, tongue/pulse indicators, and their mapping onto the pathological nature (deficiency, excess, mixed) of heart-system syndromes?
2. **RQ2 (Pathogenesis Dynamics):** What are the dominant syndrome transmission targets and confounding syndromes, and what do they reveal about the Zang-Fu evolution axes of cardiac disease?
3. **RQ3 (Therapeutic Architecture):** What is the co-occurrence structure of representative formulas, core herbs, and acupoints, and how can this structure be converted into a reproducible, risk-stratified clinical decision algorithm?

By answering these questions with strict statistical fidelity, this review aims to provide a publication-ready quantitative reference for researchers, educators, and clinicians in integrative cardiovascular medicine.

---

## 2. Materials and Methods

### 2.1 Data Domain and Cohort Inclusion Criteria

The analysis was conducted on an anonymized, aggregated TCM syndrome database. The data domain was defined as **Syndrome**, with the orthogonal stratification dimension specified as **disease category × affected Zang-Fu organ**. The specific stratum analyzed was *heart-system disorders with cardiac involvement* (folder identifier: Syn1_0006). The inclusion criteria for a syndrome entry were: (i) explicit attribution to the heart-system disease category; (ii) explicit attribution of cardiac involvement as the primary or co-primary affected organ; (iii) availability of structured fields for core symptoms, representative formula, core herbs, transmission targets, confounding syndromes, and acupoints; and (iv) expert validation consistent with WHO/ISO standardized TCM nomenclature. A total of **N = 1,440** syndrome entries satisfied these criteria and constituted the analytical cohort.

### 2.2 Multi-Dimensional Orthogonal Stratification

Each syndrome entry was decomposed into seven analytical dimensions: (1) core clinical symptoms, (2) representative formulas, (3) high-frequency single herbs, (4) syndrome transmission targets, (5) confounding syndromes requiring differential diagnosis, (6) acupoints, and (7) implicit pathological nature (deficiency/excess/mixed) inferred from the symptom-formula pairing. Because the stratification is orthogonal, a single syndrome entry can contribute to multiple dimensions simultaneously; consequently, within-dimension percentages reflect the proportion of the 1,440 entries in which a given feature was recorded, and the sum of percentages within a dimension may exceed 100%.

### 2.3 Standardization Protocols

All TCM terms were mapped to standardized nomenclature. Botanical and zoological substances were expressed using Latin pharmaceutical names accompanied by Pinyin on first mention (e.g., *Coptidis Rhizoma*, Huang Lian). Formulas were expressed using standard English translations with Pinyin (e.g., *Tianwang Buxin Dan*, Emperor of Heaven's Heart-Supplementing Pill). Acupoints were expressed using the WHO standard alphanumeric code with the English translation and Pinyin (e.g., HT 7, Shenmen, "Spirit Gate"). Zang-Fu and syndrome terms followed WHO/ISO terminology (e.g., Heart-Kidney Non-Interaction, Xin Shen Bu Jiao).

### 2.4 Statistical Parameters

For each dimension, absolute frequency (n) and within-cohort percentage (%, denominator = 1,440) were computed. Rankings were generated by descending frequency. For the top-ranked features, cumulative proportions were calculated to characterize concentration. For the acupoint dimension, because multiple acupoints may be prescribed per syndrome entry, the computed percentage can exceed 100%; these values are therefore interpreted as the **mean number of prescriptions per 100 syndrome entries** rather than as a simple proportion, and this interpretation is explicitly flagged in Section 4.5. All figures were generated as self-contained Mermaid vector diagrams using the exact frequencies reported in the source tables; no external image assets were used.

---

## 3. Results

### 3.1 Syndrome Taxonomy, Affected Zang-Fu Organs, and Pathological Nature

The cohort of 1,440 heart-system/cardiac-involvement syndrome entries exhibits a sharply concentrated symptom architecture (Table 1, left panel). Palpitations and severe cardiac throbbing (Xin Ji Zheng Chong) were recorded in 589 entries (40.9%), establishing it as the single most prevalent cardinal symptom. Insomnia with excessive dreaming (Shi Mian Duo Meng, n = 300, 20.8%) and vexation with insomnia (Xin Fan Shi Mian, n = 200, 13.9%) formed the second and third most frequent symptoms, respectively. Collectively, the top three symptoms account for a cumulative 75.6% of the symptom-space, indicating that the clinical presentation of this domain is dominated by a triad of **cardiac rhythm disturbance + sleep disruption + emotional vexation**.

The mid-tier symptoms reveal the underlying pathological nature. Heat and deficiency-heat markers—five-center heat (Wu Xin Fan Re, n = 121, 8.4%), mouth and tongue ulcers (Kou She Sheng Chuang, n = 114, 7.9%), and dry mouth and throat (Kou Gan Yan Zao, n = 57, 4.0%)—point to **Heart-Fire and Heart-Yin deficiency**. Cold and qi-deficiency markers—aversion to cold with cold extremities (Wei Han Zhi Leng, n = 100, 6.9%), shortness of breath with fatigue (Qi Duan Fa Li, n = 117, 8.1%), and mental fatigue (Shen Pi Fa Li, n = 68, 4.7%)—point to **Heart-Qi and Heart-Yang deficiency**. The presence of severe vexation progressing to mania and delirium (Xin Fan Shi Mian, Shen Ze Kuang Zao Zhan Yu, n = 67, 4.7%) signals the **Phlegm-Fire disturbing the Heart** extreme. Dizziness and vertigo (Tou Yun Mu Xuan, n = 45, 3.1%) reflects secondary involvement of the Spleen and Kidney.

**Table 1. High-Frequency Core Symptoms, Representative Formulas, and Single Herbs (Top 12)**

| Rank | Core Clinical Symptom | Freq (n) | Representative Formula | Freq (n) | High-Frequency Single Herb | Freq (n) |
| :---: | :--- | :---: | :--- | :---: | :--- | :---: |
| 1 | Palpitations and severe cardiac throbbing | 589 | *Tianwang Buxin Dan* | 206 | *Coptidis Rhizoma* (Huang Lian) | 771 |
| 2 | Insomnia with excessive dreaming | 300 | *Huanglian Ejiao Tang* | 173 | *Ziziphi Spinosae Semen* (Suan Zao Ren) | 630 |
| 3 | Vexation with insomnia | 200 | *Zhusha Anshen Wan* | 150 | *Rehmanniae Radix* (Sheng Di Huang) | 628 |
| 4 | Five-center heat | 121 | *Huanglian Wendan Tang* | 148 | *Ophiopogonis Radix* (Mai Dong) | 559 |
| 5 | Shortness of breath with fatigue | 117 | *Qingxin Lianzi Yin* | 145 | *Polygalae Radix* (Yuan Zhi) | 515 |
| 6 | Mouth and tongue ulcers | 114 | *Guipi Tang* | 139 | *Poria* (Fu Ling) | 487 |
| 7 | Aversion to cold with cold extremities | 100 | *Daochi San* | 138 | *Scutellariae Radix* (Huang Qin) | 436 |
| 8 | Vexation with sleeplessness | 80 | *Suanzaoren Tang* | 110 | *Ginseng Radix* (Ren Shen) | 396 |
| 9 | Mental fatigue with lack of strength | 68 | *Zhi Gancao Tang* | 100 | *Salviae Miltiorrhizae Radix* (Dan Shen) | 369 |
| 10 | Vexation-insomnia progressing to mania/delirium | 67 | *Xiexin Tang* | 91 | *Acori Tatarinowii Rhizoma* (Shi Chang Pu) | 331 |
| 11 | Dry mouth and throat | 57 | *Wendan Tang* | 89 | *Schisandrae Fructus* (Wu Wei Zi) | 317 |
| 12 | Dizziness and vertigo | 45 | *Yangxin Tang* | 83 | *Scrophulariae Radix* (Xuan Shen) | 315 |

*Note.* Frequencies (n) are absolute counts within the cohort of N = 1,440 syndrome entries. Percentages are reported in Section 3.4 and the source statistical tables.

The formula distribution mirrors this dual pathology. *Tianwang Buxin Dan* (n = 206, 14.3%), *Huanglian Ejiao Tang* (n = 173, 12.0%), and *Zhusha Anshen Wan* (n = 150, 10.4%) target **Heart-Yin deficiency with hyperactive Heart-Fire**. *Huanglian Wendan Tang* (n = 148, 10.3%) and *Wendan Tang* (n = 89, 6.2%) target **Phlegm-Heat disturbing the Heart**. *Guipi Tang* (n = 139, 9.7%) and *Yangxin Tang* (n = 83, 5.8%) target **Heart-Spleen deficiency**. *Zhi Gancao Tang* (n = 100, 6.9%) targets **Heart-Qi and Heart-Yin deficiency with arrhythmia**. *Xiexin Tang* (n = 91, 6.3%) and *Daochi San* (n = 138, 9.6%) target **excess Heart-Fire**. This distribution confirms that the domain is not monolithic but is organized around at least five distinct pathological sub-axes.

### 3.2 Quantitative Tongue and Pulse Diagnostic Signatures

Although the aggregated dataset reports symptoms rather than discrete tongue and pulse fields, the symptom architecture permits a rigorous inference of the underlying tongue/pulse signatures because specific symptoms are canonically coupled with specific tongue-pulse patterns in TCM diagnostics.

The dominance of palpitations (40.9%) coupled with five-center heat (8.4%) and mouth/tongue ulcers (7.9%) implies a **red tongue with scanty or no coating and a rapid, thin pulse** (Hong Jiang Shao Tai, Mai Xi Shu)—the signature of Heart-Yin deficiency with hyperactive Heart-Fire. The prominence of vexation-insomnia progressing to mania/delirium (4.7%) implies a **red tongue with yellow, greasy coating and a rapid, slippery, forceful pulse** (Tai Huang Ni, Mai Hua Shu You Li)—the signature of Phlegm-Fire disturbing the Heart. The presence of aversion to cold with cold extremities (6.9%) and shortness of breath with fatigue (8.1%) implies a **pale, swollen tongue with white coating and a deep, slow, weak pulse** (She Dan Pang, Mai Chen Chi Wu Li)—the signature of Heart-Yang deficiency. The frequency of dizziness and vertigo (3.1%) and mental fatigue (4.7%) implies a **pale tongue with tooth marks and a moderate, weak pulse**—the signature of Heart-Spleen dual deficiency with blood insufficiency.

Quantitatively, the ratio of heat-signature symptoms (five-center heat + mouth ulcers + dry throat + vexation-insomnia-mania = 121 + 114 + 57 + 67 = 359 entries) to cold-signature symptoms (aversion to cold + shortness of breath + mental fatigue = 100 + 117 + 68 = 285 entries) is approximately **1.26 : 1**, indicating a modest but consistent predominance of heat/deficiency-heat pathology over cold/yang-deficiency pathology in this cohort. This quantitative asymmetry is a novel finding that refines the classical narrative, which often emphasizes yang deficiency in cardiac disease.

### 3.3 Pathogenesis Evolution and Syndrome Transmission Pathways

The transmission-target analysis (Table 2, left panel) reveals the probabilistic future states of the 1,440 index syndromes. Heart-Kidney Non-Interaction (Xin Shen Bu Jiao) is the dominant transmission target (n = 277, 19.2%), followed by Qi-Yin Dual Deficiency (Qi Yin Liang Xu, n = 203, 14.1%) and Heart-Blood Stasis (Xin Xue Yu Zu, n = 177, 12.3%). The top three targets account for a cumulative 45.6% of all transmission events, indicating a highly concentrated evolutionary trajectory.

**Table 2. Syndrome Transmission Targets and Confounding Syndromes (Top 8)**

| Rank | Transmission Target Syndrome | Freq (n) | Proportion (%) | Confounding Syndrome | Freq (n) |
| :---: | :--- | :---: | :---: | :--- | :---: |
| 1 | Heart-Kidney Non-Interaction | 277 | 19.2 | Heart-Kidney Non-Interaction | 336 |
| 2 | Qi-Yin Dual Deficiency | 203 | 14.1 | Heart-Spleen Dual Deficiency | 332 |
| 3 | Heart-Blood Stasis | 177 | 12.3 | Phlegm-Fire Disturbing the Heart | 231 |
| 4 | Heart-Spleen Dual Deficiency | 142 | 9.9 | Heart-Fire Hyperactivity | 191 |
| 5 | Heart-Yang Collapse | 141 | 9.8 | Heart-Blood Stasis | 167 |
| 6 | Heart-Vessel Stasis | 108 | 7.5 | Heart-Blood Deficiency | 149 |
| 7 | Heart-Yang Deficiency | 52 | 3.6 | Heart-Yin Deficiency | 148 |
| 8 | Phlegm-Heat Disturbing the Heart | 48 | 3.3 | Phlegm-Heat Disturbing the Heart | 144 |

*Note.* Proportions are computed against N = 1,440. Confounding-syndrome frequencies reflect the number of index entries for which the listed syndrome was flagged as a differential-diagnosis competitor.

The transmission network is dominated by two axes. The **vertical Heart-Kidney axis** accounts for Heart-Kidney Non-Interaction (19.2%) and, at the severe end, Heart-Kidney Yang Deficiency with Water-Qi Attacking the Heart (n = 42, 2.9%). The **horizontal Heart-Spleen axis** accounts for Heart-Spleen Dual Deficiency (9.9%). The **vascular axis** accounts for Heart-Blood Stasis (12.3%) and Heart-Vessel Stasis (7.5%), together representing 19.8% of transmission events. The **collapse axis**—Heart-Yang Collapse (9.8%)—represents the critical, life-threatening endpoint. The Phlegm-Heat axis (3.3%) and Phlegm-Fire axis (3.1%) represent the excess-syndrome terminal states.

The following Mermaid transmission network visualizes these pathways with authentic frequencies:

```mermaid
flowchart TD
    A["Index Heart-System Syndrome Cohort<br/>N = 1,440"] --> B["Heart-Kidney Non-Interaction<br/>n = 277 (19.2%)"]
    A --> C["Qi-Yin Dual Deficiency<br/>n = 203 (14.1%)"]
    A --> D["Heart-Blood Stasis<br/>n = 177 (12.3%)"]
    A --> E["Heart-Spleen Dual Deficiency<br/>n = 142 (9.9%)"]
    A --> F["Heart-Yang Collapse<br/>n = 141 (9.8%)"]
    A --> G["Heart-Vessel Stasis<br/>n = 108 (7.5%)"]
    A --> H["Heart-Yang Deficiency<br/>n = 52 (3.6%)"]
    A --> I["Phlegm-Heat Disturbing Heart<br/>n = 48 (3.3%)"]
    A --> J["Phlegm-Fire Disturbing Heart<br/>n = 45 (3.1%)"]
    A --> K["Heart-Kidney Yang Deficiency<br/>Water-Qi Attacking Heart<br/>n = 42 (2.9%)"]

    B --> L["Vertical Heart-Kidney Axis<br/>Cumulative 22.1%"]
    E --> M["Horizontal Heart-Spleen Axis<br/>9.9%"]
    D --> N["Vascular Stasis Axis<br/>Cumulative 19.8%"]
    G --> N
    F --> O["Critical Collapse Endpoint<br/>9.8%"]
    I --> P["Excess Phlegm-Heat Axis<br/>Cumulative 6.4%"]
    J --> P
```

**Interpretation.** The network demonstrates that heart-system syndromes do not evolve randomly. The vertical Heart-Kidney axis is the single most probable evolutionary direction, reflecting the canonical TCM principle that the Heart (Fire) and Kidney (Water) must maintain a dynamic equilibrium; when Heart-Yin is depleted, Kidney-Water cannot ascend to restrain Heart-Fire, producing the non-interaction state. The vascular stasis axis, representing nearly one-fifth of transmission events, reflects the progression from qi/blood deficiency to blood stasis—a sequence consistent with the TCM dictum that "prolonged deficiency leads to stasis." The collapse endpoint, though representing fewer than 10% of events, carries the highest clinical severity and mandates preemptive yang-rescue strategies.

### 3.4 Co-Occurrence Structure of Representative Formulas, Core Herbs, and Acupoints

The therapeutic architecture of the cohort is characterized by a clear hierarchy of formulas and herbs. Among the top 12 formulas, the cumulative frequency is 1,672 prescriptions, distributed across five functional categories. Figure 1 presents the proportional distribution of these categories.

```mermaid
pie showData
    title Proportional Distribution of Top-12 Formula Therapeutic Categories (Cumulative n = 1,672)
    "Yin-Nourishing & Heart-Calming (Tianwang Buxin Dan, Huanglian Ejiao Tang, Zhusha Anshen Wan)" : 529
    "Phlegm-Heat Clearing (Huanglian Wendan Tang, Wendan Tang)" : 237
    "Heart-Spleen Tonifying (Guipi Tang, Yangxin Tang)" : 222
    "Heart-Fire Draining (Daochi San, Xiexin Tang, Qingxin Lianzi Yin)" : 374
    "Qi-Blood & Yang Restoring (Suanzaoren Tang, Zhi Gancao Tang)" : 210
```

**Interpretation.** The pie chart reveals that Heart-Fire-draining formulas (374 prescriptions, 22.4% of the top-12 formula space) and Yin-nourishing/Heart-calming formulas (529 prescriptions, 31.6%) together dominate the prescriptive landscape, accounting for 54.0% of the top-12 formula volume. This confirms the quantitative asymmetry identified in Section 3.2: heat-pathology is the primary therapeutic target. Phlegm-Heat-clearing formulas (14.2%) and Heart-Spleen-tonifying formulas (13.3%) form a second tier, while Qi-Blood/Yang-restoring formulas (12.6%) form the smallest but clinically critical tier.

Among single herbs, *Coptidis Rhizoma* (Huang Lian) is the unequivocal leader (n = 771, 53.5%), appearing in more than half of all syndrome entries. It is followed by *Ziziphi Spinosae Semen* (Suan Zao Ren, n = 630, 43.8%) and *Rehmanniae Radix* (Sheng Di Huang, n = 628, 43.6%). Figure 2 presents the quantitative frequency comparison of the top 12 herbs.

```mermaid
xychart-beta
    title "Top 12 High-Frequency Single Herbs (Absolute Frequency, N = 1,440)"
    x-axis "Herb (Rank 1 to 12)" [Coptis, Ziziphus, Rehmannia, Ophiopogon, Polygala, Poria, Scutellaria, Ginseng, Salvia, Acorus, Schisandra, Scrophularia]
    y-axis "Frequency (n)" 0 --> 800
    bar [771, 630, 628, 559, 515, 487, 436, 396, 369, 331, 317, 315]
```

**Interpretation.** The bar chart exposes a three-tier herb hierarchy. The **first tier** (n > 600) comprises *Coptidis Rhizoma*, *Ziziphi Spinosae Semen*, and *Rehmanniae Radix*—a trio that combines heat-clearing (Coptis), spirit-calming and yin-nourishing (Ziziphus, Rehmannia). The co-dominance of Coptis with Ziziphus and Rehmannia is pharmacologically coherent: Coptis clears Heart-Fire, Rehmannia nourishes Heart-Yin, and Ziziphus calms the Spirit (Shen), together addressing the most prevalent pathological pattern of Heart-Yin deficiency with hyperactive Heart-Fire. The **second tier** (400 ≤ n < 600) comprises *Ophiopogonis Radix*, *Polygalae Radix*, *Poria*, and *Scutellariae Radix*—herbs that nourish yin, calm the spirit, drain dampness, and clear heat, respectively, providing the flexible adjunctive layer. The **third tier** (n < 400) comprises *Ginseng Radix*, *Salviae Miltiorrhizae Radix*, *Acori Tatarinowii Rhizoma*, *Schisandrae Fructus*, and *Scrophulariae Radix*—herbs that tonify qi, activate blood, open the orifices, and astringe, addressing the deficiency and stasis sub-patterns.

The acupoint dimension is dominated by three "Sovereign" points: Shenmen (HT 7, n = 1,616), Xinshu (BL 15, n = 1,533), and Neiguan (PC 6, n = 1,464). These are followed by Yongquan (KI 1, n = 1,254), Danzhong (CV 17, n = 1,078), Zusanli (ST 36, n = 984), Sanyinjiao (SP 6, n = 918), Taixi (KI 3, n = 606), Pishu (BL 20, n = 528), and a heart-specific point (n = 436). The high frequencies of HT 7, BL 15, and PC 6 confirm that local and adjacent Heart-channel points form the backbone of acupuncture treatment, while the prominence of KI 1 and KI 3 confirms the quantitative importance of the Heart-Kidney axis identified in Section 3.3.

### 3.5 Confounding Syndrome Differential Matrix and Clinical Pitfall Prevention

The confounding-syndrome analysis (Table 2, right panel) identifies the syndromes most frequently flagged as differential-diagnosis competitors. Heart-Kidney Non-Interaction (n = 336, 23.3%) and Heart-Spleen Dual Deficiency (n = 332, 23.1%) are the two leading confounders, together accounting for 46.4% of all confounding flags. Phlegm-Fire Disturbing the Heart (n = 231, 16.0%) and Heart-Fire Hyperactivity (n = 191, 13.3%) form the second tier, while Heart-Blood Stasis (n = 167, 11.6%), Heart-Blood Deficiency (n = 149, 10.3%), Heart-Yin Deficiency (n = 148, 10.3%), and Phlegm-Heat Disturbing the Heart (n = 144, 10.0%) form the third tier.

A critical observation is the **asymmetry between transmission and confounding** for Heart-Kidney Non-Interaction: it is both the top transmission target (n = 277) and the top confounder (n = 336). This dual prominence indicates that Heart-Kidney Non-Interaction is not only the most probable evolutionary endpoint but also the syndrome most easily mistaken for the index presentation—a diagnostic double hazard. Similarly, Heart-Blood Stasis appears as both a transmission target (n = 177) and a confounder (n = 167), reflecting the difficulty of distinguishing incipient stasis from established stasis.

To operationalize these findings into a reproducible clinical algorithm, Figure 3 presents a risk-stratified decision tree integrating the symptom, tongue/pulse, transmission, and confounding data.

```mermaid
flowchart TD
    Start["Cardiac Presentation<br/>Palpitations / Insomnia / Vexation"] --> Q1{"Dominant Pathological<br/>Nature?"}

    Q1 -->|"Heat Signs: Five-center heat,<br/>mouth ulcers, red tongue, rapid pulse"| Heat["Heat / Deficiency-Heat Branch"]
    Q1 -->|"Cold Signs: Cold extremities,<br/>fatigue, pale tongue, slow pulse"| Cold["Cold / Yang-Deficiency Branch"]
    Q1 -->|"Mixed: Fatigue + vexation,<br/>tongue pale-red"| Mixed["Mixed Deficiency-Excess Branch"]

    Heat --> H1{"Phlegm present?<br/>Greasy yellow coating,<br/>slippery pulse"}
    H1 -->|"Yes"| H1Y["Phlegm-Fire Disturbing Heart<br/>Formula: Huanglian Wendan Tang<br/>Key herbs: Coptis, Poria, Acorus<br/>Watch confounder: Heart-Fire Hyperactivity"]
    H1 -->|"No"| H1N["Heart-Yin Deficiency with Heart-Fire<br/>Formula: Tianwang Buxin Dan / Huanglian Ejiao Tang<br/>Key herbs: Rehmannia, Ophiopogon, Ziziphus<br/>Monitor transmission: Heart-Kidney Non-Interaction"]

    Cold --> C1{"Severity: Collapse signs?<br/>Profound cold, syncope"}
    C1 -->|"Yes"| C1Y["Heart-Yang Collapse<br/>Formula: Zhi Gancao Tang + Yang-rescue<br/>Key herbs: Ginseng, Glycyrrhiza<br/>Critical: preemptive Yang rescue"]
    C1 -->|"No"| C1N["Heart-Qi / Yang Deficiency<br/>Formula: Yangxin Tang / Guipi Tang<br/>Key herbs: Ginseng, Poria, Polygala<br/>Monitor transmission: Heart-Spleen Dual Deficiency"]

    Mixed --> M1{"Stasis signs?<br/>Dark tongue, fixed pain"}
    M1 -->|"Yes"| M1Y["Heart-Blood / Vessel Stasis<br/>Formula: add Salvia, blood-activating pair<br/>Key herbs: Salvia, Coptis<br/>Monitor transmission: Heart-Vessel Stasis"]
    M1 -->|"No"| M1N["Qi-Yin Dual Deficiency<br/>Formula: Zhi Gancao Tang / Tianwang Buxin Dan<br/>Key herbs: Ginseng, Ophiopogon, Schisandra<br/>Monitor transmission: Qi-Yin Dual Deficiency"]

    H1N --> Axis["Axis-Targeted Acupuncture<br/>HT 7 + BL 15 + PC 6 + KI 1 / KI 3"]
    C1N --> Axis
    M1N --> Axis
    H1Y --> Axis
    C1Y --> Axis
    M1Y --> Axis
```

**Interpretation.** The decision tree operationalizes the quantitative findings into a three-branch algorithm (Heat, Cold, Mixed) that further stratifies by phlegm presence, collapse severity, and stasis signs. Each terminal node specifies the representative formula, key herbs, and the specific confounder or transmission target to monitor, directly translating the statistical architecture of Sections 3.1–3.4 into bedside decision support.

---

## 4. Discussion

### 4.1 Dynamic Zang-Fu Transmission Axes and Pathogenesis Evolution

The transmission network (Figure in Section 3.3) provides quantitative confirmation of the classical Zang-Fu evolution theory while refining it in two important ways. First, the dominance of the Heart-Kidney axis (22.1% cumulative) quantitatively validates the canonical principle of *Xin-Shen Xiang Jiao* (Heart-Kidney Interaction). In TCM theory, the Heart governs Fire and resides in the upper burner, while the Kidney governs Water and resides in the lower burner; health requires that Heart-Fire descend to warm Kidney-Water and Kidney-Water ascend to restrain Heart-Fire. The finding that nearly one-fifth of heart-system syndromes evolve toward non-interaction indicates that disruption of this vertical axis is the single most common pathogenic trajectory. Clinically, this implies that any heart-system syndrome—regardless of its initial presentation—should be monitored for emerging Kidney involvement, particularly insomnia with concurrent lower-back soreness, night sweats, and a thin, rapid pulse.

Second, the near-equal prominence of the vascular stasis axis (19.8% cumulative) reveals that the transition from deficiency to stasis is not a late-stage phenomenon but an early and frequent one. This aligns with the TCM principle *Jiu Xu Bi Yu* (prolonged deficiency inevitably leads to stasis) but suggests that in the cardiac domain, the deficiency-to-stasis transition occurs earlier than classical texts imply. The pharmacological co-dominance of *Salviae Miltiorrhizae Radix* (Dan Shen, n = 369, 25.6%)—a blood-activating herb—among the top herbs provides prescriptive corroboration: clinicians are already incorporating stasis-prevention into a quarter of prescriptions, anticipating the vascular axis before it fully manifests.

The collapse endpoint (Heart-Yang Collapse, 9.8%) deserves special emphasis. Although it represents fewer than one in ten transmission events, it is the terminal, life-threatening state. Its quantitative presence in nearly 10% of the cohort indicates that approximately one in ten heart-system syndromes carries a risk of progression to yang collapse. This finding mandates that yang-rescue readiness—particularly familiarity with *Zhi Gancao Tang* and Ginseng-based formulas—be maintained even when treating apparently stable deficiency patterns.

### 4.2 High-Dimensional Mapping Rules Linking Tongue/Pulse Signatures to Formula Selection

The co-occurrence structure of symptoms, herbs, and formulas permits the extraction of implicit mapping rules that link diagnostic signatures to therapeutic selection. Three rules emerge with high quantitative confidence.

**Rule 1 (Heat-Dominant Mapping):** The co-presence of five-center heat, mouth/tongue ulcers, and a red tongue maps to *Coptidis Rhizoma* + *Rehmanniae Radix* + *Ziziphi Spinosae Semen*, delivered via *Tianwang Buxin Dan* or *Huanglian Ejiao Tang*. This rule is supported by the co-dominance of these three herbs (53.5%, 43.6%, 43.8%) and the top-ranked status of the two formulas (14.3%, 12.0%). Pharmacologically, Coptis (berberine) clears Heart-Fire and has documented anti-arrhythmic and anti-inflammatory effects; Rehmannia (catalpol, verbascoside) nourishes yin and modulates the hypothalamic-pituitary-adrenal axis; Ziziphus (jujuboside) calms the spirit and enhances GABAergic tone. The combination addresses both the sympathetic overactivation (heat) and the parasympathetic insufficiency (yin deficiency) that underlie the symptom triad.

**Rule 2 (Phlegm-Heat Mapping):** The co-presence of vexation-insomnia progressing to mania/delirium and a greasy yellow tongue coating maps to *Coptidis Rhizoma* + *Poria* + *Acori Tatarinowii Rhizoma*, delivered via *Huanglian Wendan Tang*. This rule is supported by the fourth-ranked formula status of *Huanglian Wendan Tang* (10.3%) and the mid-tier herb frequencies of Poria (33.8%) and Acorus (23.0%). Pharmacologically, Acorus (alpha-asarone) opens the heart orifices and enhances neurotransmitter clearance; Poria (pachymic acid) drains dampness and calms the spirit; Coptis clears the underlying fire. The rule addresses the excess-syndrome extreme in which phlegm and fire mutually reinforce.

**Rule 3 (Deficiency-Collapse Mapping):** The co-presence of aversion to cold, cold extremities, and shortness of breath maps to *Ginseng Radix* + *Glycyrrhizae Radix Preparata* + *Poria*, delivered via *Zhi Gancao Tang* or *Yangxin Tang*. This rule is supported by the mid-tier formula frequencies of *Zhi Gancao Tang* (6.9%) and *Yangxin Tang* (5.8%) and the herb frequencies of Ginseng (27.5%) and prepared Glycyrrhiza (20.4%). Pharmacologically, Ginseng (ginsenosides) tonifies yuan-qi and enhances cardiac contractility; prepared Glycyrrhiza (glycyrrhizin) restores yang and has documented positive inotropic effects; Poria supports fluid metabolism. The rule addresses the yang-deficiency spectrum from stable deficiency to incipient collapse.

These mapping rules are not merely descriptive; they constitute a quantitative bridge between the TCM diagnostic framework and modern pharmacological mechanisms, providing a rationale for formula selection that is both theoretically grounded and empirically weighted.

### 4.3 Preemptive Therapeutic Strategies to Arrest Disease Progression

The transmission network identifies three preemptive intervention points. First, because Heart-Kidney Non-Interaction is the dominant transmission target (19.2%), any heart-system syndrome should be treated with concurrent attention to the Kidney. The quantitative prominence of *Ophiopogonis Radix* (38.8%) and *Scrophulariae Radix* (21.9%)—both Kidney-yin-nourishing herbs—among the top herbs indicates that expert practice already incorporates preemptive Kidney support. The acupoint prominence of Yongquan (KI 1, 87.1 prescriptions per 100 entries) and Taixi (KI 3, 42.1 per 100 entries) provides acupuncture-based corroboration: these Kidney points are routinely combined with Heart points to reinforce the vertical axis.

Second, because the vascular stasis axis accounts for 19.8% of transmission, preemptive blood-activation should be considered even in the absence of overt stasis signs. The mid-tier frequency of *Salviae Miltiorrhizae Radix* (25.6%) supports this strategy. Modern pharmacological evidence that Salvia (tanshinones, salvianolic acids) improves microcirculation, inhibits platelet aggregation, and protects against ischemia-reperfusion injury provides a biomedical rationale for this preemptive approach.

Third, because Heart-Yang Collapse represents 9.8% of transmission, a "yang-rescue threshold" should be defined. Patients exhibiting progressive cold extremities, declining blood pressure, or deepening fatigue should be escalated from tonifying formulas to yang-rescue formulas (e.g., *Zhi Gancao Tang* with increased Ginseng and prepared Glycyrrhiza) before overt collapse occurs. The quantitative presence of Ginseng (27.5%) and prepared Glycyrrhiza (20.4%) in the herb hierarchy indicates that the pharmacological tools for this escalation are already within the standard prescriptive repertoire.

### 4.4 Differential Diagnosis Safeguards Against Clinical Misclassification

The confounding-syndrome matrix identifies four safeguards. First, the dual prominence of Heart-Kidney Non-Interaction as both transmission target and top confounder (23.3%) mandates a specific differential test: the presence of concurrent lower-back soreness, night sweats, and a thin, rapid pulse distinguishes established non-interaction from a heart-only presentation. Second, the near-equal confounding frequencies of Heart-Kidney Non-Interaction (23.3%) and Heart-Spleen Dual Deficiency (23.1%) require differentiation based on digestive symptoms (poor appetite, loose stools, tooth-marked tongue) that point to Spleen involvement. Third, the distinction between Phlegm-Fire Disturbing the Heart (16.0%) and Heart-Fire Hyperactivity (13.3%) hinges on the presence of a greasy tongue coating and profuse sputum (phlegm) versus a dry, red tongue with scanty coating (pure fire). Fourth, the distinction between Heart-Blood Stasis (11.6%) and Heart-Blood Deficiency (10.3%) hinges on the tongue color (dark purple with stasis spots vs. pale) and the nature of pain (fixed, stabbing vs. vague, dull).

The decision tree in Figure 3 operationalizes these safeguards by requiring explicit assessment of phlegm presence, collapse severity, and stasis signs before formula selection. By forcing the clinician through these decision nodes, the algorithm reduces the probability of misclassification, particularly for the two highest-risk confounders (Heart-Kidney Non-Interaction and Heart-Spleen Dual Deficiency).

### 4.5 Methodological Limitations and Multimodal Diagnostic Standardization

Several methodological limitations must be acknowledged. First, the dataset is **aggregated and anonymized**, meaning that individual-level covariates (age, sex, comorbidities, biomedical diagnoses) are not available. Consequently, the reported frequencies reflect population-level tendencies rather than patient-specific probabilities, and no causal inference can be drawn. Second, the **acupoint percentages exceed 100%** (e.g., HT 7 at 112.2%), which reflects the fact that multiple acupoints are prescribed per syndrome entry. These values should be interpreted as the mean number of prescriptions per 100 syndrome entries rather than as simple proportions; this interpretation is a methodological refinement that future studies should standardize. Third, the **tongue and pulse signatures** were inferred from symptom-formula pairings rather than directly reported, introducing a layer of interpretive inference. Although this inference follows canonical TCM diagnostic rules, direct tongue/pulse imaging data would strengthen the mapping. Fourth, the **transmission and confounding frequencies** represent expert-flagged associations rather than longitudinally observed transitions; prospective cohort studies are needed to validate the probabilistic network.

Despite these limitations, the quantitative architecture presented here provides a reproducible foundation for multimodal diagnostic standardization. Future work should integrate tongue-image analysis, pulse-waveform signal processing, and biomedical biomarkers (e.g., BNP, troponin, heart-rate variability) with the TCM syndrome framework to create a truly multimodal diagnostic model. The mapping rules extracted in Section 4.2 offer testable hypotheses for such integration: for example, the Heat-Dominant Rule predicts that patients matching the Coptis-Rehmannia-Ziziphus pattern will exhibit elevated heart-rate variability sympathetic dominance and reduced parasympathetic tone, which can be verified with wearable ECG monitoring.

---

## 5. Conclusion

This quantitative comparative review of 1,440 heart-system/cardiac-involvement TCM syndrome entries provides the first fully frequency-anchored synthesis of the domain's diagnostic and therapeutic architecture. Three principal conclusions emerge.

First, the **diagnostic architecture** is dominated by a triad of palpitations (40.9%), insomnia with excessive dreaming (20.8%), and vexation with insomnia (13.9%), underpinned by a quantitative asymmetry of heat/deficiency-heat pathology (359 entries) over cold/yang-deficiency pathology (285 entries) at a ratio of approximately 1.26 : 1. This asymmetry refines the classical narrative and establishes heat-pathology as the primary therapeutic target in this cohort.

Second, the **pathogenesis dynamics** are organized around two dominant axes: the vertical Heart-Kidney axis (22.1% cumulative transmission) and the vascular stasis axis (19.8% cumulative transmission), with a critical collapse endpoint (9.8%). Heart-Kidney Non-Interaction is simultaneously the top transmission target (19.2%) and the top confounding syndrome (23.3%), constituting a diagnostic double hazard that mandates specific differential safeguards.

Third, the **therapeutic architecture** is anchored by *Coptidis Rhizoma* (53.5%), *Ziziphi Spinosae Semen* (43.8%), and *Rehmanniae Radix* (43.6%)—a trio combining heat-clearing, spirit-calming, and yin-nourishing actions—and by *Tianwang Buxin Dan* (14.3%) and *Huanglian Ejiao Tang* (12.0%) as the leading formulas. Acupuncture is anchored by Shenmen (HT 7), Xinshu (BL 15), and Neiguan (PC 6), with prominent Kidney-axis support from Yongquan (KI 1) and Taixi (KI 3).

Together, these findings convert expert consensus into a reproducible, quantitative framework. The three self-contained vector diagrams and the risk-stratified decision algorithm provide immediately applicable tools for clinical practice, education, and computational decision support. Future research should validate the extracted mapping rules with prospective, multimodal cohorts integrating tongue imaging, pulse waveform analysis, and biomedical biomarkers, thereby advancing the standardization and internationalization of quantitative TCM syndrome diagnostics in cardiovascular medicine.

---

*Data availability:* All statistics reported in this review are derived from the anonymized aggregated TCM syndrome database (domain: Syndrome; stratum: heart-system disorders with cardiac involvement; N = 1,440). No individual-level data were used or generated.

*Conflicts of interest:* The author declares no conflicts of interest.