# Yuchen-s-little-spectral-flow
Anything Yuchen's spectral flow analysis workflows. Including template scripts of comparing spectral profiles, spectral unmixing, statistics around evaluation of unmixing, gating in R, downstream analysis: data integraion, statistics, clustering, data visualisation etc.

## A bit about me
I'm a PhD student in Immunology and HIV infection in Westmead Institute for Medical Research, NSW Australia. I jump between long wet lab hours and long computer hours...

## Little Spec
This repo is a workflow made by a wet-lab scientist for wet-lab scientists. From reference control to unmixing and high-parameter analysis of flow data. Other than the ridge regression unmixing, I didn't really try new method here, more like collected the tools into a toolkit from the beginning to the end of flow analysis. The handmade math content in this repo is no more than basic linear algebra and regression techniques. 

Don't worry if that's causing mathphobia. As long as you get all elements ready and in the right formats, you can do these calculations following the instructions in the scripts!

1. Gate reference control populations you want. Compare and visualise the fluorophore signatures extracted from your reference controls
2. Panel diagnosis tools using measured reference controls: pariwise cosine similarity, variance inflation factors, fisher's information matrix, condition number, and effective rank.
3. OLS spectral unmixing with AF extraction
4. Weighted LS (formatted by 1/coeff of variance per detector)
6. Other unmixing methods: beta-testing NNLS (this only prevents -ve solutions but does not actually solve the unmixing issues). I'm working with colleagues from math school to see how we could improve things.
7. EDA for full-stained raw and unmixed data to briefly see the noise distribution, observe per-channel residuals - fit-based, simple linear model.
8. Gating and visulisation of unmixed data
9. Downstream analysis on unmixed data: data transformation, feature discovery, integration, clustering.

## 202612 update:
- I have corrected the panel diagnosis metrics as what I've learnt since Sept.
- The best predictor of unmixing errors (spread, scatter, population tilting) so far are VIF, spectral overlap, aligned with Mage et al. 2026 Cytometry A paper. i.e. how the panel is built and designed corrects things more than changing the unmixing models. There may still be parts of errors that's related to the solver. We are still working on it.

## Get started
You need to get a few things ready before you start using scripts in this repo:
1. R, Rstudio, install all the packages
2. A machine that has >4G RAM and a fair CPU. Preferred if you configure your R (v>=4.5.2), Rstudio, VScode, and python so that they can use more GPU resources.
3. Have run your single-stained controls, full-stained sample, unstained sample and have the .fcs files
4. Go to an easy UI (flowjo, FCSExpress if you have license. I found CytoExploreR useful for gating in R and displaying spectral cytometry data), gate reference controls positive and negative populations, export as .fcs. Store them in a folder \ref controls. Name them accordingly, e.g. CD3_BV650_neg, CD3_BV650_pos
5. If you like, gate the unstained sample by the size gate, and export as .fcs, store it in \af. You can explore using multiple AFs too. Just add more AF parameters in your model.
6. Start with the OLS unmixing script! Enjoy your time not having to book analysis PCs :P

## Compare the spectral profiles
The calculation of spectral profiles in this repo is from flowSpectrum and is based on max median intensity normalisation (peak-normalisation). These are used in spectral unmixing as community convention. However, one should be aware that the L1 normalised signature matrix aligns better with the theory of linear models. In our experimenting with it so far, we see comparable performance with the peak-normalised one.

## Unmixing
This repo successfully re-creates the OLS unmixing results comparable to the unmixing in Spectroflo software, using linear algebra in R. And it lets you investigate your unmixing results freely. You can therefore pinpoint how you can adjust your experiments. Other unmixing methods are also explored.

## Consultation
The author acknowledges help from Dr David Novo, Ryan Kmet, Dr Elijah Willie, Prof Bartek Rajwa, Prof Ellis Patrick, Edwin Lau, Suat Dervish, and the support from supervisors Dr Tom O'Neil, Dr Kirstie Bertram, and Prof Najla Nasr.

## Contact me
[Email me](mailto:yuchen.li@sydney.edu.au)
