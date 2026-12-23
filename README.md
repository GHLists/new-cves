# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-23 14:22 UTC

New CVEs published between 2026-12-23 13:21 UTC and 2026-12-23 14:22 UTC.

[Full CSV](data/new-cves-2026-12-23T14-22-43-307303Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-23 14:19:17 | [CVE-2026-10614](https://nvd.nist.gov/vuln/detail/CVE-2026-10614) | High | 7.8 | huggingface/transformers v5.9.0 contains a vulnerability in the `compressed-tensors` quantization configuration. Specif… |
| 2026-12-23 14:19:19 | [CVE-2026-12072](https://nvd.nist.gov/vuln/detail/CVE-2026-12072) | Medium | 4.7 | A vulnerability in NKJPCorpusReader in nltk/nltk version 3.9.4 allows for path traversal and symlink following, enablin… |
| 2026-12-23 14:19:19 | [CVE-2026-12074](https://nvd.nist.gov/vuln/detail/CVE-2026-12074) | Medium | 6.2 | A vulnerability in nltk version 3.9.4 allows for path traversal in the FramenetCorpusReader.frame() method. The caller-… |
| 2026-12-23 14:19:19 | [CVE-2026-12075](https://nvd.nist.gov/vuln/detail/CVE-2026-12075) | Medium | 5.9 | A vulnerability in nltk version 3.9.4 allows a DNS rebinding attack to bypass the SSRF filter in `nltk.pathsec.urlopen`… |
| 2026-12-23 14:19:19 | [CVE-2026-12498](https://nvd.nist.gov/vuln/detail/CVE-2026-12498) | High | 7.1 | A vulnerability in huggingface/transformers versions prior to 5.10.1 allows for path traversal in the BarkProcessor com… |
| 2026-12-23 14:19:19 | [CVE-2026-12499](https://nvd.nist.gov/vuln/detail/CVE-2026-12499) | High | 7.8 | In huggingface/transformers versions prior to 5.12.0, a vulnerability in the `generate()` function allows arbitrary cod… |
| 2026-12-23 14:19:19 | [CVE-2026-12637](https://nvd.nist.gov/vuln/detail/CVE-2026-12637) | High | 7.5 | A Regular Expression Denial of Service (ReDoS) vulnerability exists in the TextTilingTokenizer component of nltk versio… |
| 2026-12-23 14:19:19 | [CVE-2026-12061](https://nvd.nist.gov/vuln/detail/CVE-2026-12061) | Medium | 5.3 | A Regular Expression Denial of Service (ReDoS) vulnerability exists in nltk/nltk version 3.9.4, specifically in the Rev… |
| 2026-12-23 14:19:20 | [CVE-2026-12638](https://nvd.nist.gov/vuln/detail/CVE-2026-12638) | Medium | 5.5 | NLTK version 3.10.0 is vulnerable to a denial of service (DoS) attack due to improper handling of highly compressed dat… |
| 2026-12-23 14:19:20 | [CVE-2026-12639](https://nvd.nist.gov/vuln/detail/CVE-2026-12639) | Low | 3.3 | A Regular Expression Denial of Service (ReDoS) vulnerability exists in NLTK version 3.10.0 within the SensevalCorpusRea… |
| 2026-12-23 14:19:20 | [CVE-2026-12640](https://nvd.nist.gov/vuln/detail/CVE-2026-12640) | Medium | 5.5 | NLTK version 3.10.0 is vulnerable to a denial of service (DoS) attack due to XML entity expansion in its corpus readers… |
| 2026-12-23 14:19:20 | [CVE-2026-12641](https://nvd.nist.gov/vuln/detail/CVE-2026-12641) | High | 7.0 | A vulnerability in NLTK version 3.10.0 allows for remote code execution due to the way the MaltParser component handles… |
| 2026-12-23 14:19:20 | [CVE-2026-12642](https://nvd.nist.gov/vuln/detail/CVE-2026-12642) | Medium | 5.3 | NLTK version 3.10.0 is vulnerable to a denial of service (DoS) attack due to uncontrolled recursion in its recursive-de… |
| 2026-12-23 14:19:20 | [CVE-2026-12674](https://nvd.nist.gov/vuln/detail/CVE-2026-12674) | High | 7.5 | NLTK version 3.10.0-rc1 contains a vulnerability in its downloader module where a lexical containment check fails to re… |
| 2026-12-23 14:19:21 | [CVE-2026-12675](https://nvd.nist.gov/vuln/detail/CVE-2026-12675) | High | 7.0 | NLTK version 3.10.0-rc1 contains a vulnerability in the ReppTokenizer module where an untrusted search path is used to… |
| 2026-12-23 14:19:21 | [CVE-2026-12676](https://nvd.nist.gov/vuln/detail/CVE-2026-12676) | High | 7.0 | A vulnerability in NLTK version 3.10.0-rc1 allows for arbitrary code execution due to an untrusted search path in the W… |
| 2026-12-23 14:19:21 | [CVE-2026-12677](https://nvd.nist.gov/vuln/detail/CVE-2026-12677) | High | 7.0 | A vulnerability in the NLTK library, version 3.10.0-rc1, allows for arbitrary native code execution due to an untrusted… |
| 2026-12-23 14:19:21 | [CVE-2026-12678](https://nvd.nist.gov/vuln/detail/CVE-2026-12678) | High | 7.0 | A vulnerability in NLTK version 3.10.0-rc1 allows arbitrary native code execution when the Boxer module is configured w… |
| 2026-12-23 14:19:21 | [CVE-2026-12790](https://nvd.nist.gov/vuln/detail/CVE-2026-12790) | Medium | 5.3 | NLTK version 3.10.0-rc1 is affected by an unbounded recursion vulnerability in the PorterStemmer's consonant test. When… |
| 2026-12-23 14:19:21 | [CVE-2026-12791](https://nvd.nist.gov/vuln/detail/CVE-2026-12791) | Medium | 4.7 | A vulnerability in NLTK version 3.10.0-rc1 allows for a path traversal attack due to a mismatch in path normalization b… |
| 2026-12-23 14:19:22 | [CVE-2026-12792](https://nvd.nist.gov/vuln/detail/CVE-2026-12792) | Medium | 5.5 | In NLTK version 3.10.0-rc1, the BNC, CHILDES, and Semcor XML corpus readers bypass the file-access sandbox by passing f… |
| 2026-12-23 14:19:22 | [CVE-2026-12829](https://nvd.nist.gov/vuln/detail/CVE-2026-12829) | High | 7.5 | A vulnerability in the VADER sentiment analyzer of nltk/nltk version 3.10.0-rc1 allows for a remote denial of service (… |
| 2026-12-23 14:19:22 | [CVE-2026-12830](https://nvd.nist.gov/vuln/detail/CVE-2026-12830) | High | 7.5 | NLTK version 3.10.0-rc1 is vulnerable to a Denial of Service (DoS) attack due to an inefficient algorithmic complexity… |
| 2026-12-23 14:19:22 | [CVE-2026-12831](https://nvd.nist.gov/vuln/detail/CVE-2026-12831) | Low | 2.5 | NLTK version 3.10.0-rc1 contains a vulnerability in the custom_distance utility where it opens a caller-supplied filena… |
| 2026-12-23 14:19:22 | [CVE-2026-12833](https://nvd.nist.gov/vuln/detail/CVE-2026-12833) | High | 7.5 | NLTK versions up to 3.10.0-rc1 are vulnerable to a Regular Expression Denial of Service (ReDoS) in the CCG lexicon pars… |
| 2026-12-23 14:19:22 | [CVE-2026-12835](https://nvd.nist.gov/vuln/detail/CVE-2026-12835) | Medium | 6.0 | NLTK version 3.10.0-rc1 contains a vulnerability in its downloader's stale-cleanup routine. The vulnerability arises fr… |
| 2026-12-23 14:19:23 | [CVE-2026-12836](https://nvd.nist.gov/vuln/detail/CVE-2026-12836) | High | 7.5 | NLTK versions up to 3.10.0-rc1 are vulnerable to an exponential Regular Expression Denial of Service (ReDoS) in the XML… |
| 2026-12-23 14:19:23 | [CVE-2026-12837](https://nvd.nist.gov/vuln/detail/CVE-2026-12837) | High | 7.5 | A vulnerability in the alignment type parsing of word-alignment strings in the GIZA interchange format in nltk/nltk ver… |
| 2026-12-23 14:19:23 | [CVE-2026-12838](https://nvd.nist.gov/vuln/detail/CVE-2026-12838) | High | 7.5 | NLTK version 3.10.0-rc1 is vulnerable to a quadratic-memory denial-of-service (DoS) in the `edit_distance` function. Th… |
| 2026-12-23 14:19:23 | [CVE-2026-12839](https://nvd.nist.gov/vuln/detail/CVE-2026-12839) | High | 7.5 | NLTK version 3.10.0-rc1 contains a vulnerability in the ConfusionMatrix type where a short input sequence with all-dist… |
| 2026-12-23 14:19:23 | [CVE-2026-12840](https://nvd.nist.gov/vuln/detail/CVE-2026-12840) | High | 7.5 | NLTK version 3.10.0-rc1 is vulnerable to a denial-of-service (DoS) attack due to inefficient algorithmic complexity in… |
| 2026-12-23 14:19:23 | [CVE-2026-12861](https://nvd.nist.gov/vuln/detail/CVE-2026-12861) | High | 7.5 | In NLTK version 3.10.0-rc1, the `everygrams` utility in the `nltk.util` module is vulnerable to a denial of service due… |
| 2026-12-23 14:19:24 | [CVE-2026-12864](https://nvd.nist.gov/vuln/detail/CVE-2026-12864) | Medium | 5.5 | In NLTK version 3.10.0-rc1, the grammar-generation function in the `nltk/parse/generate.py` module is vulnerable to unc… |
| 2026-12-23 14:19:24 | [CVE-2026-12867](https://nvd.nist.gov/vuln/detail/CVE-2026-12867) | Medium | 4.7 | A vulnerability in NLTK version 3.10.0-rc1 allows unauthorized file reads due to the DependencyGraph.load method bypass… |
| 2026-12-23 14:19:24 | [CVE-2026-12868](https://nvd.nist.gov/vuln/detail/CVE-2026-12868) | Medium | 5.3 | NLTK version 3.10.0-rc1 contains a vulnerability in the Cistem stemmer where the stemming process exhibits quadratic ti… |
| 2026-12-23 14:19:24 | [CVE-2026-12870](https://nvd.nist.gov/vuln/detail/CVE-2026-12870) | High | 7.5 | A vulnerability in the `phrase_extraction` function of NLTK versions up to 3.10.0-rc1 allows for a denial of service (D… |
| 2026-12-23 14:19:24 | [CVE-2026-12871](https://nvd.nist.gov/vuln/detail/CVE-2026-12871) | High | 7.0 | A vulnerability in the `data.retrieve` function of nltk/nltk version 3.10.0-rc1 allows an attacker to bypass the file-a… |
| 2026-12-23 14:19:24 | [CVE-2026-12873](https://nvd.nist.gov/vuln/detail/CVE-2026-12873) | High | 7.5 | NLTK version 3.10.0-rc1 is vulnerable to a quadratic time and memory Denial of Service (DoS) in the `resolve_anaphora`… |
| 2026-12-23 14:19:25 | [CVE-2026-12886](https://nvd.nist.gov/vuln/detail/CVE-2026-12886) | High | 7.5 | NLTK version 3.10.0-rc1 is vulnerable to uncontrolled resource consumption in its ChartParser and its subclasses. When… |
| 2026-12-23 14:19:25 | [CVE-2026-12890](https://nvd.nist.gov/vuln/detail/CVE-2026-12890) | Medium | 5.3 | A vulnerability in the semantic module of nltk/nltk version 3.10.0-rc1 allows for a quadratic Regular Expression Denial… |
| 2026-12-23 14:19:25 | [CVE-2026-12919](https://nvd.nist.gov/vuln/detail/CVE-2026-12919) | Medium | 5.3 | NLTK versions up to 3.10.0-rc1 are vulnerable to a quadratic Regular Expression Denial of Service (ReDoS) in the featur… |
| 2026-12-23 14:19:25 | [CVE-2026-12926](https://nvd.nist.gov/vuln/detail/CVE-2026-12926) | Medium | 5.3 | NLTK version 3.10.0-rc1 contains a vulnerability in the `jaro_similarity` function, where the algorithm exhibits cubic-… |
| 2026-12-23 14:19:25 | [CVE-2026-12928](https://nvd.nist.gov/vuln/detail/CVE-2026-12928) | High | 7.5 | NLTK version 3.10.0-rc1 contains a vulnerability in the NgramCounter component where memory allocation is unbounded dur… |
| 2026-12-23 14:19:26 | [CVE-2026-12929](https://nvd.nist.gov/vuln/detail/CVE-2026-12929) | High | 7.5 | NLTK version 3.10.0-rc1 contains a vulnerability in the METEOR scoring implementation. The word aligner compares every… |
| 2026-12-23 14:19:27 | [CVE-2026-13118](https://nvd.nist.gov/vuln/detail/CVE-2026-13118) | Medium | 5.5 | In keras-team/keras version 3.15.0, the `safe_get_h5_dataset` function, used by the `model.load_weights` and `keras.sav… |
| 2026-12-23 14:19:27 | [CVE-2026-13120](https://nvd.nist.gov/vuln/detail/CVE-2026-13120) | Medium | 5.5 | A vulnerability in keras-team/keras version 3.15.0 allows an attacker to exploit the `keras.saving.load_model` function… |
| 2026-12-23 14:19:27 | [CVE-2026-13123](https://nvd.nist.gov/vuln/detail/CVE-2026-13123) | High | 8.8 | In keras 3.15.0, the functions keras.utils.get_file with extract=True and keras.utils.extract_archive are vulnerable to… |
| 2026-12-23 14:19:27 | [CVE-2026-13124](https://nvd.nist.gov/vuln/detail/CVE-2026-13124) | Medium | 6.5 | In keras-team/keras version 3.15.0, the `keras.saving.load_model()` function is vulnerable to a decompression bomb atta… |
| 2026-12-23 14:19:27 | [CVE-2026-13263](https://nvd.nist.gov/vuln/detail/CVE-2026-13263) | High | 7.0 | In keras-team/keras version 3.15.0, the dataset loaders `keras.datasets.imdb.load_data` and `keras.datasets.reuters.loa… |
| 2026-12-23 14:19:28 | [CVE-2026-14284](https://nvd.nist.gov/vuln/detail/CVE-2026-14284) | Critical | 9.8 | A vulnerability in keras-team/keras versions prior to 3.12.3 and 3.15.0 allows for arbitrary code execution when deseri… |
| 2026-12-23 14:19:28 | [CVE-2026-14576](https://nvd.nist.gov/vuln/detail/CVE-2026-14576) | High | 7.5 | NLTK version 3.10.0-rc1 contains a vulnerability in its first-order theorem provers, specifically in the `prove` method… |
| 2026-12-23 14:19:28 | [CVE-2026-14577](https://nvd.nist.gov/vuln/detail/CVE-2026-14577) | High | 7.5 | A vulnerability in the phonetic alignment function of nltk/nltk version 3.10.0-rc1 allows for a denial of service (DoS)… |
| 2026-12-23 14:19:28 | [CVE-2026-14578](https://nvd.nist.gov/vuln/detail/CVE-2026-14578) | High | 7.5 | A vulnerability in NLTK version 3.10.0-rc1 allows a denial of service (DoS) condition in the CHILDESCorpusReader.conver… |
| 2026-12-23 14:19:29 | [CVE-2026-14579](https://nvd.nist.gov/vuln/detail/CVE-2026-14579) | High | 7.5 | NLTK version 3.10.0-rc1 is vulnerable to a Denial of Service (DoS) issue in its CoNLL and CMUdict corpus readers. These… |
| 2026-12-23 14:19:29 | [CVE-2026-14588](https://nvd.nist.gov/vuln/detail/CVE-2026-14588) | High | 7.5 | In NLTK version 3.10.0-rc1, the LEPOR word aligner contains two vulnerabilities. First, an uncaught error occurs when a… |
| 2026-12-23 14:19:29 | [CVE-2026-14589](https://nvd.nist.gov/vuln/detail/CVE-2026-14589) | High | 7.5 | In nltk/nltk version 3.10.0-rc1, the PropBank instance parser fails to validate the sentence-number and word-number fie… |
| 2026-12-23 14:19:29 | [CVE-2026-14590](https://nvd.nist.gov/vuln/detail/CVE-2026-14590) | High | 7.5 | In nltk/nltk version 3.10.0-rc1, the NomBank instance parser fails to validate the sentence-number, word-number, and pr… |
| 2026-12-23 14:19:29 | [CVE-2026-14591](https://nvd.nist.gov/vuln/detail/CVE-2026-14591) | High | 7.5 | NLTK version 3.10.0-rc1 contains a divide-by-zero vulnerability in the pk segmentation metric. When the window size is… |
| 2026-12-23 14:19:29 | [CVE-2026-14593](https://nvd.nist.gov/vuln/detail/CVE-2026-14593) | High | 7.5 | NLTK version 3.10.0-rc1 contains a vulnerability in its segmentation metrics, specifically in the window-difference and… |
| 2026-12-23 14:19:30 | [CVE-2026-14594](https://nvd.nist.gov/vuln/detail/CVE-2026-14594) | High | 7.5 | NLTK version 3.10.0-rc1 contains a vulnerability in the `Tree.un_chomsky_normal_form` method. The un-binarization proce… |
| 2026-12-23 14:19:30 | [CVE-2026-14595](https://nvd.nist.gov/vuln/detail/CVE-2026-14595) | High | 7.5 | NLTK version 3.10.0-rc1 contains a vulnerability in the skip-gram generator where the number of skip-grams per window g… |
| 2026-12-23 14:19:30 | [CVE-2026-14597](https://nvd.nist.gov/vuln/detail/CVE-2026-14597) | High | 7.5 | NLTK version 3.10.0-rc1 contains a vulnerability in the Hungarian Snowball stemmer where an uncaught index error occurs… |
| 2026-12-23 14:19:30 | [CVE-2026-14598](https://nvd.nist.gov/vuln/detail/CVE-2026-14598) | High | 7.5 | A vulnerability in NLTK version 3.10.0-rc1 allows for a Regular Expression Denial of Service (ReDoS) attack in the `Tex… |
| 2026-12-23 14:19:30 | [CVE-2026-14599](https://nvd.nist.gov/vuln/detail/CVE-2026-14599) | High | 7.5 | A vulnerability in the `Expression.simplify` function of the semantic module in nltk/nltk version 3.10.0-rc1 allows for… |
| 2026-12-23 14:19:43 | [CVE-2026-158534](https://nvd.nist.gov/vuln/detail/CVE-2026-158534) | High | 8.6 | A security flaw has been discovered in TOTOLINK N350RT 9.3.5u.6466_B20250825. This issue affects the function getNtpCfg… |
| 2026-12-23 14:19:43 | [CVE-2026-158535](https://nvd.nist.gov/vuln/detail/CVE-2026-158535) | Critical | 9.3 | A weakness has been identified in TOTOLINK N350RT 9.3.5u.6466_B20250825/9.3.5u.6468_84ad6c0_B20250827. Impacted is an u… |
| 2026-12-23 14:19:44 | [CVE-2026-158760](https://nvd.nist.gov/vuln/detail/CVE-2026-158760) | High | 8.8 | Improper Control of Filename for Include/Require Statement in PHP Program ('PHP Remote File Inclusion') vulnerability i… |
| 2026-12-23 14:19:44 | [CVE-2026-158794](https://nvd.nist.gov/vuln/detail/CVE-2026-158794) | Medium | 5.3 | SOGo before 5.12.13 contains an incomplete input sanitization vulnerability that allows remote attackers to bypass the… |
| 2026-12-23 14:19:44 | [CVE-2026-15224](https://nvd.nist.gov/vuln/detail/CVE-2026-15224) | Medium | 5.3 | huggingface/transformers versions 5.11.0 through 5.12.0 are vulnerable to arbitrary file read due to improper handling… |
| 2026-12-23 14:19:44 | [CVE-2026-15225](https://nvd.nist.gov/vuln/detail/CVE-2026-15225) | Low | 2.5 | A vulnerability in huggingface/transformers v5.12.1 allows path traversal via the `transformers_weights` configuration… |
| 2026-12-23 14:19:44 | [CVE-2026-15363](https://nvd.nist.gov/vuln/detail/CVE-2026-15363) | High | 7.5 | NLTK version 3.10.0-rc1 contains a vulnerability in its categorized Markdown corpus reader, specifically in the blockqu… |
| 2026-12-23 14:19:45 | [CVE-2026-15364](https://nvd.nist.gov/vuln/detail/CVE-2026-15364) | High | 7.5 | NLTK versions up to 3.10.0-rc1 are affected by a vulnerability in the GDFA symmetrization routine for word alignments.… |
| 2026-12-23 14:19:45 | [CVE-2026-18339](https://nvd.nist.gov/vuln/detail/CVE-2026-18339) | High | 7.5 | A vulnerability in keras-team/keras version 3.14.1 allows an attacker to cause memory exhaustion in the KerasFileEditor… |
| 2026-12-23 14:19:45 | [CVE-2026-19235](https://nvd.nist.gov/vuln/detail/CVE-2026-19235) | Critical | 9.8 | Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in Mysoft Dijital Dö… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
