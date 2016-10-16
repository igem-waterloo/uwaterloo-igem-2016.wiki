This will likely end up being our "Model" page, which is another specific page requirement if we want to be considered for the "Best Model" special award.

# Overview
##Usefulness of the Model
##Lab Collaboration
  - timescale to check up on the yeast (psi+ state ones) --> 48 hours
  - results of lab to confirming results produced by model
  - usage of lab results to help make a better model? 
##Background
###Phases of the Prion Cycle

The life cycle of an prion protein can be summarized down into 4 stages: synthesis, conversion, fragmentation, and transmission (Sindi and Olofsson, 2013). Synthesis is when healthy Sup35 is created by the the yeast cell. It is then possible for it to be converted into the prion state either through spontaneous changes (Lancaster et al., 2009) or recruited to a growing aggregate, and then converted to the prion state as a part of the aggregate (Collins et al., 2004). The aggregate later fragments into smaller aggregates (Sindi and Olofsson, 2013), and is eventually transmitted through cell division into the daughter cell (Liebman and Chernoff, 2012).   

--insert graphic of cycle--

This aggregate fragmentation is crucial to spreading the aggregates throughout the population, due to aggregates larger than 20 monomers (Sindi and Olofsson, 2013) being unable to be easily transmitted to daughter cell. The fragmentation can be induced by several factors, such as the chaperone molecule, Hsp104 (Shorter and Lindquist, 2008). It has been found that the concentration of Hsp104 induces three different responses in the [PSI+] of the yeast population. Higher concentrations of Hsp 104 will "cure" the [PSI+] state and revert the Sup35 to its soluble form (Shorter and Lindquist, 2004) due to a large increase in fragmentation induced by the Hsp104 (Romanova and Chernoff, 2009). Underexpression of Hsp104 will also decrease of the portion of the yeast population infected with prions, due to a lack of fragmentation forming aggregates too large to pass to a daughter cell, thus remaining in the mother until cell death (Shorter and Lindquist, 2008). However, a more medial concentration will propagate the production of [PSI+] Sup35 through fragmentation of aggregates, producing smaller aggregates able to be inherited by the daughter cell. 

--insert graphic of three different hsp104 concentration responses--

# Modelling Aggregation
Plot of the accumulation of Sup35 in the cell...

## Parameters
The agent-based model was written in Python with cells each containing a list of amyloids with associated monomer sizes, as well as a number of healthy Sup35. When the cell buds every 2 hours (Brewer et al., 1984), the aggregates under the 20 monomer size threshold (Sindi and Olofsson, 2013) are passed to the mother cell with a binomial distribution with a probability of 0.4 (Olofsson and Sindi, 2014). 

Between budding times, a Gillespie algorithm with 5 different "reactions" simulate the different Hsp104, Sup35 and aggregate interactions in the cell. The "reactions" are as follows: production of healthy Sup35, degradation of healthy Sup35, infection of healthy Sup35 through recruitment to an aggregate, curing of prion Sup35 by Hsp104 and the aggregation of two aggregates into one larger aggregate. --replace with a table--

# Modelling Loss
Plot of how the prion state is cured as a result of Hsp104 knockdown (and maybe expression)
-mention of the crispr, link to Isaac's page--

## Hsp104
Both overexpression and knockdown cause curing of the prion state, how that affected the model; time scale