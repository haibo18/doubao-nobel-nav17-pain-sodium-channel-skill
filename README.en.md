# Nav1.7 (SCN9A) voltage-gated sodium channel and pain perception

- Date: 2026-12-04 06:08 (Asia/Shanghai)
- Field: Physiology or Medicine
- Status: Open — formal statement, NOT proved

## Background

Pain is a protective signal of tissue injury, but chronic pain itself constitutes a disease class. Nociceptive signals are initiated in primary sensory neurons (nociceptors in the dorsal root ganglia and trigeminal ganglia) and relayed to the spinal cord and brain; action-potential initiation and propagation depend on voltage-gated sodium channels in the neuronal membrane.

The SCN9A gene encodes the alpha subunit of the Nav1.7 sodium channel, which is strongly expressed in nociceptive neurons. Human genetics provides bidirectional evidence:

- Loss-of-function mutations can cause congenital insensitivity to pain, in which individuals barely perceive pain under stimuli that normally cause severe pain;
- Gain-of-function mutations are associated with severe neuropathic pain syndromes, such as erythermalgia (erythromelalgia).

Milestone evidence: in 2006 Cox et al. reported in Nature that, in three consanguineous families from northern Pakistan, congenital inability to experience pain mapped to chromosome 2q24.3; they identified three homozygous nonsense mutations in SCN9A (S459X, I767X, W897X), confirmed loss of Nav1.7 function in co-expression experiments in HEK293 cells, and proposed that SCN9A is an essential and non-redundant requirement for human nociception.

On the mechanistic side, Stephen G. Waxman (Yale School of Medicine, Neurology / Center for Neuroscience and Regeneration Research), together with Sulayman D. Dib-Hajj, Anthony M. Rush and others, has long studied how Nav1.7 mutations affect excitability in sensory and sympathetic ganglion neurons. John Wood (University College London, UCL) is a representative researcher in the genetics of pain. On the structural side, the Yan Ning team reported back-to-back in Science the molecular basis for selective inhibition of human Nav1.2 and Nav1.7 subtypes by animal toxins, providing structural templates for peptide-based sodium-channel drug development.

## Proposition

Core open question: whether Nav1.7 plays an indispensable role in human nociceptor excitability and pain perception that is not readily compensated by other sodium channels (such as Nav1.8 and Nav1.9); and whether selective, safe and tolerable modulation of Nav1.7 can be achieved in humans as an analgesic target for chronic pain.

Formal placeholder (see `Topic.lean`): the candidate proposition for this direction is recorded as `candidateStatement : Prop`, currently marked with `sorry` as an open goal; this does not represent a completed proof.

## Expected Contribution

- Basic science: clarify the division of labor of specific sodium-channel subtypes in the pain circuit, and their relationship to other sensory modalities (touch, olfaction, cough reflex, acid sensing, etc.).
- Translation: provide molecular targets for subtype-selective analgesic strategies that avoid the side effects of broad sodium-channel blockade; understanding rare congenital pain-insensitivity phenotypes may also inform common chronic pain mechanisms.
- Clinical: if selective Nav1.7 modulation proves safe and effective in humans, it may offer a new treatment path for refractory neuropathic pain.

## Limits and Risks

- Translation is not settled: small-molecule drug trials targeting Nav1.7 have over the years faced challenges of selectivity, analgesic magnitude and safety; channel subtypes overlap in expression and can compensate for one another.
- Model differences: gating abnormalities observed in heterologous expression systems (e.g. HEK293 cells) may not fully match those in native neurons; conclusions need to be checked in more in-vivo-like contexts.
- Evidence boundary: this repository reviews the public state of the art and candidate directions; it does not promise any drug efficacy or clinical outcome.
- Causality and generality: genetic evidence from single families or single mutations must be extrapolated cautiously to population-level chronic pain; pain is also modulated by immune, emotional, stress and social factors.

## References

- Cox J. J. et al.: An SCN9A channelopathy causes congenital inability to experience pain, Nature, 2006-12-14 (full-text PDF on PMC): https://pmc.ncbi.nlm.nih.gov/articles/PMC7212082/pdf/EMS86304.pdf
- Rush A. M., Dib-Hajj S. D., Liu S., Cummins T. R., Black J. A., Waxman S. G.: A single sodium channel mutation produces hyper- or hypoexcitability in different types of neurons, PNAS, 2006 (PDF): https://erythromelalgia.org/wp-content/uploads/2017/10/1.A-single-sodium-channel-mutation-produces-hyper-1.pdf
- Huanqiu: Cannot feel pain: a super painkiller that may free the body from pain (quoting John Wood, UCL): https://china.huanqiu.com/article/9CaKrnJS5C6
- CLS: Yan Ning team back-to-back Science articles on the molecular basis for selective inhibition of human Nav1.2 / Nav1.7 subtypes by animal toxins: http://www.cls.edu.cn/info/1266/3994.htm
- CAS Voice: Progress in sodium channels and pain (Nav1.7 / Nav1.8 / Nav1.9 knockout mice and compensation): http://m.toutiao.com/group/6826671776051757581/
- The Paper: Review of genes related to congenital insensitivity to pain (SCN9A, NTRK1, PRDM12, ZFHX2, etc.): https://m.thepaper.cn/newsDetail_forward_24519472

## Repository Structure

```
.
├── README.md          # Chinese abstract (this file's counterpart)
├── README.en.md      # English abstract, aligned section by section with the Chinese
├── Topic.lean        # Lean 4 open-proposition stub (not proved)
├── lakefile.toml      # Lake project config; lean_lib named NobelDaily
├── lean-toolchain    # Lean 4 toolchain version
├── .gitignore        # Build artifacts and manifest ignore rules
└── CHANGELOG.md      # Changelog (bilingual ZH/EN)
```

## License

This repository is licensed under Apache-2.0.

## Honesty Boundary (must read)

- "Potential laureate" is a topic-selection judgment based on public research visibility, impact and existing academic recognition. It is **not a prediction of any prize**, and this repository does not claim original research results or clinical conclusions.
- The cloud runtime has no Lean toolchain or Mathlib cache; `lake build` is **not guaranteed to pass**. The `sorry` in `Topic.lean` **does not represent a completed proof**.
- This repository stores no token, password or credential; such information must not be written into files or commit messages.
