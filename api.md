wikispeech
	OPTIONS
	GET
	POST

	Arguments:
		input
		lang

wikispeech/textprocessing
	OPTIONS ?
	GET
	POST

	Arguments:
		input (required)
		lang  (required)
		textprocessor  (default: default textprocessor for language)
                input_type  (text|ssml (not yet implemented). Default: text)
                output_type (json|wav (not yet implemented). Default: json)

wikispeech/voice
	OPTIONS ?
	GET
	POST

	Arguments:
		input  (required)
		lang   (required)
		voice  (default: default voice for language)

