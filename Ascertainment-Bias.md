## Working Hypothesis
recommend: The Ascertainment Bias should be set to 3.0.

related: [[Ascertainment Bias in Schools]]

## Details
Ascertainment bias refers to the under-detection of positive cases. Not everyone gets tested who gets sick.

Ascertainment bias would be 1.0 (no bias) if everyone were detected to be sick. Ascertainment bias of 3.0 means that for every one person who is confirmed positive via a test, there are 2 people who would have been positive but were never tested.


The early numbers for ascertainment bias were about 10.0, or maybe 5.0 if there is more testing. See the [GA-tech article in Nature](https://www.nature.com/articles/s41562-020-01000-9#Sec6). However, looking at the CDC Commercial Laboratory Seroprevalence, the ascertainment bias appears to be closer to 3.0, at least as of Oct 2020. See [link](https://covid.cdc.gov/covid-data-tracker/#national-lab). They do not report ascertainment bias directly, but they show the total cases and the number of estimated infections in the state detail. See screenshot:

![](https://i.imgur.com/zyLsViN.png)

Hence, this is a more recent ascertainment bias number than GA Tech's calculator currently uses and I recommend using 3.0.

The ascertainment bias result does vary across states. I didn't download the data and run it state by state, but here are a few numbers.  

* Vermont: Ascertainment Bias of 1.0.
* Louisiana: 2.6
* California: 1.9
* New York: 8.5. (note: this may be because there were many untested cases before the testing rampup around May/June)

These are the ascertainment biases for TOTAL cases. If one is looking at community prevalence, one would want to think about ascertainment of recent cases, ignoring the >100.0 biases when tests were severely limited. Hence, I think a reasonable number for the ascertainment bias for infection simulations is 3.0.
