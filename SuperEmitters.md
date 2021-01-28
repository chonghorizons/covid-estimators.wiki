# Current Hypothesis:
Most cases (emitters) probably infect less than 1 other person.  (those below the median value)

But about 1 in 10 cases (90th percentile) can infect a few dozen. 

And 1 in 100 cases (99th percentile) can infect a few hundred (direct secondary infections from 1 index case)

## Details

Eyeballing https://www.medrxiv.org/content/10.1101/2021.01.04.21249236v1.full.pdf (saliva data, not PCR nasopharyngeal) and https://twitter.com/linseymarr/status/1348386351654252550,

RNA loads are about 10^2 to 10^10 GE/ml, with a median of 10^6. 

The mean of the log10'ed variable is about 6, with a standard deviation of about 2. 

However, since this is a [log normal](https://en.wikipedia.org/wiki/Log-normal_distribution) distribution, this means the median is not the mean of the unlogged distribution. The mean is 10^(mean + 0.5*stdDev^2), or 10^8.

More interesting is the infectivity distribution.

* The median case is 10^6 GE/mL
* The 90th percentile is 1.28\*stdDev or 10^(6+1.28\*2) = 10^(8.56). This is 363 times as much GE/ml concentration as the median.
* the 99th percentile is 2.33\*stdDev of 10^(6+2.33\*2) = 10^(10.66). This is 45700 times as much GE/ml concentration as the median.
NOTE: Someone, please check my probability understanding. It's easy I might be using the wrong formula. But the intuition is right.

### Calculator
I added a superemitter calculator. Given a range of RNA concentration loads, it calculates useful parameters of infectivity share.

https://observablehq.com/@chonghorizons/covid-superemitters



### Protection level needed
When looking at the 90th percentile and 99th percentile of cases, the virus can easily blow right past good ventilation as well as N95 masks. Avoidance of crowds and time exposure are the big things to do. And, of course, I'm a fan of http://viralhelmets.com that have 99.99% filtration.

I think you have to do about 10000 times better than (casual mask + 6ft + half crowded spaces + 3ACH) to really stop the virus in the 99th percentile cases.

You can check that logic by looking at https://observablehq.com/@chonghorizons/covid-individual-event-risk-calculator-v0-2 and trying out different protection levels for workplaces.

If you know six-sigma or any process control / quality control system, you can't just target the average case. You go for the **outliers**.

* What the CDC is recommending is probably sufficient for 50%-75% of the cases (maybe up to probably 10^7 RNA/ml concentration). 
* Beyond that, one needs much higher levels of protection of [CAPTIVE model parameters](https://www.covidestimators.org/misc/captive-model) as a multi-layered approach.

Unfortunately, also. It seems like disease severity is only weakly associated with emitting concentration. (see first quoted article). It's statistically significant, but that still means many asymptomatic people can be very high carriers.  An interesting question is what the 99th percentile of "no symptom" (pre- and a-symptomatic) would be. It's probably lower than the global 99th percentile (severe, mild, and asymptomatic cases)

NOTE also that the virus concentration spikes earlier on and fades later as the immune system is activated. This is touched upon by the false negative PCR test rate discussed here: https://www.medrxiv.org/content/10.1101/2020.04.05.20053355v1.full.pdf



