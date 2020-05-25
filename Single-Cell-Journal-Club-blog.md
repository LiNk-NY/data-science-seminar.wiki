
### by Kelly Eckenrode

The _Single Cell Multimodal Journal Club_ parses through the emerging literature in the field thats ranges from reviews, experimental innovations and analysis pipeline papers. The group meets weekly on Zoom and consists of both bioinformaticians and biologists. This blog is a casual reflection of the papers and our discussion.

***

## ["The secret life of cells"](https://www.nature.com/articles/s41592-019-0698-y) 

“The secret life of cells” by Michael Eisenstein was our first paper, an editorial piece with a coy and curious title. As if cells have an agenda to hide their molecular business. What kind of business does a cell have anyways? Cellular business mostly entails receiving, processing and responding to stimuli. Researchers have been trying to decode such the processing language and its mechanisms since the discovery of cells in 1665 by Robert Hooke. Using a light microscope, Hooke described what he saw as individual ‘miniaturized rooms’, which we know as single cells. Today’s single cell technology has evolved far from Hooke’s light microscope, yet the desire to unveil the secrets of cells remains.

![A pink eukaryotic cell that is whispering "Shh"](https://github.com/kbeckenrode/illustrations/blob/master/celll300.png)

Eisenstein’s paper highlights single cell multimodal emerging methods and the people behind them. Instead of re-writing the paper, I will provide a table summary of the sequencing method, the scientist (I am crediting the people mentioned in the paper only. Please forgive me for missing the teams involved), the type of molecules measured with the technique and the type of experiments:

| Method |   Person   |  Molecules measured |  Case studies |
|----------|:----------:|----------------|----------------|
|   scG&T | Theirry Voet | DNA and mRNA| Measure genetic variation and transcription, DNA-based cell-lineage trees |1
|  scATAC-seq | William Greenleaf | Chromatin accessibility and mRNA | Measure gene regulation, Differentiate cell states |
| scM&T | He, Steagle, Reik, and Kelsey | Methylation and mRNA | Track epigenetic marks, Cell lineage
| SNARE-seq| Kun Zhang | scRNA-seq of nuclei | scRNA-seq of nuclei from bulk tissue|
|sci-CAR| Cole Trapnell, Jay Shendure | scRNA-seq of nuclei using combinatorial indexing|scRNA-seq of nuclei from bulk tissue
|CITE-seq| Rahul Satija | Cell surface proteins and mRNA | Detect subclonal population (ex: t-cell heterogeneity) |
ECCITE-seq| Rahul Satija| Cell surface proteins and mRNA |  sgRNA (single-guided RNA) allows for tracking CAS9 mutations |
epiScanpy | Maria Colomé-Tatche | Integrate DNA methylation, Chromatin accessibility and mRNA |  Statistical single cell multi-omics integration, Epigenetic marks analysis platform
