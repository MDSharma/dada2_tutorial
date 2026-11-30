# DNA and the questions it can answer

**Molecular Skills practical: metabarcoding and metagenomics**

University of Exeter · BIO2461 Conservation Science · BIO2462 Marine Ecology · BIO2463 Animal Behaviour

This practical builds on the **Environmental Genomics** practical, in which you extracted DNA from *Plutella* and yeast and explored how to assess the quality and quantity of extracted DNA. We now move from extracting DNA to asking what the information contained within it can tell us about organisms, communities and their environments.

## Intended learning outcomes

By the end of this practical, you should be able to:

1. Explain how sampling, DNA extraction and quality control influence the biological information obtained from sequencing.
2. Distinguish between metabarcoding and shotgun metagenomics, and select an appropriate approach and genetic marker for a biological question.
3. Describe the main stages of a metabarcoding workflow, from sequencing reads to taxonomically annotated amplicon sequence variants (ASVs), and explain why filtering, error correction and controls are important.
4. Interpret measures of alpha and beta diversity and relative read abundance to explore differences between biological communities.
5. Use publicly available metagenomic data to compare microbial community composition and functional potential across contrasting environments.
6. Critically evaluate molecular evidence, recognising the limitations of detection, taxonomic assignment, relative abundance, sampling design and the distinction between functional potential and biological activity.
7. Propose a molecular ecology investigation relevant to your own degree programme, identifying appropriate samples, methods and replication.

The emphasis is on understanding what the analyses achieve, why we undertake them and how we interpret the results, rather than memorising R commands.

## Getting started

**[Download the complete practical ZIP (approximately 11 MB)](https://raw.githubusercontent.com/MDSharma/dada2_tutorial/main/BIO246X_Subsampled_Data_Practical_02.zip)**

1. Upload the ZIP file to your assigned University Posit server using the Upload option in the Files pane.
2. Once extracted, open `BIO246X_Subsampled_Data/BIO246X.Qmd` and switch to Visual mode. Ask a demonstrator if the archive does not extract automatically.
3. Work through the tutorial in order, using the green Run buttons to execute the R code chunks if you choose the interactive route. You do not need to render the document during the practical.

If the data path does not work, navigate to the extracted practical folder in the Files pane and select More > Set As Working Directory.

### Resources and ways to work

We recognise that everyone approaches learning differently. You are welcome to use any combination of the following resources and revisit individual steps at your own pace.

| Resource | How to use it |
|---|---|
| [Complete practical ZIP](https://raw.githubusercontent.com/MDSharma/dada2_tutorial/main/BIO246X_Subsampled_Data_Practical_02.zip) | Recommended download for the Posit practical, containing the tutorial and supporting data. |
| [Quarto tutorial (.Qmd)](BIO246X.Qmd) | Interactive analysis with explanations, executable R chunks and questions to think about. |
| [Worked example (.html) — download](https://raw.githubusercontent.com/MDSharma/dada2_tutorial/main/BIO246X.html) | Open the saved HTML file in your browser to follow the worked analysis, inspect the outputs or copy R commands into your Console. If the link displays HTML source, use Save As or GitHub's download option. |
| Precomputed R data (.rds), supplied in the ZIP | Explore the biological results without having to complete every computational step first. |

## What we will investigate

### Part I — From DNA sequences to biodiversity

Use DADA2 to process paired-end 16S amplicon reads from local marine environmental DNA (eDNA) and plankton samples collected around Mylor and Falmouth. Explore sequence quality, ASV inference, taxonomic assignment and the interpretation of positive and negative controls. Additional 18S and COI sequencing data are provided to illustrate the range of genetic markers available.

### Part II — Exploring our local marine communities

Use phyloseq to investigate community composition, richness, Shannon diversity and similarities between samples. Consider how differences in sampling and processing might influence the patterns we observe.

### Part III — Beyond metabarcoding

Explore publicly available shotgun metagenomic results from the [Arctic Ocean study MGYS00000991](https://www.ebi.ac.uk/metagenomics/studies/MGYS00000991/overview) in MGnify. No additional R coding is needed.

We will compare two pairs of samples:

- Sea ice (0.7 m) and shallow seawater (5 m) at Station 33.
- Shallow (24 m) and deep (1,403 m) seawater at Station 30.

Consider how environmental conditions relate to microbial identity and functional potential, and what further evidence would be needed to test your predictions.

## How does this relate to your degree?

| Degree programme | Examples of questions you could investigate |
|---|---|
| Conservation Science | Can eDNA help detect threatened or invasive species? How might restoration influence biodiversity? |
| Marine Ecology | How do plankton and microbial communities vary across habitats, seasons or depths? What functions might microorganisms contribute to marine ecosystems? |
| Animal Behaviour | What can DNA in faeces tell us about diet? Might social interactions, age or behaviour be associated with differences in microbiomes? |

Think about what you would sample, which molecular approach you would choose and what the resulting evidence could and could not tell you.

## Further reading

These resources are optional; you do not need to read them before starting.

- [DADA2 documentation and tutorial](https://benjjneb.github.io/dada2/tutorial.html)
- [Cutadapt documentation](https://cutadapt.readthedocs.io/)
- [phyloseq](https://joey711.github.io/phyloseq/)
- [DADA2 taxonomic reference databases](https://benjjneb.github.io/dada2/training.html)
- [MGnify](https://www.ebi.ac.uk/metagenomics) and [portal documentation](https://docs.mgnify.org/src/docs/portal.html)

## Technical notes

The practical is designed for the assigned University Posit servers. The QMD checks for required R packages and installs missing packages where permissions allow. The SILVA 138.2 reference files are expected to be available under `/home2/BIO246X_taxa/`. If working elsewhere, see Step 13 of the tutorial for reference database download instructions and adjust the paths accordingly.

Files beginning with `My_16S_phyloseq_` are generated during your own analysis; the supplied RDS files without the `My_` prefix are worked datasets.

