# Ferroptosis: Iron-Dependent Lipid-Peroxidation Regulated Cell Death

- Date: 2026-12-07 02:10 (Asia/Shanghai)
- Field: Physiology or Medicine (cell death and redox biology / chemical biology)
- Status: Open — formal statement, NOT proved
- Associated researchers: Scott J. Dixon (Stanford), Brent R. Stockwell (Columbia University), Marcus Conrad (Helmholtz Munich / TUM), Wan Seok Yang, et al.

## Background

Ferroptosis is a form of regulated cell death driven by iron-dependent lipid peroxidation, morphologically, biochemically and genetically distinct from apoptosis, unregulated necrosis, necroptosis and autophagy. The concept and term were formally introduced by Dixon, Stockwell and colleagues in 2012: in a screen using the RAS-selective lethal small molecule erastin, they observed an iron-dependent non-apoptotic death that was suppressed by iron chelators and antioxidants but not by conventional apoptosis/necrosis/autophagy inhibitors, and named it ferroptosis; they also identified the small molecule ferrostatin-1 as a potent inhibitor of the process.

Mechanistically, ferroptosis is governed by two coupled axes:

1. Antioxidant defense axis (negative regulation): the cystine/glutamate antiporter system xc- (SLC7A11–SLC3A2) imports cystine for synthesis of cysteine and glutathione (GSH); glutathione peroxidase 4 (GPX4) uses GSH as a cofactor to reduce phospholipid hydroperoxides to non-toxic phospholipid alcohols. GPX4 inactivation or GSH depletion removes the brake on lipid peroxidation.
2. Peroxidation and iron axis (positive regulation): PUFA-containing phospholipids are enriched in membranes by enzymes such as ACSL4 and LPCAT3 and are susceptible to oxidation by lipoxygenases (LOX) and other pathways; the labile iron pool (supplied via transferrin/transferrin receptor, ferritinophagy and other routes) generates reactive oxygen species through the Fenton reaction, amplifying the phospholipid peroxidation chain reaction.

Milestone evidence includes:

- 2012 naming paper: Dixon SJ, Lemberg KM, Lamprecht MR, Skouta R, Zaitsev EM, Gleason CE, Patel DN, Bauer AJ, Cantley AM, Yang WS, Morrison III B, Stockwell BR. Ferroptosis: An Iron-Dependent Form of Nonapoptotic Cell Death. Cell. 2012;149(5):1060–1072. DOI: 10.1016/j.cell.2012.03.042.
- Central GPX4 regulation: Yang WS, SriRamaratnam R, Welsch ME, Shimada K, Skouta R, Viswanathan VS, Cheah JH, Clemons PA, Shamji AF, Clish CB, Brown LM, Girotti AW, Cornish VW, Schreiber SL, Stockwell BR. Regulation of Ferroptotic Cancer Cell Death by GPX4. Cell. 2014;156(1–2):317–331. Using targeted metabolomics and chemoproteomics, this work showed that RSL3 directly and covalently inhibits GPX4; GPX4 overexpression or knockdown modulates lethality induced by a panel of ferroptosis inducers. Profiling 177 cancer cell lines found diffuse large B-cell lymphoma and renal cell carcinoma to be particularly sensitive to GPX4-regulated ferroptosis, and inducers slowed tumor growth in xenograft mouse models.
- Earlier clues: in 2008, Conrad and colleagues reported that genetic inactivation of GPX4 triggered a lipid-peroxidation non-apoptotic death suppressible by alpha-tocopherol (vitamin E), pointing to an independent oxidative death pathway controlled by GPX4.

The direction attracts translational interest in cancer (inducing ferroptosis to eliminate resistant or hard-to-treat tumors), neurodegeneration, ischemia-reperfusion injury and organ fibrosis. Note: as of this survey, no Lasker Award, Breakthrough Prize or Clarivate Citation Laureate award was found publicly granted to researchers in this field; publicly listed honors are mostly regional/society-level awards (for example, Conrad received the 2024 ECDO Excellence Award, the 2024 Galenus-von-Pergamon-Preis and the 2025 Paul-Martini-Preis).

## Proposition

The core open problem: under a given cellular state, is ferroptosis determined by the balance between the antioxidant defense available along the system xc- cystine import to GSH synthesis to GPX4 phospholipid-peroxide reduction route, and the peroxidation load set by PUFA-phospholipid substrate enrichment, the labile iron pool and LOX/radical chain reactions; and once the defense axis falls below a threshold, does lipid peroxidation irreversibly progress to plasma-membrane damage and cell death.

Formally this can be stated as a threshold judgement: let antioxidant defense level be A (GSH availability, GPX4 activity, etc.) and peroxidation load be L (PUFA-phospholipid abundance, labile iron pool, LOX activity, etc.); ferroptosis tends to trigger when L/A exceeds a critical threshold. This repository registers the qualitative proposition only as a Lean 4 open-conjecture stub; it does not claim a provable mathematical model or theorem.

## Expected Contribution

- Basic biology: to clarify a regulated death pathway independent of caspase apoptosis, gasdermin pyroptosis and necroptosis, and its coupling with metabolism, iron homeostasis and redox signaling.
- Cancer therapy: to explore ferroptosis-inducing strategies targeting GPX4, system xc-, ACSL4, iron metabolism and other nodes, for apoptosis-resistant or hard-to-treat tumors; to understand tissue- and cancer-specific ferroptosis sensitivity.
- Tissue protection: to evaluate lipid-peroxidation inhibitors of the ferrostatin-1 class or iron-chelation strategies in conditions of excessive cell death such as neurodegeneration, ischemia-reperfusion and fibrosis.
- Methodology: to establish biochemical and genetic criteria that distinguish ferroptosis from other death forms (iron dependence, lipid ROS, lack of blockade by caspase/gasdermin pathway inhibitors, etc.).

## Limits and Risks

- The molecular network of ferroptosis is still evolving: parallel defense axes beyond GPX4 have been reported, including FSP1/CoQ10, GCH1/BH4 and DHODH; a single GPX4-centric model cannot explain all sensitivity.
- In vivo and clinical evidence remains limited: most mechanistic conclusions come from cell lines and mouse models; druggable probes such as RSL3 have limited solubility and unfavorable ADME properties, and clinical translation remains to be validated.
- The threshold model is qualitative; there is as yet no unified, quantifiable criterion for ferroptosis across physiological and pathological conditions, and crosstalk and interconversion exist between ferroptosis and other death forms.
- The promising-for-recognition judgment in this repository is based on public research heat, milestone papers and translational impact; it is not a prize prediction and does not represent original research findings.

## References

1. Dixon SJ, Lemberg KM, Lamprecht MR, et al. Ferroptosis: An Iron-Dependent Form of Nonapoptotic Cell Death. Cell. 2012;149(5):1060–1072. DOI: 10.1016/j.cell.2012.03.042. https://doi.org/10.1016/j.cell.2012.03.042
2. Yang WS, SriRamaratnam R, Welsch ME, et al. Regulation of Ferroptotic Cancer Cell Death by GPX4. Cell. 2014;156(1–2):317–331. PubMed: 24439385. https://pubmed.ncbi.nlm.nih.gov/24439385/ ; full text: https://www.cell.com/cell/fulltext/S0092-8674(13)01544-4
3. Stockwell BR, et al. Ferroptosis turns 10: Emerging mechanisms, physiological functions, and therapeutic applications. Cell. 2022. Full text: https://www.cell.com/cell/fulltext/S0092-8674(22)00708-5 ; PMC: https://pmc.ncbi.nlm.nih.gov/articles/PMC9273022/
4. Targeting Ferroptosis to Iron Out Cancer. Cancer Cell. 2019. https://www.cell.com/cancer-cell/fulltext/S1535-6108(19)30197-7
5. Helmholtz Munich: Award-Winning Ferroptosis Expert Marcus Conrad (institutional and public award record). https://www.helmholtz-munich.de/en/newsroom/news-all/artikel/award-winning-ferroptosis-expert-marcus-conrad
6. Stanford Profiles: Scott Dixon. https://profiles.stanford.edu/scott-dixon
7. The Dixon Laboratory, Stanford: People. https://www.dixonlaboratory.com/people
8. Stockwell Laboratory, Columbia University (2022 review PDF). https://stockwelllab.fas.columbia.edu/sites/default/files/content/Publications/Stockwell_Cell_2022.pdf

## Repository Structure

- README.md: Chinese summary.
- README.en.md: English version aligned section by section with the Chinese README.
- Topic.lean: Lean 4 open-conjecture stub (namespace NobelDaily; candidateStatement / candidate, sorry marks the open goal).
- lakefile.toml: Lake project configuration; the lean_lib is named NobelDaily.
- lean-toolchain: pinned Lean 4 toolchain version.
- .gitignore: ignores build artifacts and manifest files.
- CHANGELOG.md: version history (bilingual).

## License

This repository is released under the Apache-2.0 license. Its content is a public-topic survey and formal placeholder; it does not constitute medical advice or treatment guidance.

## Honesty Boundary

- Promising-for-recognition is a topic-selection judgment based on public heat, milestone papers and established impact; it is not a prize prediction and does not represent original research findings.
- The cloud runtime has no Lean toolchain or Mathlib cache installed; lake build is not guaranteed to pass, and sorry in Topic.lean does not mean a completed proof.
- This repository does not store or commit any credentials, token or password; external writes rely on the GitHub OAuth login state.
