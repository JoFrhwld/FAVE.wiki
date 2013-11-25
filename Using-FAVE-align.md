FAVE-align is built upon [the Penn Phonetics Lab Forced Aligner, or p2fa](http://www.ling.upenn.edu/phonetics/p2fa/). Its acoustic models were trained on 25 hours of hand aligned US Supreme Court oral arguments. For more information, see:

    Yuan, Jiahong., & Liberman, Mark. (2008). Speaker identification on the SCOTUS corpus. In Proceedings of Acoustics, '08.

In using FAVE-align, there are two key steps.

1. Checking the transcription for out-of-dictionary words, and providing necessary transcriptions.
2. Aligning the transcription to the audio.

# The Transcription

You must provide a transcription to FAVE-align for it to align to the audio. There is a very strict format which must be adhered to in order for FAVE-align to interpret the transcription. There must be 5, tab-delimited columns:

1. A brief code for the speaker
2. The speaker's full name or pseudonym
3. An onset time, in seconds
4. An offset time, in seconds
5. A transcription of the speech between the onset and offset times

It will look something like this:

    JF	Josef Fruehwald	4.151	4.586	Yeah?
    JF	Josef Fruehwald	13.594	14.279	(( ))
    JF	Josef Fruehwald	20.604	21.601	Yeah you do. You do.
    JF	Josef Fruehwald	22.283	23.607	Are -- are you working or --
    JF	Josef Fruehwald	24.494	25.614	Okay. Okay.
    JF	Josef Fruehwald	26.276	26.93	What's
    JF	Josef Fruehwald	28.093	28.524	here?
    JF	Josef Fruehwald	31.933	34.136	{LG} Well -- well no, it's just
    JF	Josef Fruehwald	34.196	38.706	Um I -- I -- I -- I have some questions, but -- but really just -- I'm really --
    JF	Josef Fruehwald	39.476	41.759	{LG} Well that's good.
    JF	Josef Fruehwald	42.028	42.57	That's good.
    JF	Josef Fruehwald	42.791	44.041	Well what -- how -- how old are you?

This transcription can be automatically exported from [ELAN](http://tla.mpi.nl/tools/tla-tools/elan/). We strongly recommend referring to the [FAVE introduction to ELAN](http://fave.ling.upenn.edu/downloads/ELAN_Introduction.pdf), and the [FAVE transcription guidelines](http://fave.ling.upenn.edu/downloads/Transcription_guidelines_FAAV.pdf) at the *beginning* of a research project.

# Checking for out-of-dictionary words

FAVE-align looks up words from the orthographic transcription you provide in [the CMU pronouncing dictionary](http://www.speech.cs.cmu.edu/cgi-bin/cmudict). cmudict is rather large, but it will inevitably not contain many entries for words which appear in even moderately long recordings. You'll have to provide these out-of-dictionary words yourself.