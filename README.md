# DNA and the questions it can answer

**Molecular Skills practical: metabarcoding and metagenomics**

University of Exeter · BIO2461 Conservation Science · BIO2462 Marine Ecology · BIO2463 Animal Behaviour

This practical builds on the **Environmental Genomics** practical, in which you extracted DNA from *Plutella* and yeast and explored how to assess the quality and quantity of extracted DNA. We now move from extracting DNA to asking what the information contained within it can tell us about organisms, communities and their environments.

## Intended learning outcomes

By the end of this practical, you should be able to:

1. Explain how sampling, DNA extraction and quality control influence the information obtained from sequencing.
2. Distinguish between metabarcoding and shotgun metagenomics, and recognise when each approach might be useful.
3. Understand the main stages of a metabarcoding workflow, from sequencing reads to taxonomic identification, and appreciate the importance of quality filtering, error correction and experimental controls.
4. Interpret basic measures of biodiversity and explore differences in community composition between samples.
5. Explore publicly available metagenomic data to investigate microbial diversity and functional potential in contrasting environments (optional activity).
6. Recognise some of the limitations of DNA-based approaches and consider what molecular data can and cannot tell us.
7. Consider how molecular approaches could help answer biological and ecological questions relevant to your own interests and degree programme.

The emphasis is on understanding what the analyses achieve, why we undertake them and how we interpret the results, rather than memorising R commands.

## Getting started

**[Download the complete practical ZIP](https://raw.githubusercontent.com/MDSharma/dada2_tutorial/main/BIO246X_Subsampled_Data_Practical_02.zip)**

1. Upload the ZIP file to your assigned University Posit server using the Upload option in the Files pane.
2. Once extracted, open `BIO246X_Subsampled_Data/BIO246X.Qmd` and switch to Visual mode. Ask a demonstrator if the archive does not extract automatically.
3. Work through the tutorial in order, using the green Run buttons to execute the R code chunks if you choose the interactive route. You do not need to render the document during the practical.

Read the explanations before running each code chunk. Expand the **Understanding this code** boxes whenever you need additional guidance. You do not need to understand or memorise every R command.

If the data path does not work, navigate to the extracted practical folder in the Files pane and select More > Set As Working Directory.

### Resources and ways to work

We recognise that everyone approaches learning differently. You are welcome to use any combination of the following resources and revisit individual steps at your own pace.

| Resource | How to use it |
|---|---|
| [Complete practical ZIP](https://raw.githubusercontent.com/MDSharma/dada2_tutorial/main/BIO246X_Subsampled_Data_Practical_02.zip) | Recommended download for the Posit practical, containing the tutorial and supporting data. |
| [Quarto tutorial (.Qmd)](BIO246X.Qmd) | Interactive analysis with explanations, executable R chunks and questions to think about. |
| [Worked example (.html): download](https://raw.githubusercontent.com/MDSharma/dada2_tutorial/main/BIO246X.html) | Open the saved HTML file in your browser to follow the worked analysis, inspect the outputs or copy R commands into your Console. Code blocks are collapsed by default; select **Show R code** to expand them. If the link displays HTML source, use Save As or GitHub's download option. |
| Precomputed R data (.rds), supplied in the ZIP | Explore the biological results without having to complete every computational step first. |
| [Easy16S](https://shiny.migale.inrae.fr/app/easy16S) | Explore your own or the supplied phyloseq RDS datasets interactively in your browser, without additional R coding. |

## What we will investigate

### Part I: From DNA sequences to biodiversity (Steps 1–14)

Use DADA2 to process paired-end 16S amplicon reads from local marine environmental DNA (eDNA) and plankton samples collected around Mylor and Falmouth. The tutorial introduces FASTQ files, sequencing quality, paired-end reads, error correction, ASV inference, taxonomic assignment and experimental controls. At the end of Step 14, you will have combined your results into phyloseq objects for further exploration. Additional 18S and COI sequencing data are provided to illustrate the range of genetic markers available.

### Part II: Exploring our local marine communities (Step 15)

Explore diversity and community composition using either R or the [Easy16S application](https://shiny.migale.inrae.fr/app/easy16S). Consider how differences in sampling and processing might influence the patterns we observe.

Step 15 is optional during the practical session. You can use your own phyloseq objects or the supplied worked datasets, and return to the R analysis at your own pace.

To use Easy16S, download the relevant RDS file from the Posit Files pane to your computer and upload it to the application as a phyloseq RDS file.

### Part III: Optional metagenomic data analysis (Steps 16–20)

Spend 10–15 minutes exploring publicly available shotgun metagenomic assembly results from the [Tara Oceans study MGYS00002008](https://www.ebi.ac.uk/metagenomics/studies/MGYS00002008/overview) in MGnify. This optional activity requires no additional R coding.

We will compare two pairs of samples, all analysed using MGnify V5:

- Red Sea ([MGYA00590481](https://www.ebi.ac.uk/metagenomics/analyses/MGYA00590481)) and Arabian Sea ([MGYA00589055](https://www.ebi.ac.uk/metagenomics/analyses/MGYA00589055)) surface seawater, both at 5 m.
- Surface (5 m; [MGYA00590540](https://www.ebi.ac.uk/metagenomics/analyses/MGYA00590540)) and deep (1,000 m; [MGYA00590512](https://www.ebi.ac.uk/metagenomics/analyses/MGYA00590512)) seawater at Station TARA_056 in the Mozambique Channel.

Explore the interactive Krona charts to see which organisms are represented, and the GO Terms annotations to understand what they might be capable of doing. Consider how the environments might explain your observations. No additional R coding, downloads or calculations are required for this activity.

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
- [Easy16S](https://shiny.migale.inrae.fr/app/easy16S)
- [DADA2 taxonomic reference databases](https://benjjneb.github.io/dada2/training.html)
- [MGnify](https://www.ebi.ac.uk/metagenomics) and [portal documentation](https://docs.mgnify.org/src/docs/portal.html)

## Technical notes

The practical is designed for the assigned University Posit servers. The QMD checks for required R packages and installs missing packages where permissions allow. The SILVA 138.2 reference files are expected to be available under `/home2/BIO246X_taxa/`. If working elsewhere, see Step 13 of the tutorial for reference database download instructions and adjust the paths accordingly.

Files beginning with `My_16S_phyloseq_` are generated during your own analysis; the supplied RDS files without the `My_` prefix are worked datasets.

| Supplied dataset | Contents and purpose |
|---|---|
| `16S_phyloseq_raw.rds` | All seven samples, including controls. |
| `16S_phyloseq_environment.rds` | Five environmental samples, without rarefaction. Useful for exploring community composition. |
| `16S_phyloseq_clean.rds` | Five environmental samples rarefied to equal read depth. Useful for observed diversity comparisons at a common read depth. |

