Welcome to the first edition of The EEG Newsletter!

This is where I share news about events happening in our community of EEG researchers, and other interesting EEG-related information. If you have news you would like me to share here you can email me at raquel dot london at ugent dot be.

## In this edition:

[Classic paper - Do's and don'ts in ERP research](https://github.com/raquellondon/TheEegNewsletter/wiki/001%23-The-EEG-Newsletter#dos-and-donts-in-erp-research) 
[Q&A - Which taper should I use?](https://github.com/raquellondon/TheEegNewsletter/wiki/001%23-The-EEG-Newsletter#qa---which-taper-should-i-use)<br/>
[Upcoming events](https://github.com/raquellondon/TheEegNewsletter/wiki/001%23-The-EEG-Newsletter/_edit#upcoming-events)<br/>
[Vacancies](https://www.researchgate.net/job/987166_PhD_in_Generating_artificial_EEG_by_combining_AI_and_cognitive_models_10_FTE)

### Classic paper - Do's and don'ts in ERP research

When conducting an EEG study, many decisions have to be made. While there is usually no “one right way” to do things, this classic paper about the do’s and don’ts of ERP studies is a great place to start. 
<details><summary>keep reading...
</summary>
<p>
[Picton, T. W., Bentin, S., Berg, P., Donchin, E., Hillyard, S. A., Johnson, R., ... & Taylor, M. J. (2000). Guidelines for using human event-related potentials to study cognition: recording standards and publication criteria. Psychophysiology, 37(2), 127-152.](https://onlinelibrary.wiley.com/doi/epdf/10.1111/1469-8986.3720127)<br/>

There is one particular point I think is worth highlighting:<br/>

“The Hypotheses of the Experiment(s) Should Be Stated Clearly <br/>
Specific hypotheses and predictions about the experimental results must be derived from the rationale. (…) Although true for all areas of research, loosely motivated “shots in the dark” are particularly dangerous in studies in which data are abundant. The overwhelming amount of ERP data along the time and scalp-distribution dimensions can easily lead to incorrect post hoc conclusions based on trial-and-error analyses of multiple time epochs and electrode sites. (…) Hypotheses should therefore describe particular ERP measurements (e.g., that the experimental manipulation will increase the latency of the P300 wave) rather than nonspecific ERP changes (e.g., that the experimental manipulation will change the ERP in some way).”
</p>
</details>

### Q&A - Which taper should I use?

I recently was asked which taper would be best for time-frequency analysis with a focus on frequencies below 30 Hz. There are a number of different tapers available in toolboxes such as Fieldtrip, Eeglab, MNE etc. and often a particular taper is used as a default when calling time-frequency functions in these toolboxes. While the default will probably work fine in most cases, I think it can be worth checking whether another type of taper could be better.
<details><summary>keep reading...
</summary>
<p>

Three of the most commonly used methods for time-frequency analysis are Morlet wavelet convolution, short-time FFT and the Hilbert-filter method. In each of these methods a single taper is used to avoid edge artefacts. These methods can all be quite temporally precise, especially Morlet wavelet convolution. But, there is a trade-off at play. If the effect of interest is present, but short-lived and jittered across trials, this temporal precision might make this effect difficult to find since there might be very little overlap in time across trials. The risk of this happening is smaller for lower frequencies, since lower frequency dynamics play our over longer time-frames, while higher frequency events can appear and disappear much faster. So, especially when working with higher frequencies, people often choose to use the multitaper method. In the multitaper method, a sequence of orthogonal tapers is used that each enhance and attenuate different timepoints along the segment. An FFT is computed for the same segment using each of these tapers. Then, the frequency spectra produced by each taper are averaged together. While this method offers lower temporal precision, it increases the probability of finding effects that are short-lived and not precisely time-locked. 

Sources: <br/>
[Video on multitaper](https://www.youtube.com/watch?v=qIlVpZB4u8A&list=PLn0OLiymPak3jjr0hHI9OFXuQyPBQlFdk&index=4) by [Mike X. Cohen](https://mikexcohen.com/) <br/>

https://www.fieldtriptoolbox.org/tutorial/timefrequencyanalysis/<br/>
https://www.fieldtriptoolbox.org/example/effects_of_tapering/<br/>
</p>
</details>

### Upcoming Events

**19-jan-23 Remi Gau** 
>Brain imaging data structure (BIDS) for MRI and EEG data. <br/>
>15:00 (CCN talk: room 4.2, Dunant 2)  <details><summary>click here for the abstract</summary><p>
The brain imaging data structure (BIDS) is fast becoming the main standard to organize raw neuroimaging data. Having your data in BIDS offers many downstream advantages to users: use of standardized pipelines, facilitate data sharing and reuse… But getting your data to be BIDS compliant can also be a source of much frustration. Especially when it is the first time you are dealing with neuroimaging data. This talk aims to reduce that frustration by giving a quick overview of the data management principles that underpin BIDS and give pointers to help you get started.
</p>
</details>

### Vacancies
[PHD IN GENERATING ARTIFICIAL EEG BY COMBINING AI AND COGNITIVE MODELS (1.0 FTE) at University of Groningen in Groningen, NETHERLANDS](https://www.researchgate.net/job/987166_PhD_in_Generating_artificial_EEG_by_combining_AI_and_cognitive_models_10_FTE)


