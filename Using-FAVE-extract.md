Currently, FAVE-extract is set up so that it must be run from the main directory of the FAVE-extract package.
To run FAVE-extract, three arguments are required:  

* the WAV file containing the speech data, 
* the TextGrid file containing the alignments, 
* and the name of an output file for the extracted formants.

So, in the directory `FAVE-extract`, type:

    python bin/extractFormants.py filename.wav filename.TextGrid outputFile

## Adjusting Configuration Options

There are many configuration parameters that can alter the behavior of extractFormants.
The user can modify their values by creating a config file; otherwise, default values will be set internally.
You can call the config file anything, but conventionally it will be called `config.txt`.
To pass the config options to `extractFormants.py`, add `+config.txt` to the call.
Any option you set in the config file could also be passed as flags to the call.

    python bin/extractFormants.py +config.txt filename.wav filename.TextGrid outputFile

The syntax of the config file is as follows:

```
--flag
value
```

That is, you should include the specific flag one one line, and any value you want to pass to it on the following line. 
The config file that currently comes with FAVE reads like so:

```
--outputFormat
txt
--speechSoftware
Praat
--formantPredictionMethod
mahalanobis
--measurementPointMethod
faav
--nSmoothing
12
--remeasure
--vowelSystem
phila
```

Taking config file item by item:

```
--outputFormat
txt
```

The output format of the data from extract formants should be a tab delimited file.

---

```
--speechSoftware
Praat
```

Use Praat to do the LPC analyses.

---

```
--formantPredictionMethod
mahalanobis
```

Use the mahalanobis method to set the LPC parameters. (Recommended. This is a large part of FAVE's "special sauce".)

---

```
--nSmoothing
12
```

Smooth the formant tracks based on a linear smooth of the 12 adjacent samples.

---

```
--remeasure
```

To re-estimate formant values based on the speaker's own distribution of data (recommended).

--- 

```
--vowelSystem
phila
```

Recode the CMU transcription assuming a Philadelphia sound system.

Here is a list of all of the configuration parameters that can be set by the user in the config file, along with their possible values and the default value that is set internally (the default value is listed first surrounded by asterisks).


Parameter | default (other) | Description
---------| ---------------|------------
`--candidates` | |          Return all candidate measurements in output
`--case` | `upper` (`lower`) | Return word transcriptions in specified case.
`--covariances` | `covs.txt` |  covariances, required for mahalanobis method
`--formantPredictionMethod` | `mahalanobis` (`default`)  | Formant prediction method
`--maxFormant` | `5000` | changed if using mahalanobis method
`--means` | `means.txt` | mean values, required for mahalanobis method
`--measurementPointMethod` | `faav` (`fourth, third, mid, lennig, anae, maxint`) | Method for determining measurement point
`--minVowelDuration` | 0.05 | Minimum duration in seconds, below which vowels won't be analyzed.
`--multipleFiles` | |Interpret positional arguments as files of listed .wav, .txt and output files.
`--nFormants` | `5` | Specify the order of the LPC analysis to be conducted
`--noOutputHeader` |  |    Don't include output header in text output.
`--nSmoothing` | `12` | Specifies the number of samples to be used for the smoothing of the formant tracks.
`--onlyMeasureStressed` | | Only measure stressed vowels


`--outputFormat` {txt,text,plotnik,Plotnik,plt,both}, -o {txt,text,plotnik,Plotnik,plt,both}
                        Output format. Tab delimited file, plotnik file, or
                        both.
  --preEmphasis PREEMPHASIS
                        The cut-off value in Hz for the application of a 6
                        dB/octave low-pass filter.
  --phoneset PHONESET, -p PHONESET
  --pickle              save vowel measurement information as a picklefile
  --remeasurement       Do a second pass is performed on the data, using the
                        speaker's own system as the base of comparison for the
                        Mahalanobis distance
  --removeStopWords     Don't measure vowels in stop words.
  --speechSoftware {praat,Praat,esps,ESPS}
                        The speech software program to be used for LPC
                        analysis.
  --speaker SPEAKER, -s SPEAKER
                        *.speaker file, if used
  --stopWords STOPWORDS [STOPWORDS ...]
                        Words to be excluded from measurement
  --stopWordsFile STOPWORDSFILE, -t STOPWORDSFILE
                        file containing words to exclude from analysis
```
  --candidates          Return all candidate measurements in output
  --case {lower,upper}  Return word transcriptions in specified case.
  --covariances COVARIANCES, -r COVARIANCES
                        covariances, required for mahalanobis method
  --formantPredictionMethod {default,mahalanobis}
                        Formant prediction method
  --maxFormant MAXFORMANT
  --means MEANS, -m MEANS
                        mean values, required for mahalanobis method
  --measurementPointMethod {fourth,third,mid,lennig,anae,faav,maxint}
                        Method for determining measurement point
  --minVowelDuration MINVOWELDURATION
                        Minimum duration in seconds, below which vowels won't
                        be analyzed.
  --multipleFiles       Interpret positional arguments as files of listed
                        .wav, .txt and output files.
  --nFormants NFORMANTS
                        Specify the order of the LPC analysis to be conducted
  --noOutputHeader      Don't include output header in text output.
  --nSmoothing NSMOOTHING
                        Specifies the number of samples to be used for the
                        smoothing of the formant tracks.
  --onlyMeasureStressed
  --outputFormat {txt,text,plotnik,Plotnik,plt,both}, -o {txt,text,plotnik,Plotnik,plt,both}
                        Output format. Tab delimited file, plotnik file, or
                        both.
  --preEmphasis PREEMPHASIS
                        The cut-off value in Hz for the application of a 6
                        dB/octave low-pass filter.
  --phoneset PHONESET, -p PHONESET
  --pickle              save vowel measurement information as a picklefile
  --remeasurement       Do a second pass is performed on the data, using the
                        speaker's own system as the base of comparison for the
                        Mahalanobis distance
  --removeStopWords     Don't measure vowels in stop words.
  --speechSoftware {praat,Praat,esps,ESPS}
                        The speech software program to be used for LPC
                        analysis.
  --speaker SPEAKER, -s SPEAKER
                        *.speaker file, if used
  --stopWords STOPWORDS [STOPWORDS ...]
                        Words to be excluded from measurement
  --stopWordsFile STOPWORDSFILE, -t STOPWORDSFILE
                        file containing words to exclude from analysis
  --tracks              Write full formant tracks.
  --vowelSystem {phila,Phila,PHILA,NorthAmerican,simplifiedARPABET}
                        If set to Phila, a number of vowels will be
                        reclassified to reflect the phonemic distinctions of
                        the Philadelphia vowel system.
  --verbose, -v         verbose output. useful for debugging
  --windowSize WINDOWSIZE
                        In sec, the size of the Gaussian window to be used for
                        LPC analysis.
```



Parameter | Description
----------|------------
`speechSoftware` | The speech software program to be used for LPC analysis
`multipleFiles` | If true, then the three command line arguments are namesof files that contain lists of the WAV files, TextGrid files and output files.  All three files must have the same number of items and they must be in the same order in each.
`removeStopWords` | If `T`, then vowels in stop words are not measured.  A basic list of stop words including prepositions and other function words (the words most likely to have reduced vowels) is included in extractFormants.  The user can specify a list of stop words in a file with the command line argument `--stopWords`.
`measureUnstressed`  |  If `F`, then vowels marked with 0 stress in the pronouncing dictionary are not measured.  If `T`, then all vowels are measured.
`minVowelDuration`  |  Any vowel with a duration shorter than this value (in seconds) will not be measured (use this to minimize the number of reduced vowels that are measured).
`case` | 	If `upper`, then word transcriptions are output in upper case in the output file.  If `lower`, then lower case (this makes visual displays in, e.g., Plotnik easier to read, since each word takes up less space).
`outputFormat` | If `text`, then the vowel formant measurements are output to a tab-delimited file.  If `plotnik`, then the output is a Plotnik file.  If `both`, then both output files are produced.  See Section V for details about interpreting the contents of these files.
`outputHeader` | If `T`, then a header row is output as the first line of the text output file.  If `false`, then no header row is output.  Only applies if `outputFormat=text`.
`formantPredictionMethod` | If `default`, then the default formant values produced by the speech analysis program (either Praat or ESPS) are used.  If `mahalanobis`, then the formant prediction algorithm from Evanini (2009) is used.  This algorithm compares all poles and bandwidths returned by the LPC analysis for the vowel to a distribution of expected formant poles and bandwidths taken from the ANAE measurements.  In order to use the `mahalanobis` option, the files containing the means and covariance matrices must be available.  The default files are `means.txt` and `covs.txt`, included with the distribution.
`measurementPointMethod` | This parameter determines at which point within the vowel the formant measurements are taken.  `third` measures the vowel formants at one third of the vowel's duration.  `mid` measures at the vowel's midpoint, and `fourth` at one fourth of the vowel's duration.  `lennig` uses the algorithm from Lennig (1978) to find a steady state within the vowel.  `anae` uses the guidelines from Labov, Ash & Boberg (2006), namely, to measure at an F1 maximum.  The default method, `faav`, modifies the `third` method in that /ay/, /ey/ are measured at maximum F1, /ow, aw/ halfway between maximum F1 and the beginning of the vowel, and /Tuw/ (/uw/ after coronal consonants) at the beginning of the vowel.
`nFormants` | Specifies the number of formants to be returned, i.e., specify the order of the LPC analysis to be conducted.  Only used if the speech analysis software is Praat.
`maxFormant` | Specifies the maximum frequency to consider for vowel formants.  Only used if the speech analysis software is Praat.  Praat recommends a default value of 5000 Hz for male speakers and 5500 for females.  However, adjustment may be necessary on a per-speaker basis to obtain the optimal values for this parameter and `nFormants`.
`windowSize` | In sec, the size of the Gaussian window to be used for LPC analysis.  Only used if the speech analysis software is Praat (see the Praat manual for further details).
`preEmphasis` | The cut-off value in Hz for the application of a 6 dB/octave low-pass filter.  Only used if the speech analysis software is Praat (see the Praat manual for further details).
`nSmoothing` | Specifies the number of samples to be used for the smoothing of the formant tracks.  The window size for the running average will be (2 * nSmoothing + 1).  Default value is 12, which corresponds to a 25 ms window.
`remeasurement` | Specifies whether a second pass is performed on the data, using the speaker's own system as the base of comparison for the Mahalanobis distance.  Only used if `formantPredictionMethod=mahalanobis`.
`candidates` | Specifies whether the list of candidate formant values are included in the output.  Only used if the `outputFormat=text`.
`vowelSystem` | If set to `Phila`, a number of vowels will be reclassified to reflect the phonemic distinctions of the Philadelphia vowel system (tense short-a etc.).