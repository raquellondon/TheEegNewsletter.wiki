Welcome to the 4th edition of The EEG Newsletter!

This is where I share news about events happening in our community of EEG researchers, and other interesting EEG-related information. If you have news, vacancies or events you would like to share here, you can email me at raquel dot london at ugent dot be.

To subscribe, just send me an email or use [this link](https://99c2571c.sibforms.com/serve/MUIEAFx7I5R-eUefBqBz17cQOoGS2nExhijRZN5a0EsD03i5HMV2M-sTuLB7Ocxkez2fHcPKqN8x1GEFC73IqazQlWGn8PMV4YrOjVvOY0R8pU7vsa45bHd5o06MtA6k0hHeGlSOnFzM7q6E7OP9P93vDO79mS-rLTK9JooJmcOrVj83nRC61I3iNTvn21maoVf1whY8KZWCiTzq).

## In this edition:
[What is your experience with visualizing ERP's?](https://github.com/raquellondon/TheEegNewsletter/wiki/004%23-The-EEG-Newsletter#what-is-your-experience-with-visualizing-erps)<br/>
[How to power your EEG experiment - part 2](https://github.com/raquellondon/TheEegNewsletter/wiki/004%23-The-EEG-Newsletter#how-to-power-your-eeg-experiment---part-2)<br/>
[Events](https://github.com/raquellondon/TheEegNewsletter/wiki/004%23-The-EEG-Newsletter#events)<br/>
[Vacancies](https://github.com/raquellondon/TheEegNewsletter/wiki/004%23-The-EEG-Newsletter#vacancies)<br/>

### What is your experience with visualizing ERP's?
[Benedikt Ehinger](https://twitter.com/BenediktEhinger), [Vladimir Mikheev](https://twitter.com/veehimrimidal) and [René Skukies](https://twitter.com/theNeuroCookies) really want to hear from you, beginners and experts alike. They are planning to describe and improve current visualisation techniques. Let's all fill out their [survey](http://eeg-survey.s-ccs.de) and see what exciting stuff they come up with! Also, you can win one of three Muse S2 Gen EEG headsets.<br/>

[GO TO QUESTIONNAIRE](http://eeg-survey.s-ccs.de)
<br/>
![](https://github.com/raquellondon/FoodForTheEEGNewsletter/blob/main/ERP.png)

### How to power your EEG experiment - part 2

In [the first part of how to power your EEG experiment](https://github.com/raquellondon/TheEegNewsletter/wiki/003%23-The-EEG-Newsletter#how-to-power-your-eeg-experiment), I talked about the [online tool](https://shiny.york.ac.uk/powercontours/) created by [Baker et al. (2021)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8329985/). This tool allows us to find the optimal amount of participants and observations per participant to power our experiments. One challenge we face when using this tool, or any other type of a-priori power analysis, is the fact that we need to assume certain parameters of the data, such as standard deviations or effect-size, before they are collected.

#### Calculating effect size
As a brief reminder, effect size is the magnitude of the mean difference between groups or conditions, scaled by some measure of their (pooled) variance. For example, in a within-participant design where the effect is analyzed by a paired-samples t-test (or a one-sample t-test against 0) Cohen's d<sub>z</sub> can be used as a measure of effect size:

$$ \text{Cohen's }d_z = {M_{diff} \over \sqrt{sum(X_{diff} - M_{diff})^2 \over{N - 1}}} $$

In words; Cohen's d<sub>z</sub> equals the difference between conditions divided by the standard deviation of the difference scores. So, a d<sub>z</sub> of 1 indicates that the means differ by 1 standard deviation. For more on calculating and reporting effect sizes, this is a great intro: [Lakens, 2013 - Calculating and reporting effect sizes to facilitate cumulative science: a practical primer for t-tests and ANOVAs](https://www.frontiersin.org/articles/10.3389/fpsyg.2013.00863/full)

#### Why do we need to plan for a certain effect size?

Determining sample size and/or number of observations per participant based on an a-priori power analysis hinges on assuming a certain effect size. [Lakens (2022)](https://online.ucpress.edu/collabra/article/8/1/33267/120491/Sample-Size-Justification) illustrates the situation very clearly in his figure 2:
![](https://github.com/raquellondon/FoodForTheEEGNewsletter/blob/main/Lakens_fig2_resized.png)
*Figure 2. Null (d = 0, grey dashed line) and alternative (d = 0.5, solid black line) hypothesis, with = 0.05 and n = 80 per group.* 

From [Lakens (2022)](https://online.ucpress.edu/collabra/article/8/1/33267/120491/Sample-Size-Justification): "The left distribution (dashed line) is centered at 0. This is a model for the null hypothesis. If the null hypothesis is true a statistically significant result will be observed if the effect size is extreme enough \[...], but any significant result would be a Type I error (the dark grey areas under the curve).\[...] The right distribution (solid line) is centered on an effect of d = 0.5. This is the specified model for the alternative hypothesis \[...]. Even though there is a true effect, studies will not always find a statistically significant result. This happens when, due to random variation, the observed effect size is too close to 0 to be statistically significant. Such results are false negatives (the light grey area under the curve on the right). To increase power, we can collect a larger sample size \[*or increase the number of observations per participant*]. As the sample size \[*or measurement precision*] increases, the distributions become more narrow, reducing the probability of a Type II error."

How, then, should we choose the effect size to plan for? 

#### How to decide on which effect size to plan for

[Lakens (2022)](https://online.ucpress.edu/collabra/article/8/1/33267/120491/Sample-Size-Justification) discusses multiple strategies to help decide which effect size to plan for. 

When conducting an a-priori power analysis, one common strategy is to think about the *expected* effect size. This can be done by referring to previous studies or meta-analyses, or by using a theoretical model. Lakens offers a few important caveats:
1. Estimates based on published effect sizes might be inflated due to publication bias.
2. Pilot studies are not a good place to source effect size expectations, since small samples are not reliable.

In the next newsletter, I'll make a compilation of literature for sourcing expected effect sizes for common EEG phenomena. Lakens' preferred strategy, however, is most clearly stated here:

[![image](https://github.com/raquellondon/FoodForTheEEGNewsletter/blob/main/220753877-e3366d3e-16f9-4f72-8017-3dad4e9d5f2e.png)](https://mastodon.social/@lakens/109827366510363616)

He writes: "It can be challenging to determine the smallest effect size of interest whenever theories are not very developed, or when the research question is far removed from practical applications, but it is still worth thinking about which effects would be too small to matter.[...] The population effect size is always uncertain (indeed, estimating this is typically one of the goals of the study), and therefore whenever a study is powered for an expected effect size, there is considerable uncertainty about whether the statistical power is high enough to detect the true effect in the population. However, if the smallest effect size of interest can be specified and agreed upon after careful deliberation, it becomes possible to design a study that has sufficient power (given the inferential goal to detect or reject the smallest effect size of interest with a certain error rate)."

### Events
**28-Feb-23 Victor Jirsa, Petra Ritter, Pieter Roelfsema and Liesbet Peeters** <br/>
[EBRAINS - A solution-driven approach to enable brain science and technologies](https://biotech-atelier.com/ba2023/ebrains/#registration) <br/>
10:00 (CET) Online 90-minute conference <br/>

**April 17-26 2023**<br/>
[BCI & Neurotechnology Spring School 2023](https://www.gtec.at/spring-school-2023/)<br/>
Online, free conference (GMT Vienna)<br/>

**04-May-23 Raquel London (Ghent University)** <br/>
How to increase the power of your EEG analyses. <br/>
12:00 (Lunch seminar - FPPW Dunantlaan 2, Gent, auditorium 3) <br/>

**12-May-23 Anne Keitel (University of Dundee) & Christian Keitel (University of Stirling)** <br/>
Frequency tagging and neural entrainment. <br/>
13:00 - 17:00 (EEG Seminar series, FPPW Dunantlaan 2, Gent)  <br/>
https://github.com/eeg-ugent/seminars/wiki/EEG-Seminars

**22-26 May 2023**<br/>
Advanced MEG/EEG toolkit at the Donders<br/>
https://www.fieldtriptoolbox.org/workshop/toolkit2023/<br/>

**June 27-30 [International Multisensory Research Forum](https://imrf2023.sciencesconf.org/)** <br/>
Symposium submissions close March 1st <br/>
Abstract submissions close March 22nd <br/>

**June 2023 Body-Brain Waves**<br/>
Cognitive Neuroscience conference in Salerno, Italy<br/>

**16-19 October 2023 [Cutting Gardens 2023](https://cuttinggardens2023.org/) (M)EEG methods conference** <br/>
This multi-hub meeting is all about cutting edge (M)EEG methods. Hubs (gardens) are sprouting in Ghent (BE), Berlin (DE), Donostia (San Sebastián, ES), Belgrade (CS), Nijmegen (NL), Bornemouth (UK), Lyon (FR), Paraná (AR), Santiago (CL), San Diego (US), Montréal (CA), La Habana (CU), Dundee (SC), Caen (FR), Genova (IT), Roma (IT), Regensburg (DE), Groningen (NL), Chengdu (CN).


### Vacancies

#### PhD
[Université Libre de Bruxelles, BE - Call for the international PhD program](https://uni.ulb.ac.be/phd-program/)<br/>
[Birckbeck, University of London, UK - Sensory sampling, oscillations, psychophysics, computational modelling](https://www.findaphd.com/phds/project/oscillatory-rhythms-of-sensory-sampling-fully-funded-phd/?d5780p154698)<br/>
[Université Paris Sciences et Lettres, FR - Decoding communication from brain recordings: building the next generation of brain computer interfaces](https://euraxess.ec.europa.eu/jobs/66405)<br/>
[Université Paris Sciences et Lettres, FR - Linking Linguistics and Brain Dynamics with Deep Language Models](https://euraxess.ec.europa.eu/jobs/67064)<br/>
[Universität Bielefeld, DE - The mechanisms underlying hearing and multisensory perception](https://uni-bielefeld.hr4you.org/job/view/2142/research-position-phd-candidate?page_lang=en)<br/>

#### Post-Doc
[Durham University, UK - Cognitive and neural underpinnings of familiar face recognition](https://www.jobs.ac.uk/job/CWY973/postdoctoral-research-associate)<br/>
[Birckbeck, University of London, UK - Sensory sampling, oscillations, psychophysics, computational modelling](https://www.jobs.ac.uk/job/CWY349/postdoctoral-researcher)<br/>
[King's college London, UK - Neural and computational processes of pathological worry](https://jobs.kcl.ac.uk/gb/en/job/060948/Postdoctoral-Research-Associate)<br/>
[University of Tübingen, DE - Neural and computational bases of decision making and mental illnesses](https://devcompsy.org/join-the-lab/)<br/>
[Centre de Recherche de Cerveau et Cognition, Toulouse, FR - The role of travelling waves in cognition](https://artipago.github.io/open%20positions/)<br/>
[Institute of Neuroscience, UC Louvain, BE - Brain stimulation to modulate pain perception in humans](https://uclouvain.be/fr/instituts-recherche/ions/jobs.html)<br/>
[Johannes Gutenberg Universität, Mainz, DE - Development of novel real time, closed loop EEG triggered brain stimulation protocols](https://www.dropbox.com/s/pe7lag464mc6qy7/PostDoc_Position_CLOSED-LOOP.pdf?dl=0)<br/>
[Indian Institute of Technology, Jodhpur, IN - tACS modulation of multisensory integration using AV stimuli and source EEG brain connectivity and dynamics](https://twitter.com/dynamicdip/status/1627548042416234496)<br/>
