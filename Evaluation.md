## OCR Error Taxonomy

OCR generated sequences from 2D text layout contain errors of the following types:

* Missing words or characters - text might be indistinct or occluded
* Introduced words or characters - non-text patterns will map to characters if the model is trying hard enough
* Misread characters - aka substitution
* Incorrect word segmentation - can be viewed as a special case character error
* Mis-ordered word or phrase within a longer text - multi-column layouts or unusual spacing/sizing can cause a mismatch between OCR predicted phrase ordering and human read ordering; indeed humans may disagree given a sufficiently complex layout!

As a rule they will **not** contain transpositions of the source text unless these are introduced by (say) a language model correction layer above the character level detection. 

## Evaluation Objectives

1. How to evaluate multiple OCR models given a labeled dataset?
1. Is it possible to ensemble multiple OCR model generated sequences in an unsupervised setting?
1. Do either individual model or ensemble methods interact non-linearly with downstream, domain specific sequence correction (e.g. a vocabulary specific language model in which predicted words matched to a nearest neighbor)? That is, might a model that scores lower vs. a label but makes more easily rectified mistakes result in a better final output than a model that is often perfect but occasionally goes haywire (and can’t be corrected)?

## Sequence Matching Metrics

* Character error rate
* Word error rate
* Bag of words match
* Mean vs. other metrics across the distribution of results

## Supervised approach to evaluate OCR predicted sequences

1. obtain OCR sequence with line and bounding box information
1. flatten predicted sequence, using bounding box information if needed
1. align sequence and label
    1. Addresses all but sub-sequence reordering
1. Look for bag-of-words matches and re-order within predicted sequence
1. Repeat sequence alignment with re-ordered sequence
1. compute character and word error rates 

1. input predicted sequence into correction pipeline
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
