Welcome to the first edition of The EEG Newsletter!

This is where I share news about events happening in our community of EEG researchers, and other interesting EEG-related information. If you have news you would like to share here you can email me at raquel dot london at ugent dot be.

## In this edition:

[Resources - Lectures from the Practical (M)EEG training](https://github.com/raquellondon/TheEegNewsletter/wiki/001%23-The-EEG-Newsletter/_edit#resources---lectures-from-the-practical-meeg-training)<br/>
[Classic paper - Do's and don'ts in ERP research](https://github.com/raquellondon/TheEegNewsletter/wiki/001%23-The-EEG-Newsletter#dos-and-donts-in-erp-research) <br/>
[Q&A - Should I use a multitaper?](https://github.com/raquellondon/TheEegNewsletter/wiki/001%23-The-EEG-Newsletter#qa---which-taper-should-i-use)<br/>
[Upcoming events](https://github.com/raquellondon/TheEegNewsletter/wiki/001%23-The-EEG-Newsletter/_edit#upcoming-events)<br/>
[Vacancies](https://www.researchgate.net/job/987166_PhD_in_Generating_artificial_EEG_by_combining_AI_and_cognitive_models_10_FTE)

### Resources - Lectures from the Practical (M)EEG training

Last December, Mengqiao Chai and I participated in the [PracticalMEEG2022](http://practicalmeeg2022.org/) workshop in Aix-en-Provence. It was fun, and I highly recommend this workshop for people relatively new to (M)EEG analysis. The plenary lectures from this edition are now online:<br/>

[Maximilien Chaumon - Good practice in (M)EEG research](https://www.youtube.com/watch?v=JU3pJFvKC2A)<br/>
[Johanna Wagner - Importing, cleaning and preprocessing data](https://www.youtube.com/watch?v=FSbC78koI0w)<br/>
[Robert Oostenveld - ERP's and ERF's](https://www.youtube.com/watch?v=P982Y39jANA)<br/>
[Natalie Schaworonkow - Spectral and Time-Frequency Analysis](https://www.youtube.com/watch?v=BFYu2PemlWM)<br/>
[Britta Westner - Source reconstruction](https://www.youtube.com/watch?v=kCNpFraJPEY)<br/>
[Robert Oostenveld - Cluster-based permutation testing](https://www.youtube.com/watch?v=bvcPzBdmfTM)<br/>

### Classic paper - Do's and don'ts in ERP research

When conducting an EEG study, many decisions have to be made. There is usually no “one right way” to do things, but this classic paper about the do’s and don’ts of ERP studies is a great place to start. 
<details><summary>keep reading...
</summary>
<p>

[Picton, T. W., Bentin, S., Berg, P., Donchin, E., Hillyard, S. A., Johnson, R., ... & Taylor, M. J. (2000). Guidelines for using human event-related potentials to study cognition: recording standards and publication criteria. Psychophysiology, 37(2), 127-152.](https://onlinelibrary.wiley.com/doi/epdf/10.1111/1469-8986.3720127)
<br/>

#### My favorite paragraph:<br/>

“The Hypotheses of the Experiment(s) Should Be Stated Clearly <br/>

(…) Although true for all areas of research, loosely motivated “shots in the dark” are particularly dangerous in studies in which data are abundant. The overwhelming amount of ERP data along the time and scalp-distribution dimensions can easily lead to incorrect post hoc conclusions based on trial-and-error analyses of multiple time epochs and electrode sites. (…) Hypotheses should therefore describe particular ERP measurements (e.g., that the experimental manipulation will increase the latency of the P300 wave) rather than nonspecific ERP changes (e.g., that the experimental manipulation will change the ERP in some way).”
</p>
</details>

### Q&A - Should I use a multitaper?

Most methods for time-frequency analysis use a single taper to avoid [spectral leakage](https://en.wikipedia.org/wiki/Spectral_leakage) caused by windowing. While this will probably work well enough in most cases, it can be worth to give tapering some thought.
<details><summary>keep reading...
</summary>
<p>

Common methods such as the [Short-time Fourier transform](https://en.wikipedia.org/wiki/Short-time_Fourier_transform) and [wavelet convolution](https://en.wikipedia.org/wiki/Continuous_wavelet_transform#Applications_of_the_wavelet_transform) use a single taper and have a good to excellent temporal precision. This comes with a potential cost though. If the effect of interest is short-lived and not exactly time-locked across trials, there is risk of the events not overlapping in time, which reduces the chance of being visible in the trial-averaged spectrum. For lower frequency dynamics, this risk is low, since they tend to play our over longer time-frames. Higher frequency events, however, can appear and disappear much faster.  <br/> 
When working with higher frequencies, the [multitaper](https://en.wikipedia.org/wiki/Multitaper) method might be an option to consider. A sequence of orthogonal tapers ("Slepian sequence" or "discrete prolate spheroidal sequences" (DPSS)) is used where each enhances and attenuates different timepoints along the data segment. An [FFT](https://en.wikipedia.org/wiki/Fast_Fourier_transform) is computed for the same segment using each of the tapers in the sequence. Since the DPSS tapers are uncorrelated, the tapered segments can be treated as independent trials of the same condition, and averaged together for one final resulting spectrum. This method offers lower temporal precision, but increases the probability of finding high-frequency effects that are short-lived and not precisely time-locked. 

![Prerau MJ, Bianchi MT, Brown RE, Ellenbogen JM, Patrick PL. Sleep Neurophysiological Dynamics Through the Lens of Multitaper Spectral Analysis. Physiology (Bethesda). 2017 Jan;32(1):60-92. Review. PubMed PMID: 27927806.](https://camo.githubusercontent.com/67bfbd955460754cb2ac061a67231fcbd9ea590be49a7132d3145b2d1c221b07/68747470733a2f2f7072657261752e6277682e686172766172642e6564752f696d616765732f6d756c746974617065725f6469616772616d2e706e67)

The multitaper method - Image from [Prerau et al. (2017)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5343535/)

For more details: <br/>
[Video on multitaper](https://www.youtube.com/watch?v=qIlVpZB4u8A&list=PLn0OLiymPak3jjr0hHI9OFXuQyPBQlFdk&index=4) by [Mike X. Cohen](https://mikexcohen.com/) <br/>
https://www.fieldtriptoolbox.org/tutorial/timefrequencyanalysis/<br/>
https://www.fieldtriptoolbox.org/example/effects_of_tapering/<br/>
https://prerau.bwh.harvard.edu/publications/Physiology_Bethesda_2017_Prerau.pdf
</p>
</details>

### Upcoming Events

**19-Jan-23 Remi Gau (UCLouvain)** <br/>
Brain imaging data structure (BIDS) for MRI and EEG data. <br/>
15:00 (CCN talk: FPPW Dunantlaan 2, Gent, room 4.2)  <details><summary>click here for the abstract</summary><p>
The brain imaging data structure (BIDS) is fast becoming the main standard to organize raw neuroimaging data. Having your data in BIDS offers many downstream advantages to users: use of standardized pipelines, facilitate data sharing and reuse… But getting your data to be BIDS compliant can also be a source of much frustration. Especially when it is the first time you are dealing with neuroimaging data. This talk aims to reduce that frustration by giving a quick overview of the data management principles that underpin BIDS and give pointers to help you get started.
</p>
</details>

**04-May-23 Raquel London (Ghent University)** <br/>
How to increase the power of your EEG analyses. <br/>
12:00 (Lunch seminar - FPPW Dunantlaan 2, Gent, auditorium 3) <br/>

**12-May-23 Anne Keitel (University of Dundee) & Christian Keitel (University of Stirling)** <br/>
Frequency tagging and neural entrainment. <br/>
13:00 - 17:00 (EEG Seminar series, FPPW Dunantlaan 2, Gent)  <br/>
https://github.com/eeg-ugent/seminars/wiki/EEG-Seminars

### Vacancies
[PHD IN GENERATING ARTIFICIAL EEG BY COMBINING AI AND COGNITIVE MODELS (1.0 FTE) at University of Groningen in Groningen, NETHERLANDS](https://www.researchgate.net/job/987166_PhD_in_Generating_artificial_EEG_by_combining_AI_and_cognitive_models_10_FTE)


