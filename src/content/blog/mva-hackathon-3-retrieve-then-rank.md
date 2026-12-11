---
title: "Learning to rank for variant prioritization"
date: 2026-12-08
description: "Part three of three on the MVA hackathon: how I reframed variant prioritization as a machine-learning systems problem, built a benchmark from solved cases, and tested retrieval and ranking methods."
author: "Pablo Olivares"
tags: ["mva-hackathon", "genomics", "information-retrieval", "learning-to-rank", "variant-prioritization"]
categories: ["MVA Hackathon"]
draft: false
---

[Post two](/blog/mva-hackathon-2-variant-prioritization/) described a pipeline that annotates a VCF, filters variants, combines phenotype match with pathogenicity evidence, and ranks the survivors. I reframed that pipeline as a machine-learning systems problem. A patient's HPO terms are a query, variants are candidates, and the known causal variant is a relevant result. The system has two jobs: retrieve a candidate pool that retains the causal variant, then rank that pool. If retrieval drops the cause, ranking cannot recover it. If retrieval keeps it, the ranker determines its position.

That framing gives me separate questions to measure. Does retrieval keep the causal variant? Among the candidates it returns, does the ranker put the cause near the top? Do its scores support the threshold-based part of the hackathon metric?

<figure class="ml-fig" aria-label="Candidate generation funnel followed by variant ranking">
  <svg viewBox="0 0 680 320" role="img" aria-labelledby="funnel-title funnel-desc">
    <title id="funnel-title">Candidate generation funnel and ranking stage</title>
    <desc id="funnel-desc">The 5.08 million variant alleles enter a candidate-generation funnel that applies a union of quality, rarity, consequence, ClinVar, and phenotype rules. It returns 79,797 candidates, or 1.6 percent of the VCF. The benchmark retrieval recall is 96.3 percent for grade-3 causal variants. CatBoost YetiRank orders the candidates with 21 features, then isotonic calibration produces scores. Held-out ranking metrics are NDCG at 10 of 0.946 and F-max of 0.768.</desc>
    <text x="162" y="24" text-anchor="middle" font-size="10" letter-spacing="0.08em" fill="var(--muted)">INPUT</text>
    <text x="162" y="43" text-anchor="middle" font-size="14" fill="var(--ink)">5.08M variant alleles</text>
    <path d="M24 56 H300 L246 194 H78 Z" fill="var(--brand-green)" fill-opacity="0.10" stroke="var(--brand-green-deep)" stroke-width="1.2" />
    <g text-anchor="middle">
      <text x="162" y="82" font-size="9" letter-spacing="0.08em" fill="var(--brand-green-deep)">STAGE 1</text>
      <text x="162" y="108" font-size="14" fill="var(--ink)">Candidate generation</text>
      <text x="162" y="132" font-size="10" fill="var(--muted)">union of rules</text>
      <text x="162" y="154" font-size="9" fill="var(--ink)">quality · rarity · consequence</text>
      <text x="162" y="171" font-size="9" fill="var(--ink)">ClinVar · phenotype overlap</text>
    </g>
    <path d="M78 194 H246 L229 222 H95 Z" fill="var(--brand-green)" fill-opacity="0.16" stroke="var(--brand-green-deep)" stroke-width="1.2" />
    <rect x="66" y="228" width="192" height="68" fill="var(--canvas)" stroke="var(--hairline-strong)" />
    <g text-anchor="middle">
      <text x="162" y="249" font-size="12" fill="var(--ink)">79,797 candidates</text>
      <text x="162" y="268" font-size="10" fill="var(--muted)">1.6% of the VCF</text>
      <text x="162" y="286" font-size="10" fill="var(--brand-green-deep)">96.3% grade-3 recall</text>
    </g>
    <line x1="258" y1="262" x2="320" y2="262" stroke="var(--muted)" stroke-width="1.4" />
    <path d="M320 258 L328 262 L320 266 Z" fill="var(--muted)" />
    <rect x="338" y="72" width="314" height="224" fill="var(--canvas)" stroke="var(--hairline-strong)" />
    <text x="358" y="96" font-size="9" letter-spacing="0.08em" fill="var(--brand-green-deep)">STAGE 2 · RANKING</text>
    <text x="358" y="121" font-size="15" fill="var(--ink)">CatBoost YetiRank</text>
    <text x="358" y="141" font-size="10" fill="var(--muted)">21 phenotype, variant, and gene features</text>
    <text x="358" y="165" font-size="9" fill="var(--muted)">rank</text>
    <g fill="var(--brand-green)" fill-opacity="0.6">
      <rect x="392" y="155" width="218" height="9" />
      <rect x="392" y="177" width="176" height="9" />
      <rect x="392" y="199" width="139" height="9" />
    </g>
    <g font-size="9" fill="var(--muted)">
      <text x="371" y="163">1</text>
      <text x="371" y="185">2</text>
      <text x="371" y="207">3</text>
    </g>
    <line x1="358" y1="221" x2="632" y2="221" stroke="var(--hairline)" />
    <text x="358" y="242" font-size="10" fill="var(--muted)">isotonic calibration</text>
    <text x="358" y="270" font-size="11" fill="var(--ink)">NDCG@10 0.946</text>
    <text x="505" y="270" font-size="11" fill="var(--ink)">F-max 0.768</text>
    <text x="338" y="312" font-size="9" fill="var(--muted)">Pool size is from the hackathon VCF. Recall and ranking metrics are from the benchmark.</text>
  </svg>
  <figcaption><span class="ml-cap-id">Fig. 1. Candidate generation followed by ranking.</span> The candidate count comes from the hackathon VCF. Retrieval recall and ranking metrics come from the public benchmark.</figcaption>
</figure>

Filtering before ranking is standard in rare-disease variant prioritization. Exomiser applies per-variant filters for quality, frequency, and consequence before combining phenotype and variant evidence into a ranked output ([filter documentation](https://exomiser.readthedocs.io/en/stable/advanced_analysis.html#variant-filters)). Recent Exomiser and Genomiser recommendations also start with a filtered VCF and measure the trade-off between retaining diagnostic variants and reducing the candidate list ([study](https://link.springer.com/article/10.1186/s13073-025-01546-1)).

I used explicit rules for the same reasons. Their pass conditions are inspectable, I can measure recall before ranking, and they reduce the number of variants the model must score. On the challenge VCF, the rules reduce 5.08 million alleles to 79,797 candidates. On the public benchmark, they retain 96.3% of grade-3 causal variants.

## Building a benchmark from solved cases

To evaluate those questions, I built an offline benchmark from [Phenopacket Store](https://github.com/monarch-initiative/phenopacket-store) release 0.1.27. It contains 10,377 public cases with patient HPO terms and confirmed causal variants. Some cases have more than one causal variant, as in a compound-heterozygous diagnosis, so the number of variant records can exceed the number of cases. After excluding 644 copy-number variant records without GRCh38 coordinates, the benchmark contains 10,810 causal SNV and indel records across 700 genes.

Each case becomes a query with a pool of candidate variants. I add negatives from benign ClinVar variants, common gnomAD variants, and pathogenic ClinVar variants associated with other diseases. Those last examples are hard negatives: pathogenicity alone should not make a variant relevant to a patient's symptoms. I also add synthetic disease queries from ClinVar and OMIM, with some HPO terms removed or generalized to model incomplete clinical notes.

Labels are graded. Confirmed causal variants receive 3. ClinVar pathogenic or likely pathogenic variants receive 1 or 2, depending on review status. Benign variants and distractors receive 0. I split by gene, so the test set contains genes the models never see during training. That tests transfer to unseen genes instead of recall of gene-specific patterns.

## Separating retrieval from ranking

Candidate generation applies the same union of inexpensive rules to each benchmark query and to the hackathon VCF. The rules use variant quality, rarity, consequence, ClinVar evidence, and phenotype overlap. A variant can pass through more than one evidence path. The benchmark measures how many confirmed causal variants survive this stage. The initial rules retained 96.3% of grade-3 causal variants, which sets the maximum recall available to the ranker.

<figure class="ml-fig" aria-label="Candidate-pool size and grade-3 recall across retrieval rules">
  <svg viewBox="0 0 560 320" role="img" aria-labelledby="retrieval-title retrieval-desc">
    <title id="retrieval-title">Retrieval recall versus candidate-pool size</title>
    <desc id="retrieval-desc">The plot compares three candidate-generation settings. Original rules retain 79,797 candidates and 96.3 percent grade-3 recall. Adding allele frequency without a consequence floor retains 234,445 candidates and 97.3 percent recall. Adding a consequence floor retains 57,554 candidates and 95.0 percent recall.</desc>
    <text x="280" y="23" text-anchor="middle" font-size="12" fill="var(--ink)">Candidate pool size and grade-3 recall</text>
    <g stroke="var(--hairline)" stroke-width="1">
      <line x1="72" y1="64" x2="520" y2="64" />
      <line x1="72" y1="101" x2="520" y2="101" />
      <line x1="72" y1="138" x2="520" y2="138" />
      <line x1="72" y1="175" x2="520" y2="175" />
      <line x1="72" y1="212" x2="520" y2="212" />
      <line x1="72" y1="64" x2="72" y2="212" />
      <line x1="162" y1="64" x2="162" y2="212" />
      <line x1="251" y1="64" x2="251" y2="212" />
      <line x1="341" y1="64" x2="341" y2="212" />
      <line x1="430" y1="64" x2="430" y2="212" />
      <line x1="520" y1="64" x2="520" y2="212" />
    </g>
    <g font-size="8.5" fill="var(--muted)" text-anchor="end">
      <text x="65" y="215">94%</text>
      <text x="65" y="178">95%</text>
      <text x="65" y="141">96%</text>
      <text x="65" y="104">97%</text>
      <text x="65" y="67">98%</text>
    </g>
    <g font-size="8.5" fill="var(--muted)" text-anchor="middle">
      <text x="72" y="227">0</text>
      <text x="162" y="227">50</text>
      <text x="251" y="227">100</text>
      <text x="341" y="227">150</text>
      <text x="430" y="227">200</text>
      <text x="520" y="227">250</text>
      <text x="296" y="245">candidate pool (thousands)</text>
    </g>
    <text x="19" y="138" text-anchor="middle" font-size="8.5" fill="var(--muted)" transform="rotate(-90 19 138)">grade-3 recall</text>
    <g stroke="var(--canvas)" stroke-width="1.5">
      <circle cx="215" cy="129" r="6" fill="var(--brand-green-deep)" />
      <circle cx="492" cy="90" r="6" fill="var(--muted)" />
      <circle cx="175" cy="175" r="6" fill="var(--ink-muted)" />
    </g>
    <g font-size="9" fill="var(--ink)">
      <text x="224" y="125">Rules</text>
      <text x="451" y="82">AF</text>
      <text x="183" y="191">AF + floor</text>
    </g>
    <g font-size="8.5" fill="var(--muted)">
      <line x1="77" y1="265" x2="92" y2="265" stroke="var(--brand-green-deep)" stroke-width="3" />
      <text x="98" y="268">Rules: 79.8k candidates, 96.3% recall</text>
      <line x1="77" y1="282" x2="92" y2="282" stroke="var(--muted)" stroke-width="3" />
      <text x="98" y="285">AF: 234.4k candidates, 97.3% recall</text>
      <line x1="77" y1="299" x2="92" y2="299" stroke="var(--ink-muted)" stroke-width="3" />
      <text x="98" y="302">AF + floor: 57.6k candidates, 95.0% recall</text>
    </g>
  </svg>
  <figcaption><span class="ml-cap-id">Fig. 2. Retrieval trade-off.</span> Candidate-pool size is plotted against grade-3 recall. The original rule set is highlighted.</figcaption>
</figure>

The AF filter raises recall by one point but sends nearly three times as many candidates to ranking. Adding a consequence floor shrinks the pool and lowers recall to 95.0%. I kept the original rules: they retain 96.3% of grade-3 variants while passing a much smaller pool to the ranker. This keeps recall measurable at the retrieval boundary and lets the ranker focus on ordering the survivors.

The second stage ranks the candidates with CatBoost YetiRank. Its 21 features describe phenotype similarity between a query and a gene, variant consequence and pathogenicity, and gene context. I fit an isotonic calibrator on validation predictions because the challenge scores both top-of-list ordering and F-max, which depends on score thresholds across the full list.

On the gene-held-out test set, CatBoost reached 0.9460 NDCG@10, 0.8850 Recall@1, and 0.768 F-max. The original heuristic reached 0.9050 NDCG@10 and 0.521 F-max on the same benchmark. The split contains 1,765 test queries with candidates. These results measure transfer across genes in public cases; they are not an external clinical validation.

## Experiments that shaped the model

I compared the candidate rankers on the two metrics used by the challenge. Figure 3 shows their NDCG@10 and F-max results, with Brier scores included to show calibration.

<figure class="ml-fig" aria-label="Ranking metrics for five candidate rankers">
  <svg viewBox="0 0 560 410" role="img" aria-labelledby="ranker-title ranker-desc">
    <title id="ranker-title">Ranking quality and threshold performance by model</title>
    <desc id="ranker-desc">The scatter plot compares NDCG at 10 and F-max. LightGBM scores 0.9357 and 0.755, XGBoost 0.9446 and 0.772, CatBoost 0.9460 and 0.768, ListNet 0.9519 and 0.764, and TabICLv2 0.9095 and 0.7089. A table below shows Brier scores of 0.0082, 0.0079, 0.0078, 0.0092, and 0.0116 respectively.</desc>
    <text x="280" y="23" text-anchor="middle" font-size="12" fill="var(--ink)">Ranker comparison</text>
    <text x="280" y="40" text-anchor="middle" font-size="9" fill="var(--muted)">NDCG@10 and F-max on the gene-held-out test set</text>
    <g stroke="var(--hairline)" stroke-width="1">
      <line x1="72" y1="65" x2="525" y2="65" />
      <line x1="72" y1="107.75" x2="525" y2="107.75" />
      <line x1="72" y1="150.5" x2="525" y2="150.5" />
      <line x1="72" y1="193.25" x2="525" y2="193.25" />
      <line x1="72" y1="236" x2="525" y2="236" />
      <line x1="72" y1="65" x2="72" y2="236" />
      <line x1="154.4" y1="65" x2="154.4" y2="236" />
      <line x1="236.7" y1="65" x2="236.7" y2="236" />
      <line x1="319.1" y1="65" x2="319.1" y2="236" />
      <line x1="401.5" y1="65" x2="401.5" y2="236" />
      <line x1="483.8" y1="65" x2="483.8" y2="236" />
      <line x1="525" y1="65" x2="525" y2="236" />
    </g>
    <g font-size="8.5" fill="var(--muted)" text-anchor="end">
      <text x="65" y="239">0.70</text><text x="65" y="196">0.72</text><text x="65" y="153">0.74</text><text x="65" y="110">0.76</text><text x="65" y="68">0.78</text>
    </g>
    <g font-size="8.5" fill="var(--muted)" text-anchor="middle">
      <text x="72" y="251">0.900</text><text x="154.4" y="251">0.910</text><text x="236.7" y="251">0.920</text><text x="319.1" y="251">0.930</text><text x="401.5" y="251">0.940</text><text x="483.8" y="251">0.950</text>
      <text x="298" y="268">NDCG@10</text>
    </g>
    <text x="20" y="151" font-size="8.5" fill="var(--muted)" text-anchor="middle" transform="rotate(-90 20 151)">F-max</text>
    <g stroke="var(--canvas)" stroke-width="1.5">
      <circle cx="150.2" cy="217" r="5" fill="var(--canvas)" stroke="var(--ink-muted)" stroke-width="2" />
      <circle cx="366" cy="118.4" r="5" fill="var(--muted)" />
      <circle cx="439.3" cy="82.1" r="5" fill="var(--muted)" />
      <circle cx="450.9" cy="90.7" r="6" fill="var(--brand-green-deep)" />
      <circle cx="499.5" cy="99.2" r="5" fill="var(--muted)" />
    </g>
    <g font-size="8.5" fill="var(--ink)">
      <text x="159" y="224">TabICLv2</text>
      <text x="328" y="136">LightGBM</text>
      <text x="392" y="72">XGBoost</text>
      <text x="459" y="109" fill="var(--brand-green-deep)">CatBoost</text>
      <text x="489" y="130">ListNet</text>
    </g>
    <g font-size="8.5" fill="var(--muted)">
      <line x1="42" y1="285" x2="518" y2="285" stroke="var(--hairline)" />
      <text x="42" y="301">Model</text><text x="286" y="301" text-anchor="end">NDCG@10</text><text x="382" y="301" text-anchor="end">F-max</text><text x="518" y="301" text-anchor="end">Brier</text>
      <text x="42" y="320">LightGBM</text><text x="286" y="320" text-anchor="end">0.9357</text><text x="382" y="320" text-anchor="end">0.755</text><text x="518" y="320" text-anchor="end">0.0082</text>
      <text x="42" y="338">XGBoost</text><text x="286" y="338" text-anchor="end">0.9446</text><text x="382" y="338" text-anchor="end" font-weight="700">0.772</text><text x="518" y="338" text-anchor="end">0.0079</text>
      <text x="42" y="356" fill="var(--brand-green-deep)">CatBoost</text><text x="286" y="356" text-anchor="end" fill="var(--brand-green-deep)">0.9460</text><text x="382" y="356" text-anchor="end" fill="var(--brand-green-deep)">0.768</text><text x="518" y="356" text-anchor="end" fill="var(--brand-green-deep)" font-weight="700">0.0078</text>
      <text x="42" y="374">ListNet</text><text x="286" y="374" text-anchor="end" font-weight="700">0.9519</text><text x="382" y="374" text-anchor="end">0.764</text><text x="518" y="374" text-anchor="end">0.0092</text>
      <text x="42" y="392">TabICLv2</text><text x="286" y="392" text-anchor="end">0.9095</text><text x="382" y="392" text-anchor="end">0.709</text><text x="518" y="392" text-anchor="end">0.0116</text>
    </g>
  </svg>
  <figcaption><span class="ml-cap-id">Fig. 3. Ranking trade-off.</span> The scatter plot compares ranking quality (NDCG@10) with thresholded performance (F-max); the table adds Brier score. Bold marks the best value in each metric (lower is better for Brier). TabICLv2 is shown as a baseline for comparison.</figcaption>
</figure>

No model leads on every metric. ListNet has the highest NDCG@10, while XGBoost has the highest F-max. TabICLv2 trails the tree rankers on both measures and has the highest Brier score. CatBoost sits close to the leaders and has the lowest Brier score, so I chose CatBoost YetiRank as the best balance for the challenge metrics. Isotonic calibration further improved the threshold-based score.

1. **Check for label leakage.** The training labels partly come from ClinVar, and the first LightGBM model also used `clinvar_score`. That creates a shortcut: the model can learn the source's classification instead of matching the variant to the patient's symptoms. I removed that feature and checked Recall@10 for ClinVar-known and novel causal variants. Both were nearly identical at 0.9977 and 0.9978. With this direct signal removed, gene constraint and inheritance looked like plausible independent evidence, so I tested gene-level priors.

2. **Test gene-level priors.** I added 16 features for constraint, gene structure, inheritance, and HPO annotation. All seven grouped ablations improved validation but reduced test NDCG@10 by 0.0061 to 0.0142. The gene-held-out split showed that these priors did not transfer to unseen genes. I next tested allele frequency because it is variant-specific evidence of rarity and could help either the ranker or candidate retrieval.

3. **Place allele frequency.** Adding gnomAD frequency to the ranker lowered NDCG@10 from 0.9357 to 0.9305. Using it during retrieval raised causal recall from 96.3% to 97.3%, but the phenotype gate then admitted many intronic variants. A consequence threshold cleaned the candidate list and lowered recall to 95.0%. Frequency helped decide which candidates to consider, but did not improve their ordering. Since retrieval changes the population seen by a ranker, I kept the original candidate rules fixed and compared ranking objectives on the same pool.

4. **Compare ranking objectives.** I tested LightGBM, XGBoost, CatBoost, and a ListNet MLP with the same features and split. ListNet had the highest NDCG@10 at 0.9519. CatBoost reached 0.9460 and had the best calibrated Brier score, 0.0078. XGBoost's F-max was 0.772, close to CatBoost's 0.768; ListNet's was 0.764. Since the challenge scores both ordering and thresholded predictions, I selected CatBoost YetiRank for its balance across the two. The remaining NDCG gap suggested a different feature representation might help, so I tested foundation models.

5. **Try foundation models.** TabICLv2 reached 0.9095 NDCG@10, 0.7089 F-max, and 0.0116 Brier. It trailed the tree rankers, so it did not change the model choice. ESM-2 features helped LightGBM, but changed CatBoost NDCG@10 by only 0.0009. The 95% confidence interval ran from -0.0014 to 0.0034, so the result did not establish a gain. I stopped trying new model families and inspected the features instead. SHAP showed that `pheno_bma`, `pheno_jaccard`, and CADD carried most of the ranker's signal, which made the HPO query the next place to investigate.

6. **Audit phenotype coverage.** The challenge query includes findings that need to be distinguished by source, such as patient findings and family history. I also found that Resnik BMA divided by the weight of matched HPO terms only. That let a gene with one matching term receive a perfect score. I changed the denominator to include every query term and retrained. Test NDCG@10 moved from 0.9460 to 0.9441, with a paired 95% confidence interval from -0.0042 to 0.0004. The score change is inconclusive, but the corrected formula reflects query coverage. The next test is query-normalized Jaccard: dividing overlap by the number of query terms measures how much of the patient's phenotype a gene explains without penalizing genes for having larger HPO annotations.

The design at the end of these experiments is a two-stage system: high-recall candidate generation, CatBoost YetiRank over 21 features, and isotonic calibration. The benchmark measures retrieval recall, ranking quality, and score calibration separately. My next iteration starts with the clinical query: preserve where each term came from and measure coverage across the full set of symptoms.

This closes the series: from reading a VCF, to building the pipeline, to measuring retrieval and ranking separately.

The code, benchmark reports, and experiment scripts are in [pab1s/mva-variant-prioritization](https://github.com/pab1s/mva-variant-prioritization).
