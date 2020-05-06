Welcome to the vouch-park wiki!

1. Alignment creates a list at each ambiguous character position (SequenceAlignmentService)
1. Create a graph with multiple segmentation and word options (InputTransformerService)
    * No pruning - all options are passed along. 
    * Pass a directed graph (with multiple children whenever the inputs disagree)
    * (how to represent the alternatives)
1. SignCorrectionService traverses the graph, calling Line Correction at each node
1. Line level correction (LineCorrectionService)
    * uses dictionary to correct words and word-level segmentation within a line
currently only merges fragments in the input; could also break up fragments as OCR sometimes merges inappropriately. 
    * how many to pass forward
    * how to select candidates
    * these can interact (e.g. variable # if selection criteria is fixed or vice versa)
    * currently taking all candidates with "nearest 2" levenshtein
1. Tokenizer traverse the graph, tokenizing strings within the corrections[]
1. Template phrase matching (extends across lines)

    * Transforms the graph into a series of
    1. matched phrases, each indicating completeness (e.g. need user assistance or not)
    1. . unmatched string literals

    matched phrases and string literals must be non-overlapping in the text stream. 

1. How to select best path through this final stage graph, which will serve as the input to ParkingRuleService

1. ParkingRuleEncoder