# Welcome to the covid-estimators wiki!

## Estimators
* Jimenez CU-Boulder, infectivity tool [link](https://tinyurl.com/covid-estimator)
* MIT by KBB, crowd size limit tool [link](https://indoor-covid-safety.herokuapp.com/)
* GA-Tech, community prevalence [link](https://covid19risk.biosci.gatech.edu/)
* CovidActNow, response simulator [link](https://covidactnow.org/covid-response-simulator-redirect)
* Max Planck model, infectivity tool [link](https://www.zeit.de/wissen/gesundheit/2020-11/coronavirus-aerosols-infection-risk-hotspot-interiors?utm_referrer=https%3A%2F%2Ft.co%2F)  Good graphics! Jos Lelieveld (Int. J. Environ. Res. Public Health: Lelieveld et al., 2020)

## Key parameters
* Current infections
  * get from https://covid19-projections.com/
* Quanta emissions rates (breathing, talking, sneezing, singing, etc)
* [[SuperEmitters]]
* Ascertainment Bias
  * recommend using 3.0. See [[Ascertainment Bias]]
* Relative importance of droplets vs aerosols 
  * [Intuitive introduction link](https://tinyurl.com/aerosolVSdroplets) or details [[Particle size of droplets aerosols]]
  * Need to understand the distribution of particle size. One might assume virus is uniformly distributed by volume (initial hypothesis). Then, one would want to get a function of the time droplets stay in the air as a function of particle size. 
* What masks are used? (distribution)
  * Guess: about 25% are using weak masks as effective as bandanas. About 70% are using 3-layer masks or equivalent. About 10% are using superior masks.
  * Data to use: SOURCE CONTROL effectiveness of about 60%. INHALATION FILTRATION of about 50%
* What proportion of masks are worn incorrectly and how does that affect protection level?
  * Parameterization used in Jiminez: 30% effectiveness for SOURCE CONTROL and 25% effectiveness for INHALATION.
    * These will vary a lot by geography and community. It's also an easy parameter to adjust based on local information. (E.g., go to Walmart and School and look at what how well masks are worn.
  * About 50% of masks are worn poorly or very poorly. The proportion of poorly worn masks is higher for weaker masks. (A person wearing a bandana is more likely not to put in effort to wear protection right. A person wearing a superior mask is more likely to wear it right).
  * Overall, a reasonable guess is that overall mask effectiveness is only about 25-50% of what it would be if worn perfectly.
* [[Quanta / viral concentrations | Quanta viral concentrations]] as a function of disease severity/ asymptomaticity/load severity?
  * Quanta emissions is about 2 quanta/h for breathing, 25 quanta/hr for speaking, and up to 900 quanta/h for choir singing.
  * It may be that some people are less infective. If one is exposed to a low dose (or one's innate immune system combats the virus aggressively), viral replication and spread will be limited.
  * We already know that infectivity peaks in the early stages of the disease, maybe in the first 5 days. Symptoms tend to appear after 2 days. So day 1 and 2 are always without symptoms. Day 3, 4, 5 are without symptoms half the time. On day 6 and after, the infectivity goes down.
* [[Secondary Attack Rates at Home]]
  * 20-90%. With a midpoint of 50%.
* Infectivity of young people(by elementary, middle, and high school)
  * [[Secondary Attack Rates at School]] for details
  * [Italy data](https://www.medrxiv.org/content/10.1101/2020.11.17.20229583v1.full.pdf)  (Oct 2020) suggests a secondary attack rate of 3%. Total index cases was about 0.1% (43 out of 31,000)
  * Higher (6.64%) for high school. Lower for primary school (0.44%)
* Asymptomatic proportion
  * For adults (50%?)
  * For young people (by elementary, middle, and high school)
    * Guess: (50-90%)
    * Details: [[Asymptomatic Percentage in Young People]]
* Testing false positive and false negative
  * Harvard [link](https://www.health.harvard.edu/blog/which-test-is-best-for-covid-19-2020081020734)
  * Guess: false negatives = 30%. This is based on testing-as-performed. Most tests have false negatives that are very low (under 5%), but errors in lab procedures or handling can introduce more false negatives.


