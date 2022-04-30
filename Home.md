Welcome to the Mixing-Metabolomes wiki!

# Overview and context 
Pathway analysis is one of the most extensively used bioinformatic tools for providing information on a complex network of biological connections. In general, metabolic pathways are frequently thought of as the molecular interactions, reactions, and associated networks that regulate all metabolism within a single species. Bacterial species, on the other hand, do not exist in isolation in their natural habitat, but rather in a community with other bacteria. It is common that some of the metabolic pathways of a single bacterial species are reliant on the presence of another bacteria species. These synergistic effects that occurred inside a bacterial community are valuable for better understanding the interactions and relationships that exist within such a community. 

The [KEGG mapper – reconstruct tool](https://www.genome.jp/kegg/mapper/reconstruct.html) is one of the best tools for assisting researchers to find this mixed pathway within a bacterial community. This tool uses a color-coded system to offer a comprehensive visualization of the KEGG pathway with multiple organism's genomic sequences. However, researchers need to prepare a list of KEGG identifiers (K numbers) apart from standard analyses. Furthermore, in order to conduct this pathway analysis using multiple species, researchers must prepare a specific data format for the KEGG mapper tool. 

The main objective of this project is to smoothen the transition from genome sequences to pathway visualization. The project aims to provide a tool/pipeline that generates the exact identifiers and format required by the KEGG mapper from multiple genome sequences.  

# Overall workflow
![](https://github.com/sang-15/Mixing-Metabolomes/blob/main/doc/formatk_workflow.png)

# Goals & Non-Goals 
## Goals 
1. Developing a tool/pipeline from common functional annotation tools to the required mapper format giving multiple genome sequences. 
2. Smoothen the process with a user-friendly design with instructions to assist users with little computational experience. 

## Non-Goals 
1. The final gene list will not include any genes that do not have a corresponding K Id.  
2. Data interpretation on pathway analyses generated are not included in this analysis 
3. The code will not include creating new tools or algorithms in genome annotation. 

