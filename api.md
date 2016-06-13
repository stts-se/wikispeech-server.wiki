Use "curl -X OPTIONS https://morf.se/wikispeech/" to get up-to-date information on the api.


wikispeech
	OPTIONS
	GET
	POST

	Arguments:
		input (required)
		lang  (required)
		textprocessor  (default: default textprocessor for language)
		voice  (default: default voice for language)
		input_type  (text|ssml (not yet implemented). Default: text)
		output_type (json|wav (not yet implemented). Default: json)

wikispeech/textprocessing
	OPTIONS ?
	GET
	POST

	Arguments:
		input (required)
		lang  (required)
		textprocessor  (default: default textprocessor for language)
		input_type  (text|ssml (not yet implemented). Default: text)
		output_type (json. Default: json)

wikispeech/synthesis
	OPTIONS ?
	GET
	POST

	Arguments:
		input  (required)
		lang   (required)
		voice  (default: default voice for language)
		output_type (json|wav? (not yet implemented). Default: json)
