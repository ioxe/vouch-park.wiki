## Background

Parking sign reading and understanding represents a challenging yet bounded real world NLU domain, with practical applications that allow for user interaction and feedback at multiple stage to validate both overall approach and specific metrics. 

## Objectives

A non-expert user flow from image capture, machine reading (aka OCR), interactive (aka possibly user assisted) understanding and formulation of advice ("ok to park all day because it's Tuesday"). 

## Reading and Understanding Pipeline

* Document camera based capture encourages the user to begin with reasonably cropped rectangular signs
* Multiple OCR models are applied to the resulting capture
    * Device resident models can be run without first uploading the capture
    * Cloud based models require upload and are not free, but may improve performance - see [[Evaluation]] for more details
    * Some or all images (e.g. opt-in to improve our service) can be uploaded to build a broader dataset than we can collect ourselves
* One or more OCR results with bounding boxes are sent to the backend
* Backend performs a series of correction and interpolation steps based on a known character set, vocabulary and token pattern set
    * Ambiguous and important bounding boxes are returned to the user via the client for clarification
    * User is given the option to enter text or repeat the capture
    * Create one or more parking rules implied by the sign and return to the client
* Client maps the rules to current datetime and may return:
    * Red/green instantaneous parking status
    * Duration till status changes (red to become green or vice versa)
    * Highlight bounding boxes that were tokenized / used to generate the parking rules - provides reassurance and/or another entrypoint for the user to provide
    * Natural language explanation (**this by itself may require separate model development**)

## Backend Pipeline - Detailed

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