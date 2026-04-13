# GENERAL INFORMATION

This README.txt file was updated on 2026/4/13 by Hidaka Kubo

## A. Paper associated with this archive 
Citation:

Brief abstract:


## B. Originators
Hidaka Kubo, Hokkaido University Graduate School of Life Science


## C. Contact information
email: kubo.hidaka.s5(at)elms.hokudai.ac.jp

## D. Dates of data collection
Not applicable (this repository contains code only and no data).

## E. Geographic Location(s) of data collection
Not applicable.

## F. Funding Sources 
Not applicable.

# ACCESS INFORMATION

## 1. Licenses/restrictions placed on the data or code
All rights reserved.

## 2. Data derived from other sources
Not applicable.

## 3. Recommended citation for this data/code archive
https://github.com/hidakakubo/AdaptiveDynamics_protandry

# DATA & CODE FILE OVERVIEW
This data repository consist of 23 code scripts, 17 figures, and this README document, with the following code filenames.

## Code scripts and workflow

1. **agent_base.ipynb**  
   A file used to calculate the dynamics of the trait distribution using agent-based simulations.
2. **agent_base_loop.ipynb**  
   A file used to iteratively run the agent_base.ipynb.  
3. **calc_PIP.ipynb**  
   A file used to calculate invasion fitness for each combination of resident and mutant trait values.  
4. **calc_s_h_dependence.ipynb**  
   A file used to calculate the evolutionary singular points and the first and second derivatives of invasion fitness for each combination of parameters *s* and *h*.  
5. **calc_μ_σ_dependence.ipynb**  
   A file used to calculate the evolutionary singular points and the first and second derivatives of invasion fitness for each combination of parameters *μ* and *σ*.  
6. **calc_σm_σf_dependence.ipynb**  
   A file used to calculate the evolutionary singular points and the first and second derivatives of invasion fitness for each combination of parameters *σm* and *σf*.  
7. **plot_fig2.ipynb**  
   This file is used to generate Fig. 2 from the outputs of agent_base.ipynb and calc_PIP.ipynb.  
8. **plot_fig3.ipynb**  
   This file is used to generate Fig. 3 from the outputs of agent_base.ipynb and calc_PIP.ipynb.  
9. **plot_fig4.ipynb**  
   This file is used to generate Fig. 4 from the outputs of calc_s_h_dependence.ipynb.  
10. **plot_fig5.ipynb**  
    This file is used to generate Fig. 5 from the outputs of calc_σm_σf_dependence.ipynb.  
11. **plot_fig5.ipynb**  
    This file is used to generate Fig. 6 from the outputs of agent_base_loop.ipynb.  
12. **plot_figS1.ipynb**  
    This file is used to generate Fig. S1.  
13. **plot_figS2.ipynb**  
    This file is used to generate Fig. S2 from the outputs of agent_base.ipynb and calc_PIP.ipynb.  
14. **plot_figS3.ipynb**  
    This file is used to generate Fig. S3 from the outputs of calc_μ_σ_dependence.ipynb.  
15. **plot_figS4.ipynb**  
    This file is used to generate Fig. S4 from the outputs of calc_μ_σ_dependence.ipynb.  
16. **plot_figS5.ipynb**  
    This file is used to generate Fig. S5 from the outputs of calc_μ_σ_dependence.ipynb.  
17. **plot_figS6.ipynb**  
    This file is used to generate Fig. S6 from the outputs of calc_s_h_dependence.ipynb.  
18. **plot_figS7.ipynb**  
    This file is used to generate Fig. S7 from the outputs of calc_s_h_dependence.ipynb.  
19. **plot_figS8.ipynb**  
    This file is used to generate Fig. S8 from the outputs of calc_σm_σf_dependence.ipynb.  
20. **plot_figS9.ipynb**  
    This file is used to generate Fig. S9 from the outputs of calc_σm_σf_dependence.ipynb.  
21. **plot_figS10.ipynb**  
    This file is used to generate Fig. S10 from the outputs of agent_base.ipynb.  
22. **plot_figS11.ipynb**  
    This file is used to generate Fig. S11 from the outputs of agent_base.ipynb.  
23. **plot_schematic.ipynb**  
    This file is used to generate parts of Fig. 1 from the outputs of agent_base.ipynb.

# SOFTWARE VERSIONS
The analyses and simulations were conducted using the following software and packages:

Julia (v1.11.7)  
Packages: Distributions, Random, CSV, DataFrames, ProgressMeter  
Python (v3.13.2)  
Packages: pandas, matplotlib, seaborn, os, sympy, math, itertools, tqdm, scikit-learn


# REFERENCES
Not applicable.
