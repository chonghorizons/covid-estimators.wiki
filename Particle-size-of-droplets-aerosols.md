## Working hypothesis
date: Dec 14, 2020

* The Jiminez Model provides an aerosol risk number of quanta for various activities.
* If masks and 6ft distancing are observed, it is assumed that the Jiminez model captures the remaining risk.
* For droplet risk: as a working modeling assumption:
  * it is 2-3X more dangerous (more quanta emitted) if there is distancing but no masks. (e.g., if a school has masks as optional but spaces the desks)
  * it is 4-6X more dangerous (more quanta emitted) if there is masks but no distancing. (e.g., at a protect march)
  * it is 10-20X more dangerous (more quanta emitted) if there is are neither masks nor distancing. (e.g. at a concert)
  * This is based on an assumption that the volume of droplets (>10micron) is ~100X the volume of aerosols (<10micron) when talking. The droplets fall more quickly and are more effectively filtered.
  * Exactly how much more dangerous will depend on the amount of time people are nearby other people and the activity. This could absolutely be modeled more precisely, but the gains of that extra effort may not be large. (It may give roughly the same numbers, and those parameters have their own uncertainty)

## RESEARCH DETAILS

The Jiminez Model uses [Buonanno, Stabile, and Morawska](https://doi.org/10.1016/j.envint.2020.105794)'s quanta and particle size distribution. They use the assumption that the viral particle concentration is uniform in the volume and get a concentration number from the concentration of sputum. Both the Jimenez Model and the BSM article are focused on aerosols, so they focus on particles under [10 microns](https://reader.elsevier.com/reader/sd/pii/S0021850208002036?token=B218C065592BFBF274934C365D9B48306123C58FC3EC0E1AD8159AADFAA86DFABCFD5FEA5359FCD841DF2B338717476D). Since they are experts in this and I am not, I defer to their results on aerosols.

A broader question is about particles that are larger than 10 microns or particles generated from sneezes and coughs. The following is a survey that was part of a 2013 article titled _[Characterizations of particle size distribution of the droplets exhaled by sneeze](https://royalsocietypublishing.org/doi/10.1098/rsif.2013.0560)_
![](https://i.imgur.com/EuGXxsz.png)
 ([Imgur](https://imgur.com/EuGXxsz))

The studies, using a variety of methods, show concentrations of particles above 10 microns. There are much fewer particles of large size. However, since volume scales as length^3, those few large particles may be the bulk of the total volume. Hence, the big particles are more infective overall if inhaled.

I don't know this literature well, so I don't know what the consensus would be. There are many articles, like [this](https://www.nature.com/articles/s41598-019-38808-z)
or [this](
https://bmcpulmmed.biomedcentral.com/articles/10.1186/1471-2466-12-11)
or [this](
https://pubmed.ncbi.nlm.nih.gov/18158720/#:~:text=The%20entire%20average%20size%20distribution,mode%20size%20was%208.35%20microm.&text=The%20size%20distribution%20of%20coughed%20droplets%20showed%20three%20peaks%20at,2%20microm%2C%20and%208%20microm.)

[This](https://www.sciencedirect.com/science/article/pii/S0021850208002036) is the 10 micron and under study. 
It includes its own literature review of comparable studies. (see image below)
![](https://i.imgur.com/NjmuApD.png)