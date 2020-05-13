Welcome to the vouch-park wiki!

1. Alignment creates a list at each ambiguous character position (SequenceAlignmentService)
1. Create a graph with multiple segmentation and word options (InputTransformerService)
    * No pruning - all options are passed along. 
    * Pass a directed graph (with multiple children whenever the inputs disagree)
1. SignCorrectionService traverses the graph, calling Line Correction at each node
1. Line level correction (LineCorrectionService)

    Uses dictionary to correct words and word-level segmentation within a line
currently only merges fragments in the input; could also break up fragments as OCR sometimes merges inappropriately. 
    * how many to pass forward
    * how to select candidates
    * these can interact (e.g. variable # if selection criteria is fixed or vice versa)
    * currently taking all candidates with "nearest 2" levenshtein
1. Tokenizer traverse the graph, tokenizing strings within the corrections[]
    * parts-of-phrase that can take on multiple values in a template are tokenized, otherwise literal is passed through (there might be both a token and literal option for a single segment)
    * tokenization records coverage percentage of the input string literal (e.g. match %10% on '10A' with 67% coverage)
1. Template phrase matching (extends across lines)

    Transforms the graph into a series of
    1. matched phrases, each indicating completeness (e.g. need user assistance or not)
    1. unmatched string literals

    Matched phrases and string literals must be non-overlapping in the text stream. Where possible, regex should be confined to the tokenization step while simple matching takes place here. 

1. How to select best path through this final stage graph, which will serve as the input to ParkingRuleService

1. ParkingRuleEncoder