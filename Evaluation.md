## OCR Error Taxonomy

OCR generated sequences from 2D text layout contain errors of the following types:

* Missing words or characters - text might be indistinct or occluded
* Introduced words or characters - non-text patterns will map to characters if the model is trying hard enough
* Misread characters - character may be variegated in appearance, or be improperly cropped by the model's attempt to fit variably sized or variably aligned text to a consistent baseline + line height
    * character errors are not uniformly distributed across the character set; characters with strokes in common are much more likely to be confused for one another
* Incorrect word segmentation - can be viewed as a special case character error, singled out because of challenging effects on downstream evaluation (e.g. word-error-rate)
* Translocated word or phrase within a longer text - multi-column layouts or unusual spacing/sizing can cause a mismatch between OCR predicted phrase ordering and human read ordering; indeed humans may disagree given a sufficiently complex layout!

As a rule they will **not** contain character level transpositions of the source text unless these are introduced by (say) a language model correction layer above the character level detection. 

## Evaluation Objectives

1. How to evaluate multiple OCR models given a labeled dataset?
1. Is it possible to ensemble multiple OCR model generated sequences in an unsupervised setting?
1. Do either individual model or ensemble methods interact non-linearly with downstream, domain specific sequence correction (e.g. a vocabulary specific language model in which predicted words matched to a nearest neighbor)? That is, might a model that scores lower vs. a label but makes more easily rectified mistakes result in a better final output than a model that is often perfect but occasionally goes haywire (and can’t be corrected)?
1. Given a diversity of model cost (in both $$, bandwidth, battery and time) and performance, can ensembling and/or downstream correction of less expensive models be used to determine whether and when to call on a more expensive model?

## Sequence Matching Metrics

* Character error rate aka Levenshtein distance
* Generalized Levenshtein Distance- in which substitution penalty is non-uniform and source to destination character specific, reflecting the [underlying error distribution](https://nlp.stanford.edu/IR-book/html/htmledition/edit-distance-1.html)
* A variation on Levenshtein-Damerau distance where (1D) neighboring character transposition is replaced with (2D) neighboring phrase translocation
* [Word error rate](https://en.wikipedia.org/wiki/Word_error_rate) - insertion/substitution/deletion distance computed at a whole word level, sensitive to both segmentation and ordering
* Bag of words comparison e.g. [Token Set Ratio](https://github.com/seatgeek/fuzzywuzzy) - insensitive to translocation

With each of these metrics, mean vs. spread in the distribution of results across a labeled dataset may be chosen in ranking models. 

## Predicted Sequence Evaluation Mechanics

1. obtain OCR sequence with line and bounding box information
1. flatten predicted sequence, using bounding box information if needed
1. first pass align sequence and label
    1. Addresses all but sub-sequence translocation
    1. bag-of-words metrics can be computed at this step
1. perform approximate sub-sequence matching using each contiguous mismatched sequence above a threshold length as input; determine translocation if a better match is found that does not itself already have a match (i.e. due to a substring being repeated)
1. re-order within predicted sequence based on the above
1. Repeat sequence alignment with re-ordered sequence
1. compute character and word error rates, retaining translocation penalty in scoring

### 2D neighbor representation

![7 A.M. TO 8 A.M.](https://user-images.githubusercontent.com/4131548/82823969-5a28ec80-9e5d-11ea-887b-0e38c7d72d57.png)

This example can be read as a single line or as 2 lines (the first anchored by "TO" and the second by "A.M.", with ambiguous handling of the large digits). A data structure that captures relative 2D positioning could be used to generate possible re-orderings and/or verify the validity of candidate translocations returned by a sub-sequence match.

***

## Unsupervised ensemble methods

1. input each predicted sequence into correction pipeline
1. for seq in corrected_predictions_array
    1. repeat steps #1, #2
    1. find best aligned (lowest scoring) sequence
    1. The better the correction (step #3), the better the alignment found in step #4.

## Unsupervised technique evaluated with gold labels where present
1. obtain multiple OCR sequences (e.g. full frame recognize and detect + pad + recognize)
1. flatten sequences
1. align sequences => uncorrected score
1. perform correction on each sequence => 2 candidate arrays
1. select best alignment amongst (M x N) candidate sequences
    1. if there is a gold label, score the best alignment against the label vs. each raw alignment

## Post alignment tokenization
1. tokenize to sign specific token types, e.g. 
 ```
 <warning>
 <time> TO <time>
 <day> AND <day>
 <reason>
 ```
2. compare against a library of tokenized templates - can be considered a sequence alignment problem at the token rather than the character level
