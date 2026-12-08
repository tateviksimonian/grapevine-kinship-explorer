# Grapevine Kinship Explorer

The Grapevine Kinship Explorer is an interactive browser tool for exploring genetic relationships among Caucasian grapevine accessions. It brings together pairwise kinship estimates from KING, accession metadata, and population-genetic results in a single interface.

**Status:** Beta.

## Quick start

1. Open the published Explorer in a desktop browser, or download `grapevine_king_kinship_map.html` from the repository’s **Releases** and open it locally. The standalone HTML runs in your browser without an R installation.
2. Select **Explore** to search by accession ID or variety name. Try `Arm03` (Hrushaki) in the study build.
3. Select the accession and start with first-degree relationships. Inspect its connected accessions and switch on second- or third-degree relationships to see how its network changes.
4. Open **Research** to compare groups or examine the selected accession in the available analysis panels.

<!-- Add the live Explorer URL here once the public build is available. -->

## What you can explore

| View | What it shows |
| --- | --- |
| Kinship network | Accessions and their retained KING relationships, with filters for relationship degree and options for inspecting individual accessions and pairs. |
| Ranked kinship and composition | Distributions of KING coefficients across all retained pairs or by primary ADMIXTURE group (K1–K7), plus composition summaries by country, genetic background, or primary group. |
| Accession ancestry and phylogeny | ADMIXTURE ancestry profiles and an interactive phylogenetic tree. |
| Population differentiation | Precomputed pairwise Fₛₜ summaries for the study’s reference groups. |
| Kinship coefficient vs. IBS0 | Pairwise KING kinship coefficients against the proportion of loci where the pair shares zero alleles identical by state. This view depends on the full KING pairwise output. |
| SOM portraits | Accession-level self-organizing map portraits and a collection overview. |

Each network node represents an accession and each edge represents a retained pairwise relationship. Node positions come from the network layout. Relationship degrees are inferred from KING coefficients. High-kinship pairs flagged as potential duplicates require confirmation from accession records and other evidence. Coverage can differ across views according to their input datasets.

## Rebuild from source

The Explorer is built with R Markdown, Pandoc, and `visNetwork`. Open `Kinship_Explorer_Publication_dec1.Rmd` in RStudio with Pandoc available, or render it from R with `rmarkdown` and Pandoc installed.

The current source has a **Configuration** section near the top. Point the input settings to the matching study files before rendering. The R Markdown source can install its required R packages if `AUTO_INSTALL_PACKAGES` is enabled.

| Input | Configuration |
| --- | --- |
| KING relationship CSV and accession metadata workbook | `KING_FILE` and `METADATA_FILE`. The workbook is configured to use the `PhyloTree_Sorting` sheet. |
| Color palette script | `PALETTE_FILE` |
| Labelled K=7 ancestry proportions and ADMIXTURE plot assets | `ADMIXTURE_FILE` and `ADMIXTURE_PLOTS_DIR`. The CSV uses `Sample` and `K1`–`K7` columns. The plot assets include `plot_layouts.json` and its referenced SVGs. |
| Fₛₜ summaries and reference-group membership lists | `FST_DIR`, which defaults to the `fst` directory beside the kinship CSV. |
| Accession SOM portraits | `SOM_PORTRAITS_FILE` (default `SOM_Portraits.json`) |
| Full KING pairwise output | `KING_IBS0_FILE` (default `king_first.kin0`). Supply it for the KC vs. IBS0 and potential-duplicate views. |

Select **Knit** in RStudio or run this command from the directory containing the R Markdown file:

```r
rmarkdown::render("Kinship_Explorer_Publication_dec1.Rmd")
```

Open the standalone `grapevine_king_kinship_map.html` at the **Output HTML** path printed in the build log. Rebuilding the study version requires the matching study inputs. Use the standalone release for browsing.

## Citation and feedback

When citing the Explorer, include its name, the release version, and the repository URL. Please include the release version, browser, and steps to reproduce when reporting a problem through **Issues**.

<!-- Add the manuscript citation and DOI, contributor credits, and approved software and data licensing details before tagging the public release. -->
