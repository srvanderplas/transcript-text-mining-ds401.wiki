Forensic practitioners testify in court about the quality of the evidence, the strength of the conclusions, and the implications for the defendant and prosecution. However, over the past 40 years, the recommendations for how examiners should testify have changed significantly. In order to determine how much examiners' testimony has changed, however, we have to be able to read old court transcripts and identify the portions containing forensic expert testimony.

Many old court transcripts are stored on paper, and must be OCR'd (optical character recognition) in order to be made machine-readable. Our first step will be to develop a pipeline to automatically clean and OCR PDFs of transcripts.

These files will vary a LOT in quality - here are 3 consecutive pages from a single file

The good | The bad | The ugly
-------- | ---------- | ----------
![Already OCR'd, clearly computer typed, in a modern font, with no distortion or additional noise to speak of.](images/the-good.png) | ![The very next page of the same pdf. Manual annotations, handwriting, copier noise, but font is relatively clear and un-distorted](images/the-bad.png) | ![Page 3 - horrible amounts of noise, some of the text is unreadable, may be partially salvageable.](images/the-ugly.png)

In the first stage of the project, you might want to come up with a triage plan. Create folders of PDFs that are relatively similar in format, and work through each folder separately, using tools suited to the particular problem. At the end, we'd like to be able to read the transcripts, but if we can avoid having to manually type out the entire thing, that would be good.