Welcome to the first edition of The EEG Newsletter!

This is where I share news about events happening in our community of EEG researchers, and other interesting EEG-related information. The newsletter is released every two weeks on Tuesdays. 

## In this edition:

[Do's and don'ts in ERP research](https://github.com/raquellondon/TheEegNewsletter/wiki/001%23-The-EEG-Newsletter#dos-and-donts-in-erp-research)<br/>
[Q&A - Which taper should I use?](https://github.com/raquellondon/TheEegNewsletter/wiki/001%23-The-EEG-Newsletter#qa---which-taper-should-i-use)<br/>
[Upcoming events](https://github.com/raquellondon/TheEegNewsletter/wiki/001%23-The-EEG-Newsletter/_edit#upcoming-events)<br/>

### Do's and don'ts in ERP research

When conducting an EEG study, there is a daunting amount of decisions to be made. While there is usually no “one right way” to do things, this classic paper about the do’s and don’ts of ERP studies is a great place to start. 
<details><summary>keep reading...
</summary>
<p>
Picton, T. W., Bentin, S., Berg, P., Donchin, E., Hillyard, S. A., Johnson, R., ... & Taylor, M. J. (2000). Guidelines for using human event-related potentials to study cognition: recording standards and publication criteria. Psychophysiology, 37(2), 127-152.<br/>

There is one particular point I think is worth highlighting:<br/>

“The Hypotheses of the Experiment(s) Should Be Stated Clearly 
Specific hypotheses and predictions about the experimental results must be derived from the rationale. (…) Although true for all areas of research, loosely motivated “shots in the dark” are particularly dangerous in studies in which data are abundant. The overwhelming amount of ERP data along the time and scalp-distribution dimensions can easily lead to incorrect post hoc conclusions based on trial-and-error analyses of multiple time epochs and electrode sites. (…) Hypotheses should therefore describe particular ERP measurements (e.g., that the experimental manipulation will increase the latency of the P300 wave) rather than nonspecific ERP changes (e.g., that the experimental manipulation will change the ERP in some way).”
</p>
</details>

### Q&A - Which taper should I use?

I recently was asked which taper would be best for time-frequency analysis with a focus on frequencies below 30 Hz. There are a number of different tapers available in toolboxes such as Fieldtrip, Eeglab, MNE etc. and often a particular taper is used as a default when calling time-frequency functions in these toolboxes. While the default will probably work fine in most cases, I think it can be worth checking whether another type of taper could be better.
<details><summary>keep reading...
</summary>
<p>

Complex wavelet convolution (where the signal is convolved with a wavelet created by multiplying a sinewave with a Gaussian taper) is very temporally precise. But, there is a trade-off at play. If the effect is jittered across trials, this temporal precision might make it difficult to find this effect if there is very little overlap in time across trials. The risk of this happening is smaller for lower frequencies, since lower frequency dynamics play our over longer time-frames, while higher frequency events can appear and disappear much faster. So, especially when working with higher frequencies, people often choose to use the multitaper method:

Sources: <br/>
[Video on multitaper](https://www.youtube.com/watch?v=qIlVpZB4u8A&list=PLn0OLiymPak3jjr0hHI9OFXuQyPBQlFdk&index=4) by [Mike X. Cohen](https://mikexcohen.com/) <br/>

https://www.fieldtriptoolbox.org/tutorial/timefrequencyanalysis/<br/>
https://www.fieldtriptoolbox.org/example/effects_of_tapering/<br/>

### Upcoming Events

Jan 19th at 15:00 (CCN talk: room 4.2, Dunant 2) 
**Remi Gau** will speak about brain imaging data structure (BIDS) for MRI and EEG data.  
<details><summary>read the abstract</summary><p>
The brain imaging data structure (BIDS) is fast becoming the main standard to organize raw neuroimaging data. Having your data in BIDS offers many downstream advantages to users: use of standardized pipelines, facilitate data sharing and reuse… But getting your data to be BIDS compliant can also be source of much frustration. Especially when it is the first time you are dealing with neuroimaging data. 
This talk aims to reduce that frustration by:
1.	Giving a quick overview of the data management principles that underpin BIDS. Remembering and following a rule is always easier when you understand why the rule was put in place: so I will spend a bit of time explaining the reason why BIDS is structured the way it is. 
2.	Giving pointers and tips to convert and validate your datasets. Using automated BIDS converters is recommended, but It can be hard to know which one to use. I will try to give pointers to help you choose and get started.
</p>
</details>
