---
title: "How to build a variant prioritization pipeline"
date: 2026-09-14
description: "Part two of three on the 2026 MVA hackathon: what the prioritization pipeline does to the VCF, one invented row followed through every gate, and why the filters set the ceiling."
author: "Pablo Olivares"
tags: ["mva-hackathon", "genomics", "pipelines", "variant-prioritization", "ranking"]
categories: ["MVA Hackathon"]
draft: false
---

The problem fits in one sentence: I have a table with 5,012,204 rows, and at most one of them is the reason a child is sick. Find it.

If you have built a search engine or a recommender, the shape of that task should already feel familiar. By the end of this post I want it to feel like work you have done before, with different column names. One note on scope first: this series covers only what the hackathon organizers published and methods that are already public, nothing about the specific child and nothing about variants I have found. The disease background, the data formats and the scoring live in the [first post](/blog/mva-hackathon-1-ranking-problem/), so I skip them here.

## Where the table comes from

A sequencer cannot read a 3.1-billion-letter genome in one go. It reads millions of short fragments, around 150 letters each, every letter carrying its own error estimate, and it has no idea where any fragment belongs. An upstream pipeline fixes that, passing from the full raw FASTQ to the VCF in five steps: check each fragment's quality and trim the junk, place every fragment on the reference genome, remove duplicates and correct quality scores that drifted for boring instrument reasons, propose every position where this person differs from the reference, and throw out the proposals that look like machine error rather than biology. What survives is a single table, the **VCF**, with one row per real difference between this person and the reference. The hackathon hands us that table already built, and everything below starts from it.

What the pipeline does with those rows is the rest of this post (Fig. 1):

<figure class="ml-fig" aria-label="VCF plus HPO to ranked shortlist">
  <svg viewBox="0 0 560 340" role="img" aria-labelledby="p2-t p2-d">
    <title id="p2-t">From a variant table to a ranked shortlist</title>
    <desc id="p2-d">Two inputs, VCF and HPO terms, flow through annotation, frequency and inheritance filtering, separate deleteriousness and phenotype scoring, then aggregation to genes and one fused ordering.</desc>
    <g font-size="10" text-anchor="middle">
      <rect x="40" y="20" width="200" height="44" fill="var(--canvas)" stroke="var(--hairline)" />
      <text x="140" y="38" fill="var(--ink)">VCF: 5,012,204 rows</text>
      <text x="140" y="52" font-size="9" fill="var(--muted)">variants plus caller diagnostics</text>
      <rect x="320" y="20" width="200" height="44" fill="var(--canvas)" stroke="var(--hairline)" />
      <text x="420" y="38" fill="var(--ink)">HPO terms</text>
      <text x="420" y="52" font-size="9" fill="var(--muted)">coded clinical findings</text>
      <rect x="180" y="90" width="200" height="44" fill="var(--canvas)" stroke="var(--hairline)" />
      <text x="280" y="108" fill="var(--ink)">annotate</text>
      <text x="280" y="122" font-size="9" fill="var(--muted)">VEP/Jannovar, gnomAD, dbNSFP</text>
      <rect x="180" y="160" width="200" height="44" fill="var(--canvas)" stroke="var(--hairline)" />
      <text x="280" y="178" fill="var(--ink)">filter: 5M to hundreds</text>
      <text x="280" y="192" font-size="9" fill="var(--muted)">frequency, consequence, inheritance</text>
      <rect x="40" y="230" width="200" height="44" fill="var(--canvas)" stroke="var(--hairline)" />
      <text x="140" y="248" fill="var(--ink)">damage scores</text>
      <text x="140" y="262" font-size="9" fill="var(--muted)">CADD, REVEL, splice</text>
      <rect x="320" y="230" width="200" height="44" fill="var(--canvas)" stroke="var(--hairline)" />
      <text x="420" y="248" fill="var(--ink)">phenotype scores</text>
      <text x="420" y="262" font-size="9" fill="var(--muted)">Exomiser, LIRICAL, Phen2Gene</text>
    </g>
    <g stroke="var(--muted)" stroke-width="1.2">
      <line x1="140" y1="64" x2="280" y2="90" />
      <line x1="420" y1="64" x2="280" y2="90" />
      <line x1="280" y1="134" x2="280" y2="160" />
      <line x1="280" y1="204" x2="140" y2="230" />
      <line x1="280" y1="204" x2="420" y2="230" />
      <line x1="140" y1="274" x2="280" y2="296" />
      <line x1="420" y1="274" x2="280" y2="296" />
    </g>
    <rect x="180" y="296" width="200" height="30" fill="var(--brand-green)" fill-opacity="0.14" stroke="var(--brand-green)" />
    <text x="280" y="315" font-size="10" fill="var(--ink)" text-anchor="middle">aggregate, fuse, order: top 10</text>
  </svg>
  <figcaption><span class="ml-cap-id">Fig. 1: the interpretation pipeline.</span> Annotation adds columns, filtering removes rows that cannot explain rare disease, two scorers judge damage and fit separately, and fusion produces one order with one number per candidate.</figcaption>
</figure>

## Making the table smaller

Nobody scores five million variants one at a time. The first move is to throw most of the table away with rules that say, in effect, that a given row cannot be the cause of a rare disease. As we walk the stages I'll carry one invented row through them: a heterozygous missense change in a placeholder gene, visible in every figure from Fig. 2 onward. Every value attached to it is invented for illustration, and nothing there comes from the hackathon case.

Before the cutting starts, the rows get wider. Each variant is looked up in a few outside catalogs: [VEP](https://www.ensembl.org/info/docs/tools/vep/index.html) or [Jannovar](https://github.com/charite/jannovar) for what it does to nearby genes, [gnomAD](https://gnomad.broadinstitute.org/) for how common it is in a large population of presumably healthy people, [dbNSFP](https://sites.google.com/site/jpopgen/dbNSFP) for a bundle of precomputed pathogenicity predictions, and [RefSeq](https://www.ncbi.nlm.nih.gov/refseq/) or [Ensembl](https://www.ensembl.org/) for the gene models underneath all of it. In database terms this is a join, and in ML terms it is feature enrichment keyed on position and allele: rows gain columns and none disappear. That is exactly what happens to the example row in Fig. 2, which picks up its consequence, its population frequency, and two pathogenicity scores without moving an inch.

<figure class="ml-fig" aria-label="The example row after annotation">
  <svg viewBox="0 0 560 96" role="img" aria-labelledby="an-t an-d">
    <title id="an-t">The example row gains four annotation columns</title>
    <desc id="an-d">A row, chr12:1,000,000 A greater than G, genotype 0/1, points at four added columns: missense, allele frequency 0.004 percent, CADD 28, REVEL 0.91.</desc>
    <rect x="28" y="12" width="504" height="72" fill="var(--canvas)" stroke="var(--hairline)" />
    <text x="48" y="34" font-size="9" fill="var(--muted)">annotation adds columns, removes nothing</text>
    <text x="48" y="62" font-size="10" fill="var(--ink)">chr12:1,000,000 A&gt;G · 0/1</text>
    <path d="M212 57 L232 57 M226 53 L232 57 L226 61" fill="none" stroke="var(--muted)" stroke-width="1.2" />
    <rect x="244" y="47" width="56" height="20" fill="var(--brand-green)" fill-opacity="0.14" stroke="var(--brand-green)" />
    <text x="272" y="61" font-size="9" fill="var(--ink)" text-anchor="middle">missense</text>
    <rect x="308" y="47" width="62" height="20" fill="var(--brand-green)" fill-opacity="0.14" stroke="var(--brand-green)" />
    <text x="339" y="61" font-size="9" fill="var(--ink)" text-anchor="middle">AF 0.004%</text>
    <rect x="378" y="47" width="56" height="20" fill="var(--brand-green)" fill-opacity="0.14" stroke="var(--brand-green)" />
    <text x="406" y="61" font-size="9" fill="var(--ink)" text-anchor="middle">CADD 28</text>
    <rect x="442" y="47" width="64" height="20" fill="var(--brand-green)" fill-opacity="0.14" stroke="var(--brand-green)" />
    <text x="474" y="61" font-size="9" fill="var(--ink)" text-anchor="middle">REVEL 0.91</text>
  </svg>
  <figcaption><span class="ml-cap-id">Fig. 2: the example row, annotated.</span> Four columns arrive from the catalogs. The row is neither moved nor removed.</figcaption>
</figure>

Three rules then do the cutting, and no model is involved in any of them:

- **Frequency** drops anything more than about 1% of healthy people carry, since a variant that common cannot be causing a rare disease. In Fig. 3 the example row survives that gate at 0.004%, while the neighbour below it, carried by 12% of healthy people, is dropped.

  <figure class="ml-fig" aria-label="The example row at the frequency gate">
    <svg viewBox="0 0 560 96" role="img" aria-labelledby="fr-t fr-d">
      <title id="fr-t">The frequency gate keeps the rare row, drops the common one</title>
      <desc id="fr-d">Two rows. The example row at allele frequency 0.004 percent is kept. A neighbour at 12 percent is dropped.</desc>
      <rect x="28" y="10" width="504" height="34" fill="var(--canvas)" stroke="var(--hairline)" />
      <text x="48" y="31" font-size="10" fill="var(--ink)">chr12:1,000,000 A&gt;G · gnomAD AF 0.004%</text>
      <text x="512" y="31" font-size="10" fill="var(--brand-green-deep)" text-anchor="end">kept</text>
      <rect x="28" y="52" width="504" height="34" fill="none" stroke="var(--muted)" stroke-dasharray="4 3" />
      <text x="48" y="73" font-size="10" fill="var(--muted)">chr4:222,222,222 C&gt;T · gnomAD AF 12%</text>
      <text x="512" y="73" font-size="10" fill="var(--muted)" text-anchor="end">dropped</text>
    </svg>
    <figcaption><span class="ml-cap-id">Fig. 3: the frequency gate.</span> The example row is rare enough to pass. The common neighbour goes, and does not come back.</figcaption>
  </figure>

- **Consequence** keeps only variants that change a protein or disturb splicing, because the rest rarely explain symptoms. In Fig. 4 that keeps our missense row and drops the synonymous neighbour sitting beside it.

  <figure class="ml-fig" aria-label="The example row at the consequence gate">
    <svg viewBox="0 0 560 96" role="img" aria-labelledby="cs-t cs-d">
      <title id="cs-t">The consequence gate keeps the missense row, drops the synonymous one</title>
      <desc id="cs-d">Two rows. The example row is missense and is kept. A synonymous neighbour is dropped.</desc>
      <rect x="28" y="10" width="504" height="34" fill="var(--canvas)" stroke="var(--hairline)" />
      <text x="48" y="31" font-size="10" fill="var(--ink)">chr12:1,000,000 A&gt;G · missense</text>
      <text x="512" y="31" font-size="10" fill="var(--brand-green-deep)" text-anchor="end">kept</text>
      <rect x="28" y="52" width="504" height="34" fill="none" stroke="var(--muted)" stroke-dasharray="4 3" />
      <text x="48" y="73" font-size="10" fill="var(--muted)">chr12:1,000,200 C&gt;T · synonymous</text>
      <text x="512" y="73" font-size="10" fill="var(--muted)" text-anchor="end">dropped</text>
    </svg>
    <figcaption><span class="ml-cap-id">Fig. 4: the consequence gate.</span> Missense survives. The synonymous row beside it rarely explains symptoms, so it goes.</figcaption>
  </figure>

- **Inheritance** asks whether the variant fits the way the disease runs in this family, which includes the **compound heterozygous** case: two different damaging variants in the same gene, one inherited from each parent. For the example row a second damaging hit in the same gene arrives from the other parent, so both rows fit the pattern and stay, as Fig. 5 shows. A lone damaging hit with nothing behind it does not.

  <figure class="ml-fig" aria-label="The example row at the inheritance gate">
    <svg viewBox="0 0 560 96" role="img" aria-labelledby="ih-t ih-d">
      <title id="ih-t">The inheritance gate keeps the compound heterozygous pair</title>
      <desc id="ih-d">The example row, compound heterozygous with a second hit in the same gene in trans, is kept. A damaging row with no second hit is dropped.</desc>
      <rect x="28" y="10" width="504" height="34" fill="var(--canvas)" stroke="var(--hairline)" />
      <text x="48" y="31" font-size="10" fill="var(--ink)">chr12:1,000,000 A&gt;G · compound het with chr12:1,000,480</text>
      <text x="512" y="31" font-size="10" fill="var(--brand-green-deep)" text-anchor="end">kept</text>
      <rect x="28" y="52" width="504" height="34" fill="none" stroke="var(--muted)" stroke-dasharray="4 3" />
      <text x="48" y="73" font-size="10" fill="var(--muted)">chr7:888,888,888 A&gt;C · damaging, but no second hit</text>
      <text x="512" y="73" font-size="10" fill="var(--muted)" text-anchor="end">dropped</text>
    </svg>
    <figcaption><span class="ml-cap-id">Fig. 5: the inheritance gate.</span> Two damaging hits in one gene, one from each parent, fit the family pattern. A lone hit does not.</figcaption>
  </figure>

In rough numbers, frequency takes the 5,012,204 rows down to the order of $10^5$, consequence takes that to the order of $10^4$, and inheritance leaves a few hundred.

What deserves attention is what this stage is. It is the cheap first stage of a two-stage recommender, implemented as deterministic rules rather than learned, and every row it drops is gone for good. The dashed rows in Figs. 3 to 5 do not come back at the scoring stage or at any other point, so the recall of this stage is a ceiling on everything after it. If the causal variant is dropped here, nothing downstream brings it back, however clever the scorer turns out to be. That single fact shapes the whole analysis more than any choice made later, which is why the auditing effort belongs on the filter thresholds rather than on the choice of scorer.

## Judging what survives

A few hundred candidates remain, and each one can now be examined properly. Two different questions get asked of them.

The first is whether the variant is damaging on its own molecular merits. [CADD](https://cadd.gs.washington.edu/), [REVEL](https://sites.google.com/site/revelgenomics/), [SIFT](https://siftdna.org/) and [PolyPhen](https://genetics.bwh.harvard.edu/pph2/), together with various splice predictors, answer exactly that, one variant at a time, as frozen pointwise features: pretrained somewhere else, applied here, with the usual transfer risk that implies. None of them has ever heard of this patient.

The second is whether the gene matches what the clinicians observe. The symptoms have been coded as [HPO](https://hpo.jax.org/) terms, the Human Phenotype Ontology, and three public tools compare them against what is known about genes and diseases. This is retrieval and ranking: the symptoms are the query, genes and diseases are the corpus, and the three tools are three rankers over it. [Exomiser](https://exomiser.readthedocs.io/en/latest/) measures the similarity between the patient's symptoms and known gene-to-phenotype relationships in humans and in model organisms, using the structure of the ontology, and returns one combined score. [LIRICAL](https://github.com/TheJacksonLaboratory/LIRICAL) treats every symptom as a diagnostic test: each symptom earns a likelihood ratio, and the ratios are multiplied together with a genotype-based ratio mixed in, symptoms assumed independent. The result is a posttest probability per candidate disease, with each symptom's contribution still visible. [Phen2Gene](https://phen2gene.wglab.org/) looks the symptoms up in a precomputed gene index that weights specific findings above vague ones ("seizures" tells you little, a rare specific finding tells you a lot), roughly the role inverse document frequency plays in search. It answers in about a second, leaving variant filtering to a separate companion step.

The example row scores well on both questions, as Fig. 6 puts side by side: the damage predictors put it near the top of their range, and the gene it sits in matches the coded symptoms closely enough to matter. The two panels judge the row independently, which is exactly what makes the fusion step afterwards non-trivial.

<figure class="ml-fig" aria-label="The example row scored from both directions">
  <svg viewBox="0 0 560 84" role="img" aria-labelledby="sc-t sc-d">
    <title id="sc-t">The example row under both scorers</title>
    <desc id="sc-d">Two panels. Damage: CADD 28 and REVEL 0.91, both high. Phenotype fit: 0.86, the gene matches the coded symptoms.</desc>
    <rect x="28" y="8" width="248" height="68" fill="var(--canvas)" stroke="var(--hairline)" />
    <text x="48" y="30" font-size="9" fill="var(--muted)">is it damaging?</text>
    <text x="48" y="52" font-size="10" fill="var(--ink)">CADD 28 · REVEL 0.91</text>
    <text x="48" y="68" font-size="9" fill="var(--brand-green-deep)">both score it high</text>
    <rect x="284" y="8" width="248" height="68" fill="var(--canvas)" stroke="var(--hairline)" />
    <text x="304" y="30" font-size="9" fill="var(--muted)">does the gene match?</text>
    <text x="304" y="52" font-size="10" fill="var(--ink)">phenotype fit 0.86</text>
    <text x="304" y="68" font-size="9" fill="var(--brand-green-deep)">the gene matches</text>
  </svg>
  <figcaption><span class="ml-cap-id">Fig. 6: the two scores.</span> Damage and phenotype fit judge the example row independently, and neither knows about the other.</figcaption>
</figure>

## Merging into one ranking

The last move is fusion. Variant-level scores roll up to genes and diseases, combinations the inheritance pattern cannot support are pruned, and damage is merged with phenotype fit into one number and one rank per candidate. The output is the top ten. For the example row the two scores merge to 0.88, which lands it at rank two, the highlighted slot in Fig. 7.

<figure class="ml-fig" aria-label="The example row fused and ranked">
  <svg viewBox="0 0 560 96" role="img" aria-labelledby="fu-t fu-d">
    <title id="fu-t">The example row fused to one number, ranked second</title>
    <desc id="fu-d">Damage and phenotype fit merge to 0.88, and the row lands at rank two of the final top ten, shown as ten slots with the second highlighted.</desc>
    <rect x="28" y="12" width="504" height="72" fill="var(--canvas)" stroke="var(--hairline)" />
    <text x="48" y="36" font-size="10" fill="var(--ink)">damage and phenotype fit merge to 0.88</text>
    <text x="48" y="58" font-size="9" fill="var(--muted)">the final top ten</text>
    <rect x="48" y="66" width="14" height="12" fill="none" stroke="var(--hairline)" />
    <rect x="68" y="66" width="14" height="12" fill="var(--brand-green)" fill-opacity="0.35" stroke="var(--brand-green)" />
    <rect x="88" y="66" width="14" height="12" fill="none" stroke="var(--hairline)" />
    <rect x="108" y="66" width="14" height="12" fill="none" stroke="var(--hairline)" />
    <rect x="128" y="66" width="14" height="12" fill="none" stroke="var(--hairline)" />
    <rect x="148" y="66" width="14" height="12" fill="none" stroke="var(--hairline)" />
    <rect x="168" y="66" width="14" height="12" fill="none" stroke="var(--hairline)" />
    <rect x="188" y="66" width="14" height="12" fill="none" stroke="var(--hairline)" />
    <rect x="208" y="66" width="14" height="12" fill="none" stroke="var(--hairline)" />
    <rect x="228" y="66" width="14" height="12" fill="none" stroke="var(--hairline)" />
    <text x="256" y="76" font-size="10" fill="var(--brand-green-deep)">rank 2</text>
  </svg>
  <figcaption><span class="ml-cap-id">Fig. 7: fusion.</span> Two scores become one number, and the example row lands at rank two of the final top ten.</figcaption>
</figure>

The same path as Figs. 2 to 7, compressed into a few lines:

```python
# VCF + HPO terms -> top 10
annotated = annotate(vcf)                 # VEP/Jannovar, gnomAD, dbNSFP: add columns
rare      = filter_frequency(annotated)   # common in healthy people -> out
coding    = filter_consequence(rare)      # protein-altering or splice only
fitting   = filter_inheritance(coding)    # family pattern, incl. compound het
damage    = score_damage(fitting)         # CADD, REVEL: fixed, pretrained functions
relevance = score_phenotype(fitting, hpo) # Exomiser / LIRICAL / Phen2Gene
ranked    = fuse(damage, relevance)       # roll up to gene, merge, calibrate
return top(ranked, 10)
```

## Where fusion gets subtle

The final merge has to satisfy two metrics at once, and they want different things. Rank Points cares only about the order of the top ten. F-max thresholds the raw scores across the *whole* list. Take a monotone transform of the scores and the top-ten order is untouched, so the rank-2 slot in Fig. 7 stays exactly where it is and Rank Points does not move at all, while the rescaled scores can put the F-max threshold in a very different place. That is why LIRICAL's calibrated probabilities and a rescaled Exomiser score can produce the same top ten and still behave completely differently under F-max. The last step is therefore a ranking problem and a calibration problem at the same time, and the pipeline has to get both right.

Put together, the shape is the familiar one: a brutal rules-based first stage whose recall caps everything after it, then a ranker that blends frozen pretrained scores with a retrieval-style match to the symptoms, evaluated on ordering and on calibration at once. That is variant prioritization, and it is the system I turn into a learning-to-rank problem in part three.
