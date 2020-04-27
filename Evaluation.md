How to evaluate the OCR + correction pipeline (may be supervised)?
How to pick the best candidate given multiple OCR outputs and multiple correction candidates (typically unsupervised)?

## Supervised approach to evaluate OCR parameters and interaction with correction step
1. obtain OCR sequence with line and bounding box information
1. flatten predicted sequence + gold label
1. align sequences => score without any correction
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
