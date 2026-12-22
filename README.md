# CPR_virome_in_AS_system
This repository contains code and relevant data used to generate results and figures for the manuscript "Hidden CPR virome with functional significance in municipal wastewater treatment plants"
# Instructions for input data and code

### Figure 1

accumulation.R: R script for generating the accumulation curves of vOTUs, PCs, and MAGs \
class.R and family.R: R scripts for plotting viral taxonomic composition \
novelty.R: R script for assessing viral novelty compared with public databases \
defense_system.R: R script for plotting viral defense and antidefense systems 

### Figure 2

mantel.R: R script for Pearson correlation and Mantel tests evaluating the effects of biotic and abiotic factors on viral community variation \
NST.R: R script for calculating the modified stochasticity ratio and RCbray metric \
VPA.R: R script for variation partitioning analysis to quantify the contributions of prokaryotic communities and environmental factors to viral community variation \

### Figure 3

annotation.R: R script for plotting the annotation ratios of viral protein functions \
AMG_number.R: R script for plotting viral auxiliary metabolic genes (AMGs) 

### Figure 4

gene_function.R: R script for plotting the functional annotation of active viral genes \ 
defense_active.R: R script for examining the relationship between viral activity and defense systems \ 
active_virus.R: R script for plotting viral activity at the family level

### Figure 5

viral_host_range.R: R script for plotting viral and host ranges at the class level \
VHR.R: R script for calculating virus-to-host abundance ratios (VHRs) at the class level \
SG_proportion_class.R: R script for plotting the proportions of specialist and generalist viruses at the class level \
lim.R: R script for exploring virus–host dynamics

### Figure 6
partial_correlation_network.R: R script for constructing a partial correlation network to infer direct associations between viruses and SHs
